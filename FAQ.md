# 常见问题

## 端口被占用

```bash
ss -lntp | grep 8090
```

更换 `--port` 或释放端口后重装。

## 镜像拉取失败

- 检查到 SWR / GHCR 的网络连通性；
- 内网环境改用离线镜像 tar，并执行 `sudo bash install.sh --mode offline`。

## 容器未 healthy

```bash
cd /opt/mlps-oms
docker compose ps
docker compose logs mysql
docker compose logs app
```

优先确认数据库是否就绪、`.env` 是否缺项。

## 健康检查失败

```bash
curl -v http://127.0.0.1:8090/api/health
```

确认应用容器已启动、MySQL 已就绪、端口映射正确。

## 忘记初始口令

未改密前可执行：

```bash
sudo bash install.sh --show-secrets
```

已改密则需走账号找回流程。

## 安装目录已存在

安装器不会覆盖已有数据：

- 升级：使用 `deploy/upgrade/upgrade.sh`；
- 不保留数据重装：`sudo bash install.sh --reinstall`（不可逆）。

## 上传失败

检查磁盘空间、`UPLOAD_MAX_MB`，以及反向代理的 `client_max_body_size` 是否一致。

## 页面能打开但登录失败

检查账号状态、口令是否已过期、服务器时间是否同步。

## 如何反馈

附上 `docker compose ps`、`docker compose logs app` 的关键片段、健康检查输出与版本号。
