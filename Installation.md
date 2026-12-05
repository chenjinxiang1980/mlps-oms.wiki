# 安装

最终用户不需要 Go、Node.js/npm，也不需要源码。只需要一台 x86_64 Linux（优先 openEuler 24.03 LTS-SP1）和 Docker 环境。

## 前置条件

| 项 | 要求 |
|---|---|
| 系统 | x86_64 Linux；优先 openEuler 24.03 LTS-SP1；统信 UOS Server 20 兼容可选 |
| 权限 | root（`sudo`） |
| 内存 | ≥ 2 GB |
| 磁盘 | 安装目录 ≥ 3 GB 可用（建议 ≥ 5 GB）；离线另需两个镜像 tar（约 450 MB） |
| 端口 | 8090（应用）；3306 仅本机；启用 TLS 时 8443 |
| 目录 | 默认 `/opt/mlps-oms`；自定义时父目录必须已存在 |
| 网络 | 在线需可达 GHCR 或华为云 SWR；离线不需要外网 |

## 在线安装

```bash
sudo mkdir -p /opt/mlps-oms-installer
cd /opt/mlps-oms-installer
sudo curl -fsSL -o install.sh \
  https://gitee.com/habeas/mlps-oms/raw/main/deploy/install/install.sh
sudo bash install.sh --image-source swr
```

国外网络使用 GitHub raw 与 `--image-source ghcr`。`install.sh` 已内嵌基线快照，无需额外下载 baseline 文件。

## 离线安装

在可联网机器导出镜像：

```bash
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:<版本>
docker tag  swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:<版本> mlps-oms:<版本>
docker save mlps-oms:<版本> | gzip -1 > mlps-oms-<版本>.tar.gz
docker pull mysql:8.0
docker save mysql:8.0 | gzip -1 > mysql-8.0.tar.gz
```

将 `install.sh` 与两个 tar 放入目标机同一目录后执行：

```bash
sudo bash install.sh --mode offline
```

## 安装后

- 浏览器访问 `http://<服务器IP>:8090`。
- 健康检查：`curl -fsS http://127.0.0.1:8090/api/health`。
- 初始管理员账号与一次性口令由安装器生成，安装结束时只打印一次，并写入安装目录 `.env`（权限 600）。
- 首次登录必须立即修改口令。
- 安装目录已存在时安装器不会覆盖；升级见[升级](Upgrade)。

## 更多

完整参数、TLS、故障处置见仓库 `docs/install-docker.md` 与 `docs/operations.md`。
