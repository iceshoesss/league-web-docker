# LeagueWeb Docker 部署

酒馆战棋联赛网站一键部署。

## docker-compose.yml

```yml
services:
  web:
    image: ghcr.io/iceshoesss/league-web:latest
    ports:
      - "5000:5000"
    environment:
      # ── 数据库 ──
      - MONGO_URL=mongodb://mongo:27017
      - DB_NAME=hearthstone
      # ── 安全 ──
      - FLASK_SECRET_KEY=changeme-in-production
      - PLUGIN_API_KEY=YOUR_API_KEY
      - MIN_PLUGIN_VERSION=0.5.5
      # - DEFAULT_ADMIN_TAG=admin#0000
      # - DEFAULT_ADMIN_CODE=admin1234
      # ── 外观 ──
      - SITE_NAME=酒馆战棋联赛
      # - SITE_LOGO=🍺
      # - ICP_NUMBER=
      # ── 机器人集成 ──
      # - WEBHOOK_URL=http://172.17.0.1:8080/webhook/league
      # - BOT_API_KEY=
      # ── 赛事 ──
      # - ENROLL_DEADLINE=2026-04-01T20:00:00+08:00
      # - TOURNAMENT_PHASE=auto
      # ── 服务 ──
      # - LOG_LEVEL=info
    depends_on:
      mongo:
        condition: service_started
    restart: unless-stopped

  mongo:
    image: mongo:8
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db
    restart: unless-stopped

volumes:
  mongo_data:
```

## 启动

```bash
docker compose up -d
```

## 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `MONGO_URL` | `mongodb://mongo:27017` | MongoDB 连接地址 |
| `DB_NAME` | `hearthstone` | 数据库名 |
| `FLASK_SECRET_KEY` | 随机 | Session 密钥 |
| `PLUGIN_API_KEY` | _(空)_ | 插件 API 认证密钥 |
| `MIN_PLUGIN_VERSION` | `0.5.5` | 最低插件版本 |
| `DEFAULT_ADMIN_TAG` | `admin#0000` | 默认管理员 BattleTag |
| `DEFAULT_ADMIN_CODE` | `admin1234` | 默认管理员验证码 |
| `SITE_NAME` | `酒馆战棋联赛` | 网站名称 |
| `SITE_LOGO` | `🍺` | 网站 Logo |
| `ICP_NUMBER` | _(空)_ | ICP 备案号 |
| `WEBHOOK_URL` | _(空)_ | QQ 机器人 webhook |
| `BOT_API_KEY` | _(空)_ | 机器人 API 密钥 |
| `ENROLL_DEADLINE` | _(空)_ | 报名截止时间（ISO） |
| `TOURNAMENT_PHASE` | `auto` | 赛事阶段：auto/enroll/bracket |
| `LOG_LEVEL` | `info` | 日志级别 |

## 更新

```bash
docker compose pull web
docker compose up -d
```
