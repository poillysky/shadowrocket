# Shadowrocket 分流规则

只做分流，不含节点、不含订阅链接。节点请在 Shadowrocket 首页单独添加。

## 导入链接

```
https://raw.githubusercontent.com/poillysky/shadowrocket/main/Shadowrocket.conf
```

备用（jsDelivr CDN）：

```
https://cdn.jsdelivr.net/gh/poillysky/shadowrocket@main/Shadowrocket.conf
```

## 导入方法

1. Shadowrocket 首页先添加好自己的节点 / 订阅，并选中一个可用节点。
2. 底部「配置」→ 右上角「+」→ 粘贴上面的导入链接 →「下载」。
3. 下载完成后点这个配置 →「使用配置」。
4. 首页全局路由选「配置」。
5. 以后规则更新了，在「配置」里对这个远程配置点更新即可。

## 规则逻辑

基于 Shadowrocket 默认配置模板，兜底改成直连。因为兜底是直连，
真正需要代理的域名必须在规则里写全，所以做了三层覆盖：

### 1. 模板规则（约 630 条）

保留默认模板的 `[General]` / `[Rule]` / `[Host]` / `[URL Rewrite]`，
含 Apple、国内常用站点直连，Google / ChatGPT / Telegram 等代理。

### 2. 分类详细规则（约 1500 条，写在配置文件里）

按类型摘自 GitHub 规则库 blackmatrix7/ios_rule_script 各分类的主要域名：

- AI：OpenAI、Claude、Anthropic、Gemini、Copilot 等
- 搜索 / 百科：DuckDuckGo、Wikipedia 等
- 社交 / 通讯：Telegram、Twitter/X、Facebook、Instagram、Threads、WhatsApp、Discord、Reddit、LinkedIn、Pinterest、TikTok、Line 等
- 视频 / 流媒体 / 音乐：YouTube、Netflix、Disney+、Hulu、HBO、Prime Video、Twitch、Spotify、Bahamut、AbemaTV、Niconico、DMM 等
- 新闻 / 媒体：BBC、CNN、NYTimes、Bloomberg、VOA 等
- 开发 / 云服务：GitHub、GitLab、Docker、Notion、Slack、Dropbox、Figma、Vercel、Cloudflare、Scholar 等
- 游戏：Steam、Epic、Blizzard、Nintendo、PlayStation、Xbox、Riot、Ubisoft、EA 等
- 加密 / 金融：Crypto、Binance、OKX 等
- 海外购物：Amazon、eBay、Shopee、Shopify 等
- 其他站点：Pixiv、Patreon、javdb.com 等

### 3. 远程规则集（自动更新，覆盖长尾）

| 规则集 | 策略 | 说明 |
| --- | --- | --- |
| blackmatrix7 `China_Domain.list` | DIRECT | 国内域名直连，防止被宽泛代理规则误伤 |
| blackmatrix7 `Direct.list` | DIRECT | 直连补充 |
| blackmatrix7 `OpenAI.list` / `Claude.list` | PROXY | Proxy 规则集排除了这两个，需单独引用 |
| blackmatrix7 `Proxy.list` + `Proxy_Domain.list` | PROXY | 真正需要代理的域名，约 6993 条（含关键词 / IP / User-Agent） |
| Loyalsoldier `gfw.txt` | PROXY | GFW 列表，约 4500 条 |
| Loyalsoldier `telegramcidr.txt` | PROXY | Telegram IP 段 |

远程规则集走 jsDelivr CDN，国内下载更稳。

### 兜底

- 局域网、`GEOIP,CN`（国内 IP）：直连
- **兜底 `FINAL,DIRECT`：没命中任何规则的流量全部直连**（默认模板是 `FINAL,PROXY`）

## 规范化整理（2026-12-29 审计）

配置文件按匹配顺序分为五部分：自定义优先（javdb / Muse / 局域网）→
默认模板 → 分类详细 → 远程规则集 → `GEOIP,CN` + `FINAL,DIRECT`。

审计清理：删除 55 条被前面直连规则截胡、永远不生效的代理规则
（多为 `.cn` 域名与 Apple/Microsoft/网易子域名，实际直连不变），
删除 212 条同策略冗余规则，移除过宽的 `DOMAIN-KEYWORD,aka`
（会误伤 kakao 等含 aka 的域名，改为显式 akamai/kakao 规则），
分类内规则按域名排序。整理后显式规则约 1946 条，死规则 0 条，
并用约 110 个典型域名模拟验证了分流结果。

## 可选开关（默认关闭，写在配置末尾注释里）

- **Global 全集**：blackmatrix7 的境外站点全集，约 35323 条。开启后已知境外站基本都走代理，
  只有完全未知的域名才落到兜底直连；代价是规则集约 550KB、更新稍慢，
  且部分本可直连的境外站也会走代理。
- **广告拦截**：`AdvertisingLite` 规则集，`REJECT`。可能误伤部分 App，默认关闭。

想开启就去掉配置里对应行开头的 `#` 号，再更新配置。

## 调研来源

- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) — Shadowrocket 专用分类规则，668 个分类，每日更新
- [Loyalsoldier/surge-rules](https://github.com/Loyalsoldier/surge-rules) — GFW / Proxy / 直连等规则集
- [Johnshall/Shadowrocket-ADBlock-Rules-Forever](https://github.com/Johnshall/Shadowrocket-ADBlock-Rules-Forever) — 懒人配置与黑名单模式参考

## 后续完善

遇到某个站打不开（说明它没被规则覆盖、落到了兜底直连），把域名加上即可，
在 `Shadowrocket.conf` 的 `[Rule]` 里、`FINAL,DIRECT` 之前加一行：

```
DOMAIN-SUFFIX,example.com,PROXY
```

改完推送到 GitHub 后，在 Shadowrocket「配置」里更新这个远程配置即可。
