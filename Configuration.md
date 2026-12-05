# 配置项

所有运行配置位于安装目录下的 `.env`（默认 `/opt/mlps-oms/.env`，权限 600）。以下为常用配置项。

## 数据库

| 变量 | 说明 |
|---|---|
| `DB_HOST` / `DB_PORT` | 数据库地址与端口；容器内使用服务名 `mysql` |
| `DB_NAME` | 数据库名 |
| `DB_USER` / `DB_PASSWORD` | 业务账号与口令 |
| `DB_ROOT_PASSWORD` / `MYSQL_ROOT_PASSWORD` | 高权限账号口令，仅安装与备份使用 |

## 会话与密钥

| 变量 | 说明 |
|---|---|
| `JWT_SECRET` | 令牌签名密钥，建议 32 字节随机值 |
| `SESSION_SECRET` | 会话密钥，建议 32 字节随机值 |
| `BACKUP_PASSPHRASE` | 备份加密口令；遗失后旧备份无法恢复 |
| `RESTORE_PASSWORD` | 恢复操作独立口令 |

## 网络与 TLS

| 变量 | 说明 |
|---|---|
| `APP_PORT` / `HTTP_ADDR` | 应用监听端口与地址 |
| `TLS_ENABLED` | 是否启用应用内 HTTPS |
| `TLS_ADDR` | HTTPS 监听地址，默认 `:8443` |
| `HTTPS_CERT_FILE` / `HTTPS_KEY_FILE` | 证书与私钥路径 |
| `HTTP_REDIRECT_TO_HTTPS` | 是否将 HTTP 跳转到 HTTPS |
| `TRUSTED_PROXIES` | 受信反向代理地址或网段，支持 CIDR |

## 其他

| 变量 | 说明 |
|---|---|
| `AUDIT_RETENTION_DAYS` | 审计日志保留天数，`0` 表示不自动清理 |
| `UPLOAD_MAX_MB` | 上传大小上限，需与反向代理配置一致 |

## 安全要求

- 不要使用弱口令或示例值；安装器默认生成随机强口令。
- 不要把 `.env`、证书私钥、备份口令提交到仓库或工单系统。
- 修改密钥会导致现有会话失效，请在维护窗口操作。
- 启用反向代理后必须正确配置 `TRUSTED_PROXIES`，否则审计记录的是代理地址。
