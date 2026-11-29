# Aptabase for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://aptabase.com/
- Docker 镜像：`ghcr.io/aptabase/aptabase:main@sha256:0737af648b23e5e021b5946a8df3eaf837cdb3609a830d630a718b24b5bb7fe2`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

这是官方三服务部署：PostgreSQL、ClickHouse 和 Aptabase。安装前必须在 Compose 环境中设置 `AUTH_SECRET` 与 `APTABASE_DB_PASSWORD`，并按需设置 `APTABASE_BASE_URL`；仓库不包含密码、令牌或私钥。应用端口为 10001，数据持久化在 `data/postgres` 和 `data/clickhouse`。

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
