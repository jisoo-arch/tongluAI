# 同路AI · 更新通道

这个仓库只放同路AI 的更新清单（latest.json）和 release 安装包，不放源码，也不放任何账号、评论数据。

- 安装包：每次发版传到 Release，资产名固定为 `TongluAI-Setup.exe`，Release 标题就是版本号（如 `v0.33.0`）
- 清单：`latest.json` 放在 main 分支，程序启动时会从 jsDelivr 读取并对比版本
- 程序下载安装包后会校验 Authenticode 签名（CN=TongluAI，指纹 DC2FCB7A44FD6513F946D982D87D4ABB887B91E1），再静默安装并自动重开
