# 回滚

## 1.2.0 回滚要点

1.2.0 的 `0242_b4_b6_governance` 虽带 down 脚本，但生产回滚仍建议**整库恢复到升级前备份**，避免只回滚表结构而遗漏配置与已写入的审计/设置数据。

- **仅应用回退**：把镜像 tag 从 `1.2.0` 切回 `1.1` 并重建 app。数据库保留 0242 新增的表/列，旧代码不感知；不要长期运行这种混合状态。
- **完整回滚**：停 app → 通过恢复入口导入升级前备份（需 `RESTORE_PASSWORD` + 第二复核人）→ 重建 1.1 镜像 → 健康检查。
- **回滚后确认**：`/api/health` 版本、`schema_migrations` 末条、登录与关键台账；如 0242 已执行，回滚后 `gp_audit_chain`/`gp_emergency_access` 会消失，旧审计记录不受影响（新字段被忽略）。
- **镜像保留**：升级前保留 `mlps-oms:1.1`，不要 `docker image prune` 清理到只剩 1.2.0。

## 1.0.0 → 0.5.x 回退流程（历史模板）

本页以下内容描述 mlps-oms 1.0.0 回退到改名前的 `cyber-drill:1.0.49` 的完整流程。该流程已在测试环境实测通过（回滚栈健康、数据量与文件数不变），可作为现场模板。

## 前置条件

- 本机保留回滚镜像 `cyber-drill:1.0.49`（与 `mlps-oms:1.0.0` 并存，二者共用同一套数据卷）。
- 安装目录下保留两个文件：
  - `rollback-compose.yml`：项目名 `cyber-drill-rollback`，容器 `drill-app` / `drill-mysql`
  - `rollback.env`：由主 `.env` 复制，`DRILL_VERSION=1.0.49`，权限 `600`
- 数据卷沿用 `drill_drill-mysql-data`、`drill_drill-app-data`、`drill_drill-app-uploads`，回滚不复制、不迁移数据。

## 操作步骤

```bash
cd /opt/hospital-oms

# 1) 停当前栈（只停不删，保留容器便于回切）
docker compose -p mlps-oms stop app mysql

# 2) 起回滚栈
docker compose -p cyber-drill-rollback -f rollback-compose.yml up -d

# 3) 验证
curl -s http://127.0.0.1:8090/api/health          # version 应为 1.0.49
docker exec drill-app  sh -c 'find /opt/drill/uploads -type f | wc -l'
docker exec drill-mysql mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -N -B \
  -e "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='drill_system';
      SELECT COUNT(*) FROM drill_system.schema_migrations;"
```

确认无误后如需回切：

```bash
docker compose -p cyber-drill-rollback -f rollback-compose.yml down
docker compose -p mlps-oms up -d
curl -s http://127.0.0.1:8090/api/health          # version 应回到 1.0.0
```

## 验证基线（实测值）

| 项 | 回滚后 | 回切后 |
|---|---|---|
| `/api/health` | `service=cyber-drill-system`、`version=1.0.49` | `service=mlps-oms`、`version=1.0.0` |
| 数据表 | 140 | 140 |
| `schema_migrations` | 158 | 158 |
| 上传文件数 | 238 | 238 |

## 注意事项

1. **不能同时跑两个 MySQL**：回滚栈的 `drill-mysql` 与 `mlps-oms-mysql` 挂同一个数据目录，必须先停当前栈再起回滚栈，否则有损坏风险。
2. **端口冲突**：两套都占用 `8090` 与 `3306`，切换顺序不能颠倒。
3. **版本号来源**：回滚栈通过 `rollback.env` 的 `DRILL_VERSION=1.0.49` 显示版本，不要改主 `.env`，否则线上 mlps-oms 的版本标识会被带偏。
4. **数据库名不变**：仍为 `drill_system`，回滚不需要改库。
5. 回滚只适用于「应用镜像层」问题；若已执行过不兼容的 DDL 迁移，应先按 [备份与恢复](Backup-and-Restore) 还原数据库。
6. 面向最终用户交付时，`cyber-drill:1.0.49` 应作为 Release 附件镜像 tar 提供，不依赖本地构建缓存。
