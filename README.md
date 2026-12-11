# TVBox py 源合集（实测可播版）

原始 352 个 py，经五级验证后只留 21 个真能出流的。所有判定都是实测：
首页有分类 → 分类有列表 → 详情有播放信息 → playerContent 出播放地址 → 实际 HTTP 取首包是 `#EXTM3U` 或 `ftyp`。

## 订阅地址

| 用途 | 地址 | 源数 |
|---|---|---|
| 默认（不看代理，19 个） | `https://cdn.jsdelivr.net/gh/haoxuan9524/tvbox-pyjuhe@main/tvbox.json` | 19 |
| 备用域名 | `https://testingcf.jsdelivr.net/gh/haoxuan9524/tvbox-pyjuhe@main/tvbox-testingcf.json` | 19 |
| 备用域名 | `https://gcore.jsdelivr.net/gh/haoxuan9524/tvbox-pyjuhe@main/tvbox-gcore.json` | 19 |
| 备用域名 | `https://raw.githubusercontent.com/haoxuan9524/tvbox-pyjuhe/main/tvbox-raw.json` | 19 |
| 开代理专用（11 个） | `https://cdn.jsdelivr.net/gh/haoxuan9524/tvbox-pyjuhe@main/tvbox-proxy.json` | 11 |

## 源清单（按实测结论分三档）

### 一档：开不开代理都能播（9 个，最稳）

| 源 | 链路耗时（直连/代理） |
|---|---|
| 独播库 | 3.2s / 2.9s |
| 色播聚合 | 1.2s / 2.2s |
| AdultpornaAV | 2.2s / 4.4s |
| 喜福短剧 | 1.4s / 7.6s |
| 多瑙影院 | 18.6s / 5.9s |
| 悟圣短剧 | 1.7s / 8.7s |
| 河马剧场 | 1.4s / 8.4s |
| 美剧天堂 | 1.0s / 1.3s |
| 色播聚合直播 | 1.0s / 1.8s |

### 二档：只在不开代理时能播（10 个）

站方封代理出口 IP，开代理会 403/502。

| 源 | 直连链路 | 代理下 |
|---|---|---|
| 八戒影视 | 1.4s | dead |
| 午夜影视 | 5.7s | dead |
| 欣欣影视 | 5.3s | dead |
| 达达兔影院 | 1.8s | dead |
| 星辰影院 | 1.5s | dead |
| 毒舌影视 | 4.2s | dead |
| 蝶卡影视 | 2.0s | dead |
| 视觉影院 | 1.3s | dead |
| 韩小圈 | 1.7s | dead |
| 麒麟影视 | 3.4s | dead |

### 三档：只在开代理时能播（2 个）

国内直连太慢或取不到流。

| 源 | 代理链路 | 直连下 |
|---|---|---|
| Truvaze | 2.5s | dead |
| 怦然心动 | 4.1s | dead |

## 这一版删掉的

- **4K影视** — 直连链路 29.1 秒、取流 10.7 秒，代理下网页 403 只有 CDN 放行。TVBox 等不到就超时了。
- **深夜电影** — 播放页是 HTML 网页壳（`pflag=1`），不是直链；直连 200、代理 502，TVBox 内置 WebView 解不出来。
- **CCTV央视、努努影院、泥视频、威视TV、枝枝影视、爆片库、可可影视、8X8X、91Porn蝌蚪窝、2048核基地** — 站点已挂或播放地址死链。
- **12 个网页壳源**（优酷actor、香肠派对、斗鱼虎牙、红果短剧、熊猫直播×3、麦田影院、农民影视、茶杯狐、韩国熊猫直播、兄弟影视、低端影视、91大赛）— 只返回 HTML 页面，TVBox 里点播放出不来流。
- **绅士影视** — 直连 15.2 秒太慢，同样会超时。

## 判定口径

每个源都跑了两遍完整链路：一遍强制走 `127.0.0.1:3066` 代理，一遍强制直连（清空所有代理环境变量）。两遍都拿到 `#EXTM3U` 或 `ftyp` 首包才算"能播"，只一遍算"条件可用"，都没有就删。