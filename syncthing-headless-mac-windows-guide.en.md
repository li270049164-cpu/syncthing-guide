English | [中文](./syncthing-headless-mac-windows-guide.zh-CN.md)

# Syncthing Bidirectional Sync Setup & Troubleshooting Guide (macOS Headless Server + Windows)

This guide is compiled from real-world deployment notes for a Syncthing setup where a **headless Mac mini running 24/7 with no monitor attached** acts as the central node, doing **bidirectional real-time file sync** with several Windows machines — as a replacement for cloud drive services. Everything runs over a [Tailscale](https://tailscale.com/) private network, so no public port forwarding is needed anywhere.

If you're setting up a similar "headless Mac + multiple Windows clients" sync setup, you'll very likely hit most of these issues too — especially the fsWatcher failure and the stuck-directory-deletion problem, which are barely documented anywhere else.

---

## 1. Overview

- **Sync tool**: [Syncthing](https://syncthing.net/) (open-source, free, peer-to-peer, no central server required)
- **Transport network**: Tailscale (private network within your device group, direct connections, no public port mapping)
- **Topology**: one headless Mac mini as the always-on node, several Windows machines as clients, all syncing bidirectionally

---

## 2. macOS Setup

### Use the Homebrew Cask native app, not the Formula version

```bash
brew install --cask syncthing-app
```

**Why not `brew install syncthing` (the Formula version):** The Formula version runs as a `launchd` background service. On a **headless Mac with no monitor**, macOS's Background Task Management (BTM) frequently blocks the launchd service from starting properly, requiring a manual kick:

```bash
launchctl kickstart -k gui/$(id -u)/syncthing
```

and you may need to run this again after every reboot — it's quite unreliable.

**The Cask native app** runs as a menu-bar/tray program instead, which sidesteps this problem entirely and auto-starts reliably after reboots — a much smoother operational experience. One caveat: if your Windows-side Syncthing version is newer than the Mac cask version (the cask build tends to lag behind on updates), the config file schema version may become incompatible. You'll need to add this launch argument:

```bash
defaults write com.github.xor-gate.syncthing-macosx Arguments '--allow-newer-config'
```

Without it, the app may simply fail to launch, with a log error like:
```
Failed to initialize config (config file version (N) is newer than supported version (N-1))
```

Config and log location: `~/Library/Application Support/Syncthing/` (both `config.xml` and `syncthing.log` live here).

---

## 3. Windows Setup

```powershell
winget install Syncthing.Syncthing
```

**Close and reopen** PowerShell after installation completes.

### Set up auto-start at boot

First confirm the actual install path (it varies between environments — **don't assume a path from memory**, always verify):

```powershell
Get-Command syncthing | Select-Object Source
```

Common path example:
```
C:\Users\<username>\AppData\Local\Microsoft\WinGet\Links\syncthing.exe
```
Some environments use `AppData\Local\Programs\Syncthing\` instead.

Using the actual path you found, register a scheduled task:

```powershell
$action = New-ScheduledTaskAction -Execute "<actual-path>\syncthing.exe" -Argument "--no-console --no-browser"
$trigger = New-ScheduledTaskTrigger -AtLogOn
Register-ScheduledTask -TaskName "Syncthing" -Action $action -Trigger $trigger -RunLevel Highest -Force
```

Verify it starts immediately:
```powershell
Start-ScheduledTask -TaskName "Syncthing"
Start-Sleep -Seconds 3
Get-Process syncthing -ErrorAction SilentlyContinue
```

**Gotcha**: winget-installed programs can change install paths after an update, which leaves the originally registered scheduled task pointing at a file that no longer exists — symptom: "won't auto-start after boot no matter what." To diagnose:

```powershell
Get-ScheduledTaskInfo -TaskName "Syncthing"
```

If `LastTaskResult` shows `2147942402`, the path has gone stale. Fix it by re-querying the actual path, deleting the old task, and rebuilding it:

```powershell
Unregister-ScheduledTask -TaskName "Syncthing" -Confirm:$false
```

Then re-run the registration command above.

### Alternative: use SyncTrayzor instead of bare exe + scheduled task

If the "bare `syncthing.exe` + manually registered scheduled task" approach above feels fiddly, there's also **SyncTrayzor**, a Windows wrapper with a tray UI that handles auto-start and background running for you — and it avoids the winget-path-changes-after-update pitfall described above. Good for users who'd rather not fuss with the command line. The bare approach, on the other hand, is lighter, more transparent, and stays in lockstep with official releases. Pick whichever suits you — just don't install both at once.

---

## 4. Basic Configuration

On both machines, open a browser to `http://127.0.0.1:8384` for the web UI. On first launch it'll ask whether to send anonymous usage reports — decline is fine.

**Set a GUI password** (do this on both ends): Settings → GUI tab → fill in username/password → Save.

> On what this password actually protects: Syncthing's web UI **binds to `127.0.0.1` (localhost) by default**, so other devices on your LAN or Tailscale network can't reach it at all. That means by default this password guards against **other user accounts on the same machine**, not network attackers. It only becomes relevant over the network if you **manually** change the bind address to `0.0.0.0` or a Tailscale address to expose the UI remotely — and even then, your real access control is Tailscale's device authorization (only devices in your tailnet can connect), with the GUI password as an extra layer of defense.

**Pair the devices**: on one machine, click "Add Remote Device" and paste the other machine's Device ID (found in its own settings). Once connected, go to the shared folder's "Sharing" tab and check the paired device to start syncing.

### Ignore patterns (prevents Office temp-file conflicts + stuck directory deletions)

**This step is easy to skip, but strongly recommended to set up from day one.** In the sync folder → Edit → Ignore Patterns, add:

```
.~lock.*
~$*
*.tmp
*.swp
(?d).DS_Store
(?d)Thumbs.db
```

| Pattern | Purpose |
|------|------|
| `.~lock.*` | Lock files created by LibreOffice/WPS when a file is open |
| `~$*` | Temp files created by Word/Excel when a file is open |
| `*.tmp` | General app temp files |
| `*.swp` | vim swap files |
| `(?d).DS_Store` | macOS-generated folder description file |
| `(?d)Thumbs.db` | Windows-generated thumbnail cache |

> Note: these are just the most universal patterns. **Don't** blindly add `*.bak` — many people keep `.bak` files intentionally as backups, and ignoring them by default could make you think you've lost data. Think through whether you actually want a given file type synced before adding a rule for it.

The purpose of the `(?d)` prefix is covered in detail in Section 5, item 4 below — it's the single most overlooked, highest-impact detail in this whole guide.

---

## 5. Issues Encountered and Fixes

### 1. Real-time sync doesn't work — only periodic scans catch changes

**Symptom**: Files created on one side sync to the other quickly, but the reverse (especially new files created on macOS) can take a very long time (default scan interval can be up to an hour) to show up on the other side.

**Cause**: macOS's privacy protections haven't granted Syncthing "Full Disk Access," so its filesystem event watcher (fsWatcher) can't function and it silently falls back to periodic full scans.

**Fix**: System Settings → Privacy & Security → Full Disk Access → add the Syncthing app, then fully restart it (see Section 6 for the correct restart procedure — don't use a soft restart).

### 2. A more subtle fsWatcher failure cause: config path casing doesn't match the actual folder on disk

This was the most time-consuming issue to diagnose. The symptoms are nearly identical to #1 above (one-way sync isn't real-time), but it persists even after Full Disk Access has been correctly granted.

**Root cause**: APFS is case-insensitive, so even if the **folder path recorded in Syncthing's config** and the **actual folder name on disk** differ in case (e.g. config says `syncfolder` but the disk has `SyncFolder`), file scanning and access work completely normally with zero errors. But macOS's underlying FSEvents reports file-change events using the **actual on-disk casing**, and Syncthing does an **exact string comparison** against what's recorded in its config. When they don't match, Syncthing silently discards the event as "not belonging to this folder" — so the config looks correct, there are zero errors, scanning works fine, and only real-time watching quietly fails. Extremely hard to pin down.

**How to diagnose** (more reliable than digging through logs):

```bash
# Get the API key
API=$(grep -o '<apikey>[^<]*' ~/Library/Application\ Support/Syncthing/config.xml | sed 's/<apikey>//')

# Check the folder path recorded in the config
curl -s -H "X-API-Key: $API" "http://127.0.0.1:8384/rest/config/folders" | python3 -m json.tool | grep -i path

# Check the actual folder name on disk, compare casing character by character
ls -la ~/Documents/ | grep -i <your-sync-folder-keyword>
```

**Fix**:

```bash
# 1. Fully kill any leftover processes (verify it's actually zero — a stale process still
#    serving the API with the old config will mask your fix)
pkill -9 -f Syncthing
sleep 3
ps aux | grep -i syncthing | grep -v grep   # must be empty

# 2. Correct the path casing in the config file to exactly match the disk
sed -i '' 's|<old-path-wrong-casing>|<new-path-correct-casing>|' ~/Library/Application\ Support/Syncthing/config.xml

# 3. Clean start
open -a Syncthing
```

Verify with the cleanest possible test (no manual scan triggers):

```bash
echo "test" > <sync-folder>/verify_$(date +%H%M%S).txt
```

The file should appear on the other side within seconds. This is the only way to cleanly distinguish "the watcher is actually working" from "it's secretly relying on periodic scans."

### 3. Never rename or move a subfolder directly inside a synced directory

Syncthing has no concept of "rename" — it can only perceive "a file disappeared" and "a file appeared." So a direct rename gets interpreted as **deleting the old folder (all its contents) + creating a brand-new folder (all its contents)**. If that folder holds tens of gigabytes of data, this triggers a massive unintended retransfer, throwing both sides into chaos and severely disrupting usability — in bad cases you may need to rebuild the entire sync configuration from scratch.

**The correct way to rename/reorganize**:
1. Pause the affected sync folder in the GUI first
2. Perform the rename/move on disk
3. If the path changed, update Syncthing's folder path configuration accordingly (make sure the casing exactly matches the disk — see the previous item)
4. Resume syncing

### 4. A folder stays permanently "out of sync," sync progress stuck at 95%/99%

**Symptom**: the web UI shows the remote device "Syncing (95%, 0 B)" and it never becomes "Up to Date." Clicking "Out of Sync Items" reveals a **directory entry with 0 B size** that just sits there indefinitely.

**Diagnose** (checking the specific error is far more reliable than just eyeballing the "out of sync items" list):

```bash
API=$(grep -o '<apikey>[^<]*' ~/Library/Application\ Support/Syncthing/config.xml | sed 's/<apikey>//')
curl -s -H "X-API-Key: $API" "http://127.0.0.1:8384/rest/folder/errors?folder=<folder-id>" | python3 -m json.tool
```

You'll see an error like:

```
syncing: delete dir: directory has been deleted on a remote device but contains ignored files (see ignore documentation for (?d) prefix)
```

**Root cause**: this folder was deleted on the other device, and Syncthing wants to mirror the deletion locally — but the local copy of the folder still contains one or more files matched by an ignore pattern that Syncthing doesn't manage (most commonly macOS's auto-generated `.DS_Store`). Syncthing considers these files "not its responsibility" and refuses to delete them along with the folder, so the entire directory deletion gets stuck, the item shows "out of sync" indefinitely, and the sync percentage never reaches 100%.

**How to fix it**:
1. Confirm what's left in the folder really is junk (`.DS_Store`, `Thumbs.db`, etc.) and not data you still need:
   ```bash
   ls -la "<stuck-folder-path>"
   ```
2. Manually delete the folder:
   ```bash
   rm -rf "<stuck-folder-path>"
   ```
3. Click "Rescan" in the GUI — "out of sync items" should clear to zero and progress should reach 100%.

**Permanent fix**: add the `(?d)` prefix to `.DS_Store` and `Thumbs.db` in your ignore patterns (see Section 4). After that, Syncthing will automatically clean up these ignored files whenever it needs to complete a directory deletion, so this won't get stuck again. This is exactly why this guide recommends setting it up **from the start**.

---

## 6. Day-to-Day Operations Cheat Sheet

| Need | Command |
|------|------|
| Open the web UI | Browse to `http://127.0.0.1:8384` |
| Check if the Windows side is running | `Get-Process syncthing -ErrorAction SilentlyContinue` |
| Manually start the Windows side | `Start-ScheduledTask -TaskName "Syncthing"` |
| Check if the macOS side is running | `pgrep -x Syncthing` |
| Check a specific folder's sync errors | `curl -s -H "X-API-Key: $API" "http://127.0.0.1:8384/rest/folder/errors?folder=<folder-id>"` |

### The correct way to restart Syncthing on macOS (Cask app version)

Do these in order — doing it out of order tends to cause a stale process to keep answering API calls with the old config, making your fix look like it didn't take effect:

```bash
# 1. Fully kill all syncthing processes
pkill -9 -f Syncthing
sleep 3

# 2. Confirm zero processes remain (output must be empty)
ps aux | grep -i syncthing | grep -v grep

# 3. Clean start
open -a Syncthing
sleep 10

# 4. Confirm the service is healthy
curl -s http://127.0.0.1:8384/rest/noauth/health   # should return {"status":"OK"}
```

---

## 7. Summary

Syncthing itself is a solid peer-to-peer sync solution, and pairing it with Tailscale for the private network keeps things lightweight. Nearly all the real pain points here trace back to **the quirks of a headless macOS environment**: Background Task Management, a case-insensitive filesystem, and auto-generated `.DS_Store` files. Stacked together, they produce a handful of genuinely confusing failure modes on first encounter. Hopefully this write-up saves the next person some of that debugging time.

---

*This guide is compiled from real deployment experience. Corrections and additional edge cases are welcome.*
