# buffnook.com 引擎源文件备份

这是网站引擎后台里 **buffnook.com** 源文件的镜像备份，只用于留底、查阅和换工具接手，
**不参与上线**。正式站的内容始终以引擎后台为准，改站也走后台。

- 备份时间：2026-12-31 16:17:05 +08:00
- 对应线上版本：v80
- 内容：`theme/` 主题文件（layout.html / home.html / page.html / style.css / embed / partials），
  `pages/` 34 个页面的完整字段，`site.json` / `settings.json` / `ads.txt` / `brief.txt`，
  以及游戏、素材、版本记录、跳转、待办清单。
- 导出方式：只读，用引擎的 MCP 接口逐项读取；不会改动后台任何东西。
- 所在分支：`engine-backup`（独立分支，不改动 main，也不影响部署与升级）。

重新导出：在工作区运行 `python bn-engine-backup/backup.py --push`。
