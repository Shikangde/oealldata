# oetv-sync-full（多接口全量）

只负责 **手动单接口全量**：56 个工作流（50 个采集 + 6 个库运维），一接口一个，全部 workflow_dispatch，无任何定时。

- 数据分配：接口 1–25 → 库 `data`；接口 26–50 → 库 `data2`（写在各 yml 的 `UPLOAD_TARGET`）
- 接口地址：`config.json` 的 `sources`（当前全是 `https://AAAAAA.COM` 占位，改 `baseUrl`）
- 日志：每个影片库一份 + 独立日志库 `log` 一份

## 推送

```bash
cd oetv-sync-full
git init -b main && git add -A && git commit -m "init: oetv-sync-full"
gh repo create <你的账号>/oetv-sync-full --private --source=. --remote=origin --push
```

## Secrets

`TURSO_DB_URL`、`TURSO_DB_AUTH_TOKEN`（库1）、`TURSO2_DB_URL`、`TURSO2_DB_AUTH_TOKEN`（库2）、
`LOG_TURSO_DB_URL`、`LOG_TURSO_DB_AUTH_TOKEN`（日志库，可与库1 同址）。

## 本仓不含

定时增量工作流（update.yml）在另一个仓库 **oetv-sync-update**。
