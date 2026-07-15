# 自建服务器踩坑笔记 · Self-Hosting Notes

个人自建服务器 / 自托管服务的**实战踩坑笔记合集**。

这里收录的都是我自己在搭建家用/公司 IT 基础设施过程中，真金白银踩出来的坑和对应的解决办法——不是官方文档的翻译，而是"照着做能跑通、遇到问题能查到"的实操记录。场景以 **无显示器的 Mac mini 服务器 + Windows 多端** 为主，配合 Tailscale 私有网络。

> Personal, battle-tested notes on self-hosting and home/office server ops — real pitfalls and fixes, not doc translations. Focused on a headless Mac mini + multiple Windows clients over Tailscale.

---

## 文档目录 / Contents

| 主题 | 中文 | English |
|------|------|---------|
| Syncthing 双向同步（macOS headless + Windows）搭建与踩坑 | [中文版](./syncthing-headless-mac-windows-guide.zh-CN.md) | [English](./syncthing-headless-mac-windows-guide.en.md) |

*（后续会陆续补充更多主题）*

---

## 关于 Syncthing 这篇

如果你也在搭"无显示器 Mac + 多台 Windows 双向同步"，这几个坑大概率也会遇到，尤其是官网资料里很难找到的两个：

- **fsWatcher 实时监听失效**——根因是配置里记录的路径大小写与磁盘实际文件夹名不一致（APFS 大小写不敏感，扫描一切正常、零报错，唯独实时监听静默失效，极难定位）。
- **某个文件夹永久卡在"未同步"、进度停在 95%/99%**——根因是该目录在对端被删除，但本端还残留 `.DS_Store` 这类被忽略文件，Syncthing 不敢连带删除。解法是给忽略规则加 `(?d)` 前缀。

文档里还包含 macOS 端 cask 版正确的安装/重启姿势、Windows 端开机自启（含 SyncTrayzor 备选）、忽略规则、以及用 REST API 查具体同步报错的诊断方法。

---

## 说明 / Notes

- 这些是基于个人实际环境整理的笔记，命令请结合自己的路径、设备名等实际情况替换文中的占位符。
- 文档已做脱敏处理，不含任何真实的 Device ID、API Key、密码等敏感信息。
- 欢迎指正错误或补充更好的解决方案（Issue / PR）。

*These are personal notes from a real setup. Replace placeholders with your own paths/device names. All sensitive values (Device IDs, API keys, passwords) have been removed. Corrections and better solutions welcome.*
