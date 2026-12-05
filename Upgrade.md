# 升级

升级通过目标镜像内置的迁移器完成，不需要源码。工具位于仓库 `deploy/upgrade/`。

## 升级前

1. 确认当前版本：

```bash
sudo bash deploy/upgrade/upgrade.sh --status --dir /opt/mlps-oms
```

2. 完成全量备份并确认可读。
3. 确认目标镜像可拉取（在线）或已导入（离线）。
4. 预留维护窗口。

## 执行

```bash
# 只检查，不变更
sudo bash deploy/upgrade/upgrade.sh --to <目标版本> --dry-run --dir /opt/mlps-oms

# 正式升级：备份 → 迁移 → 换镜像 → 健康检查；失败自动回滚
sudo bash deploy/upgrade/upgrade.sh --to <目标版本> --dir /opt/mlps-oms
```

常用参数：`--registry swr|ghcr`、`--offline --image-tar <文件>`、`--yes`、`--keep-backups <数量>`、`--recover-last`。

## 离线升级

```bash
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:<目标版本>
docker save swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:<目标版本> | gzip -1 > mlps-oms-<目标版本>.tar.gz

sudo bash deploy/upgrade/upgrade.sh --to <目标版本> \
  --offline --image-tar ./mlps-oms-<目标版本>.tar.gz --dir /opt/mlps-oms
```

## 回滚

升级失败时工具会自动回滚。人工回滚时，恢复升级前数据库备份与 `.env`、`docker-compose.yml` 副本，并将镜像切回原版本，然后启动并做健康检查。

## 注意

- 不要在业务高峰期升级。
- 不要跳过 `--dry-run`。
- 升级后立即验证登录、核心页面与健康检查。
