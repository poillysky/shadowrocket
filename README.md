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

## 规则逻辑（基础版）

基于 Shadowrocket 默认配置模板，保留其 `[General]` / `[Rule]` / `[Host]` / `[URL Rewrite]` 结构：

- Apple、国内常用站点、`.cn` 域名、局域网、国内 IP（`GEOIP,CN`）：直连
- Google / YouTube、ChatGPT、Telegram、X、Instagram 等模板中列出的境外服务：走代理（首页选中的节点）
- 补充了默认模板未包含的：`chatgpt.com`、Claude（`anthropic.com` / `claude.ai`）、Netflix、Spotify、Discord、Reddit
- **兜底 `FINAL,DIRECT`：没命中任何规则的流量全部直连**（默认模板是 `FINAL,PROXY`，这里按需求改成直连）

注意：因为兜底是直连，某个境外网站如果不在规则里，就会直连（可能打不开）。
遇到这种情况把域名加上即可，后续再慢慢完善。

## 后续完善

想加规则时，在 `Shadowrocket.conf` 的 `[Rule]` 里、`FINAL,DIRECT` 之前加一行，例如：

```
DOMAIN-SUFFIX,example.com,PROXY
DOMAIN-SUFFIX,example.cn,DIRECT
```

改完推送到 GitHub 后，在 Shadowrocket「配置」里更新这个远程配置即可。
