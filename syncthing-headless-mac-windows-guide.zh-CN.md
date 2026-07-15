[English](./syncthing-headless-mac-windows-guide.en.md) | 中文

# Syncthing 双向同步搭建与踩坑指南（macOS Headless 服务器 + Windows）

这是一份基于实际生产环境踩坑记录整理的 Syncthing 部署指南。场景是：一台**无显示器、7×24 运行的 Mac mini** 作为中心节点，和多台 Windows 电脑之间做**双向实时文件同步**，替代网盘类工具。全程走 [Tailscale](https://tailscale.com/) 私有网络，不依赖任何公网端口。

如果你也在搭建"无显示器 Mac + Windows 多端"的同步方案，这几个坑大概率你也会踩到——尤其是 fsWatcher 失效和目录删除卡死这两个，网上现有资料很少提到。

---

## 一、方案概览

- **同步工具**：[Syncthing](https://syncthing.net/)（开源、免费、点对点、无需中心服务器）
- **传输网络**：Tailscale（组内私有网络，设备间直连，无需公网端口映射）
- **拓扑**：一台 headless Mac mini 作为常驻节点，若干台 Windows 电脑作为客户端，互相双向同步

---

## 二、macOS 端安装

### 推荐用 Homebrew Cask 装原生 App 版，而不是 Formula 版

```bash
brew install --cask syncthing-app
```

**为什么不用 `brew install syncthing`（Formula 版）：** Formula 版走 `launchd` 后台服务方式启动。在**无显示器的 headless Mac** 上，macOS 的后台任务权限管控（Background Task Management，简称 BTM）经常会卡住 launchd 服务的启动，需要手动执行：

```bash
launchctl kickstart -k gui/$(id -u)/syncthing
```

才能强制拉起，而且每次重启机器都可能要重新踢一次，非常不稳定。

**Cask 原生 App 版**以托盘程序的方式运行，规避了这个问题，重启后能正常自启，运维体验好得多。唯一要注意的：如果你的 Windows 端 Syncthing 版本比 Mac cask 版新（cask 版更新相对滞后），配置文件的 schema 版本可能不兼容，需要加一条启动参数：

```bash
defaults write com.github.xor-gate.syncthing-macosx Arguments '--allow-newer-config'
```

否则 App 可能直接无法启动，日志会报类似：
```
Failed to initialize config (config file version (N) is newer than supported version (N-1))
```

配置与日志路径：`~/Library/Application Support/Syncthing/`（`config.xml` 和 `syncthing.log` 都在这里）。

---

## 三、Windows 端安装

```powershell
winget install Syncthing.Syncthing
```

安装完成后**关闭并重新打开** PowerShell。

### 设置开机自动启动

先确认实际安装路径（不同环境路径可能不同，**不要凭经验假设路径**，务必实测查询）：

```powershell
Get-Command syncthing | Select-Object Source
```

常见路径示例：
```
C:\Users\<用户名>\AppData\Local\Microsoft\WinGet\Links\syncthing.exe
```
有些环境是 `AppData\Local\Programs\Syncthing\`，因人而异。

用查到的实际路径注册开机任务：

```powershell
$action = New-ScheduledTaskAction -Execute "<实际路径>\syncthing.exe" -Argument "--no-console --no-browser"
$trigger = New-ScheduledTaskTrigger -AtLogOn
Register-ScheduledTask -TaskName "Syncthing" -Action $action -Trigger $trigger -RunLevel Highest -Force
```

立即启动验证：
```powershell
Start-ScheduledTask -TaskName "Syncthing"
Start-Sleep -Seconds 3
Get-Process syncthing -ErrorAction SilentlyContinue
```

**踩坑点**：winget 安装的程序，更新后路径有时会变化，导致原先注册的开机任务指向一个不存在的文件，表现为"开机后死活不自启"。排查方法：

```powershell
Get-ScheduledTaskInfo -TaskName "Syncthing"
```

如果 `LastTaskResult` 显示 `2147942402`，说明路径已经失效。解决办法是重新查一次实际路径，删掉旧任务重建：

```powershell
Unregister-ScheduledTask -TaskName "Syncthing" -Confirm:$false
```

再重新执行上面的注册命令。

### 备选方案：用 SyncTrayzor 代替裸装 + 计划任务

如果嫌上面"裸 `syncthing.exe` + 手动注册计划任务"这套麻烦，Windows 上还有个带托盘界面的封装工具 **SyncTrayzor**，它把开机自启、后台运行都内置处理好了，也不容易踩到上面 winget 更新后路径变化导致自启失效的坑。适合不想折腾命令行的用户。裸装方式的好处则是更轻、更透明、跟官方版本更新同步，两种按自己习惯选一种即可，不要同时装两套。

---

## 四、基础配置

两端浏览器访问 `http://127.0.0.1:8384` 打开管理界面。首次打开会问"是否发送匿名使用报告"，选否即可。

**设置访问密码**（两端都做）：设置 → GUI 标签 → 填写用户名密码 → 保存。

> 关于这个密码的安全边界：Syncthing 的管理界面**默认只监听 `127.0.0.1`（本机）**，局域网和 Tailscale 上的其他设备根本访问不到它，所以这个密码默认防的是**同一台机器上的其他用户账号**，而不是网络上的攻击者。只有当你**手动**把监听地址改成 `0.0.0.0` 或某个 Tailscale 地址、让它能被远程访问时，密码才真正对外生效——而即便到那一步，真正的访问控制也是 Tailscale 的设备授权（只有你组网内的设备能连进来），GUI 密码只是多加的一层保险。

**设备配对**：在一端点"添加远程设备"，粘贴对端的 Device ID（在对端设置里能查到），设备连上后，在同步文件夹的"共享"标签里勾选对端设备即可开始同步。

### 忽略规则（防止 Office 临时文件冲突 + 目录删除卡死）

**这一步很容易被忽视，但强烈建议一开始就配好**，在同步文件夹 → 编辑 → 忽略模式里填：

```
.~lock.*
~$*
*.tmp
*.swp
(?d).DS_Store
(?d)Thumbs.db
```

| 规则 | 作用 |
|------|------|
| `.~lock.*` | LibreOffice/WPS 打开文件时产生的锁定文件 |
| `~$*` | Word/Excel 打开文件时产生的临时文件 |
| `*.tmp` | 各类软件临时文件 |
| `*.swp` | vim 编辑时产生的交换文件 |
| `(?d).DS_Store` | macOS 自动生成的文件夹描述文件 |
| `(?d)Thumbs.db` | Windows 自动生成的缩略图缓存 |

> 提示：这里只列了最通用的几条。**不建议**盲目加 `*.bak`——很多人的 `.bak` 是自己有意保留的备份文件，默认忽略反而可能让你以为丢了东西。加规则前先想清楚这类文件你到底想不想同步。

关于 `(?d)` 前缀的作用，详见下面第五节第 4 条——这是本指南里最容易被忽略、但影响最大的一个细节。

---

## 五、踩过的坑与解决方案

### 1. 实时同步不生效，只能等定时扫描

**现象**：一端建的文件很快同步到另一端，但反过来（尤其是 macOS 端新建文件）要等很久（默认扫描间隔可能长达 1 小时）才会被对端看到。

**原因**：macOS 隐私保护机制没有给 Syncthing「完全磁盘访问权限」，导致它的文件系统事件监听（fsWatcher）无法正常工作，只能退化成定时全量扫描。

**解决**：系统设置 → 隐私与安全性 → 完全磁盘访问权限 → 添加 Syncthing App，然后彻底重启（见第六节的重启方法，不要用软重启）。

### 2. 更隐蔽的 fsWatcher 失效根因：配置路径大小写与磁盘实际不一致

这是排查耗时最长的一个坑，症状和上面第 1 条几乎一样（单向不实时），但即使权限给对了依然不生效。

**根因**：APFS 文件系统大小写不敏感，所以哪怕 Syncthing **配置文件里记录的文件夹路径**和**磁盘上实际文件夹名**大小写不一致（比如配置里是 `syncfolder`，磁盘上实际是 `SyncFolder`），文件的扫描和访问都完全正常、不会报任何错误。但 macOS 底层的 FSEvents 上报文件变化事件时用的是磁盘上的**真实大小写**，Syncthing 拿它跟配置里记录的字符串做**精确比对**，对不上就会把这个事件当成"不属于本文件夹"直接静默丢弃——于是配置正确、零报错、扫描正常，唯独实时监听失效，非常难定位。

**排查方法**（比翻日志更直接）：

```bash
# 取 API Key
API=$(grep -o '<apikey>[^<]*' ~/Library/Application\ Support/Syncthing/config.xml | sed 's/<apikey>//')

# 查配置里记录的文件夹路径
curl -s -H "X-API-Key: $API" "http://127.0.0.1:8384/rest/config/folders" | python3 -m json.tool | grep -i path

# 查磁盘上实际的文件夹名，两者逐字符对比大小写
ls -la ~/Documents/ | grep -i <你的同步文件夹关键字>
```

**修复**：

```bash
# 1. 彻底杀掉所有残留进程（务必确认清零，否则旧进程用旧配置继续响应 API，会掩盖修改效果）
pkill -9 -f Syncthing
sleep 3
ps aux | grep -i syncthing | grep -v grep   # 必须为空

# 2. 修正配置文件里的路径大小写，使其与磁盘实际完全一致
sed -i '' 's|<旧路径（错误大小写）>|<新路径（正确大小写）>|' ~/Library/Application\ Support/Syncthing/config.xml

# 3. 干净启动
open -a Syncthing
```

修复后用最干净的方式验证（不做任何手动扫描操作）：

```bash
echo "test" > <同步文件夹>/verify_$(date +%H%M%S).txt
```

对端应该几秒内自动出现该文件，这是唯一能干净区分"监听器真的在工作"和"其实在靠定时扫描兜底"的方法。

### 3. 严禁在同步目录内直接给子文件夹改名/移动

Syncthing 不识别"改名"这个操作，它只能感知到"文件消失了"和"文件出现了"，所以直接改名会被当成**删除旧文件夹（全部内容）+ 新建一个新文件夹（全部内容）**，如果文件夹里有几十 GB 数据，会触发一次全量误传，两端都会陷入混乱，非常影响使用体验，严重时可能导致需要整个重建同步配置。

**正确的改名/重组姿势**：
1. 先在 GUI 里暂停该同步文件夹
2. 再在磁盘上做改名/移动操作
3. 如果路径变了，同步修改 Syncthing 里的文件夹路径配置（注意大小写要与磁盘完全一致，见上一条）
4. 恢复同步

### 4. 某个文件夹永久卡在"未同步"，同步进度卡在 95%/99% 不动

**现象**：管理界面显示远程设备"同步中 (95%, 0 B)"，长期不变成"最新"；点开"未同步的项目"，能看到一条**大小为 0 B 的目录条目**长期挂在那里。

**排查**（查具体错误，比只看"未同步的项目"列表准确得多）：

```bash
API=$(grep -o '<apikey>[^<]*' ~/Library/Application\ Support/Syncthing/config.xml | sed 's/<apikey>//')
curl -s -H "X-API-Key: $API" "http://127.0.0.1:8384/rest/folder/errors?folder=<文件夹ID>" | python3 -m json.tool
```

会看到类似报错：

```
syncing: delete dir: directory has been deleted on a remote device but contains ignored files (see ignore documentation for (?d) prefix)
```

**根因**：这个文件夹在对端已经被删除了，Syncthing 想在本端也同步删除，但本端该文件夹里还留着几个被忽略规则匹配到、不参与同步管理的文件（最典型的就是 macOS 自动生成的 `.DS_Store`）。Syncthing 认为这些文件"不归它管"，不会连带删除，于是整个目录删除操作被卡住，长期显示"未同步"，同步百分比也永远到不了 100%。

**处理**：
1. 确认目录里剩下的确实是垃圾文件（`.DS_Store`、`Thumbs.db` 之类），不是还需要的数据：
   ```bash
   ls -la "<卡住的文件夹路径>"
   ```
2. 手动删除该文件夹：
   ```bash
   rm -rf "<卡住的文件夹路径>"
   ```
3. 回 GUI 点"重新扫描"，"未同步的项目"应清零，进度变为 100%。

**根治**：在忽略规则里给 `.DS_Store`、`Thumbs.db` 加上 `(?d)` 前缀（见第四节），Syncthing 之后遇到这种情况会自动一并清掉这些被忽略的文件、完成目录删除，不会再卡住。这是本指南建议**一开始部署时就配好**的原因。

---

## 六、日常运维速查

| 需求 | 操作 |
|------|------|
| 打开管理界面 | 浏览器访问 `http://127.0.0.1:8384` |
| 查看 Windows 端是否在运行 | `Get-Process syncthing -ErrorAction SilentlyContinue` |
| 手动启动 Windows 端 | `Start-ScheduledTask -TaskName "Syncthing"` |
| 查看 macOS 端是否在运行 | `pgrep -x Syncthing` |
| 查某文件夹具体同步报错 | `curl -s -H "X-API-Key: $API" "http://127.0.0.1:8384/rest/folder/errors?folder=<文件夹ID>"` |

### macOS 端正确的重启姿势（cask App 版）

顺序不能乱，否则容易出现新旧进程抢锁、改了配置却看似不生效的假象：

```bash
# 1. 彻底杀掉所有 syncthing 进程
pkill -9 -f Syncthing
sleep 3

# 2. 确认进程清零（输出必须为空）
ps aux | grep -i syncthing | grep -v grep

# 3. 干净启动
open -a Syncthing
sleep 10

# 4. 确认服务健康
curl -s http://127.0.0.1:8384/rest/noauth/health   # 应返回 {"status":"OK"}
```

---

## 七、小结

Syncthing 本身作为点对点同步方案是可靠的，配合 Tailscale 做私有网络也很轻量。真正的坑基本都集中在 **macOS headless 环境的特殊性**上：后台任务权限管控、大小写不敏感文件系统、系统自动生成的 `.DS_Store` 文件——这几个因素叠加在一起，会产生几个初次遇到时相当难定位的诡异问题。希望这份记录能帮后来者少走一些弯路。

---

*本指南基于实际部署经验整理，如有遗漏或更好的解决方案欢迎补充。*
