# lvwan-notice

绿玩助手客户端直连读取的数据仓库。

- `notice.json`：公告、更新日志。`公告` 为数组，每项含 `版本`（排序键）、`contentType`（固定 `text/markdown`）、`内容`。条目按版本号数字倒序展示，版本号唯一。
- `dashang.json`：打赏榜。`名单` 为数组，每项 `{ "昵称": "...", "金额": 1000, "留言": "..." }`，`金额` 单位为分，客户端展示时换算为元。

客户端读取顺序：GitHub Contents API → raw.githubusercontent.com → gh-proxy.com 镜像。
修改本仓库文件后，客户端 60 秒内自动更新（带 ETag，无变更不拉正文）。
