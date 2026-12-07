# exam-spirit-updates

「试验精灵」App 远程更新分发通道（公开静态分发，raw.githubusercontent.com，无自建后端）。

- `api/v1/updates.json` — App 自升级检查（设置页手动检查，D10）
- `api/v1/bank/latest.json` — 题库版本检查（单一全局版本，含 sha256 下载校验）
- `api/v1/stats/hot-wrong/{subject}.json` — 高频错题榜（近 3 年 items，客户端按年过滤）
- `bank/*.zip` — 题库资产（小文件直存 git，不走 LFS）

内容合规声明：题库整理自公开资料（考试大纲与公开规范），非真题。
