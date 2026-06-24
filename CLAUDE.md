# my-blog

## 架构

```
blog.ricardomchen.com
  → Cloudflare DNS (CNAME → ed28cdfb-9b9f-4848-bf8d-ea2eeb8c27c3.cfargotunnel.com, Proxied)
  → Cloudflare Tunnel (token-based, managed via Zero Trust Dashboard)
  → cloudflared 容器 (ingress 规则在 Dashboard 配置，本地 cloudflared-config.yml 被 Dashboard 覆盖)
  → wordpress 容器 :80
  → wordpress_db (MySQL 8.0)
```

ricardomchen.com 走 sub2api-deploy 的独立 tunnel，两者完全独立，互不干扰。

## 启动 / 停止

```bash
cd ~/my-blog

# 启动
docker compose up -d

# 停止
docker compose down

# 查日志
docker logs cloudflared --tail 50
docker logs wordpress --tail 50
```

## 管理后台

- 前台：https://blog.ricardomchen.com
- 后台：https://blog.ricardomchen.com/wp-admin

## Cloudflare 配置说明

- Tunnel ID: `ed28cdfb-9b9f-4848-bf8d-ea2eeb8c27c3`
- Tunnel Token: 在 docker-compose.yml 的 `command` 里（`eyJhIjo...`）
- Ingress 规则在 **Zero Trust Dashboard → Networks → Tunnels → 这条 tunnel → `...` → Configure → Public Hostname** 配置
  - Hostname: `blog.ricardomchen.com`，Path 留空，Service: `http://wordpress:80`
- 本地的 `cloudflared-config.yml` 实际被 Dashboard 远程配置覆盖，不起作用（保留备用）
- DNS：Cloudflare Dashboard → ricardomchen.com → DNS 里有一条 `blog` CNAME，Proxied

## 用 REST API 发布文章

```bash
# 发布一篇文章
curl -X POST https://blog.ricardomchen.com/wp-json/wp/v2/posts \
  -u "admin:你的密码" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "文章标题",
    "content": "正文 HTML",
    "status": "publish"
  }'

# 查所有文章
curl https://blog.ricardomchen.com/wp-json/wp/v2/posts
```

## OpenClaw 接入方案（待实现）

思路：OpenClaw agent 生成文章内容 → 调 WordPress REST API 自动发布。

### 方案一：CLI 脚本触发（最简单）

写一个 `publish.py`，接收 agent 输出的 JSON → POST 到 WP REST API。

在 OpenClaw 的 agent 里加一个 tool call 或 message hook，完成后调：
```bash
python3 ~/my-blog/publish.py --title "..." --content "..."
```

### 方案二：OpenClaw agent 直接调 WP API（推荐）

在 OpenClaw 的 agent 配置里加一个 HTTP tool，指向：
```
POST https://blog.ricardomchen.com/wp-json/wp/v2/posts
Authorization: Basic base64(admin:password)
```

这样 agent 在对话结束时可以自己发布，不需要人工干预。

### 方案三：WordPress Application Password（更安全）

不用主账号密码，在 WP 后台 → Users → Profile → Application Passwords 生成专用 token，
只给 API 发布权限，避免主密码泄露。

**推荐顺序**：先用方案三生成 Application Password，再接方案二（OpenClaw HTTP tool）。
