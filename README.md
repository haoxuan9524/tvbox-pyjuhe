# TVBox py 源合集

352 个 py 源实测筛选结果，按四级验证链（首页 → 分类 → 详情 → 播放地址实测）留下 49 个能出流的。

## TVBox 订阅地址（任选一条能打开的）

| 域名 | 地址 |
|---|---|
| cdn.jsdelivr.net | `https://cdn.jsdelivr.net/gh/haoxuan9524/tvbox-pyjuhe@main/tvbox.json` |
| testingcf.jsdelivr.net | `https://testingcf.jsdelivr.net/gh/haoxuan9524/tvbox-pyjuhe@main/tvbox-testingcf.json` |
| gcore.jsdelivr.net | `https://gcore.jsdelivr.net/gh/haoxuan9524/tvbox-pyjuhe@main/tvbox-gcore.json` |
| jsdelivr.b-cdn.net | `https://jsdelivr.b-cdn.net/gh/haoxuan9524/tvbox-pyjuhe@main/tvbox-bcdn.json` |
| fastly.jsdelivr.net | `https://fastly.jsdelivr.net/gh/haoxuan9524/tvbox-pyjuhe@main/tvbox-fastly.json` |
| raw.githubusercontent.com | `https://raw.githubusercontent.com/haoxuan9524/tvbox-pyjuhe/main/tvbox-raw.json` |

## 源分类

- 🎬 影视 17 个
- 📱 短剧 3 个
- 📺 直播 4 个
- 🔞 成人 7 个（按需在 TVBox 里隐藏）
- 其余为综合/追剧类

## 验证口径

1. `homeContent` 返回非空分类
2. `categoryContent` 有 vod 列表
3. `detailContent` 有播放信息 + `playerContent` 返回播放地址
4. 播放地址实际 HTTP 取首包：`#EXTM3U`（HLS）或 `ftyp`（MP4）才算直链可播

单测脚本与审计明细见源仓库以外的本地记录。

## 免责

所有源来自公开网络，仅做连通性与可用性测试，内容版权归各自站点所有。
