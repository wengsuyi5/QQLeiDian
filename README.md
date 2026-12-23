QQ雷电  文档索引



本机开服、人机、商店与故障排查 游戏/本地游玩.md



同机双开、局域网与远程对战 游戏/多人游玩.md



Windows、管理与存档迁移 服务端/部署管理.md（Server.zip）



Linux Docker 部署 server/部署管理.md（Server-Linux.zip）



编译、四星装备、更新与打包 源码/Docs/开发更新.md



实机测试与历史结果 源码/Docs/测试记录.md



以下压缩包均在本目录，完整解压后可按上方路径打开说明。Player.zip 给玩家，Server.zip 用于 Windows，Server-Linux.zip 用于 Docker，Source.zip 用于开发。校验值见 SHA256SUMS.txt。 不要分发本机服务端的 data 目录。



Windows 打开文件提示



先确认文件来自可信来源。请完整解压到本机可写目录，再从解压目录运行游戏或服务端。不要在压缩包预览窗口内直接运行。 可在本目录的 PowerShell 运行 Get-FileHash -Algorithm SHA256 -Path ./\*.zip，对照可信发布方提供的校验值。校验值只能确认文件是否一致。 当前版本两个启动入口均未签名。如果 Windows 提示无法验证发布者或无法识别应用，请核对提示中的文件名、路径和来源。若显示威胁名称或隔离记录，请停止运行并查看 Windows 安全中心的保护历史记录。不要关闭系统防护。



Player 客户端解压说明



1\. 下载 Player.part1.rar 和 Player.part2.rar，放在同一个文件夹，保留原文件名。

2\. 用 WinRAR 右键菜单选择将 Player.part1.rar 解压到当前文件夹。WinRAR 会自动读取第二卷，无需单独解压 Player.part2.rar。

3\. 解压后得到 Player.zip。右键点击 Player.zip，选择“全部解压”，将内容解压到本机可写的文件夹。

4\. 打开解压后的文件夹，按随附说明启动游戏。请勿直接在压缩包内运行。



如果提示缺少下一卷，请检查两个文件是否在同一目录，文件名是否被添加了 (1) 等后缀。如果提示校验失败，请重新下载出错的分卷。

