# 模块说明

系统（医院信息科运维管理系统，仓库 `hospital-oms`，镜像与容器名沿用 `mlps-oms`）是 Go 单体服务 + MySQL 8.0，前端为 `public/` 下的静态页面，由服务端直接托管。页面按模块分组如下（括号内为页面文件）。

## 登录与账号

- 登录（`index.html`）：账号密码 + 算术验证码；多角色账号先选身份再签发令牌；登录页展示系统功能导览与两大核心模块。
- 首次改密（`password.html`）：一次性口令登录后强制改密，改完清空一次性口令文件。
- 登录后默认进入系统首页（`mlps-home.html`），左侧菜单默认全收缩并按标签页记忆展开状态。

## 信息科运维主系统

| 模块 | 页面 | 主要数据 |
|---|---|---|
| 系统首页 | `mlps-home.html`、`mlps-home-dashboard.js` | 16 个功能分区总览（等保、工单、告警、漏洞、网络、资产、预算采购、项目全流程、应急演练、知识库与 AI 等），复用只读接口并按权限裁剪 |
| 定级备案与等保测评 | `mlps-grade-objects.html`、`mlps-filing.html`、`mlps-filings.html`、`mlps-evals.html`、`mlps-eval-issues.html` | 定级对象、表一~表六、备案证、测评项目、问题清单 |
| 资产管理 | `mlps-assets.html`、`mlps-suppliers.html` | 资产台账、供应商与合同、存储介质、外来人员进机房审批 |
| 漏洞与渗透 | `mlps-vuln-scans.html`、`mlps-vuln-ledger.html`、`mlps-vuln-workorders.html`、`mlps-vuln-authz.html` | 扫描任务、漏洞台账、整改工单、扫描授权 |
| 安全事件 | `mlps-sec-incidents.html`、`mlps-sec-stats.html`、`mlps-sec-reports.html`、`mlps-sec-feedback.html` | 事件台账、统计、上报、处置反馈单 |
| 安全设备告警 | `mlps-observe-alerts.html`、`mlps-alert-agg.html` | 雷池 WAF / 深信服 SIP Syslog / SIP-Logger 采集的告警与事件；IP 索引去重聚合、处置状态筛选、批量转工单、批量加白（观察白名单）、告警 AI 解读与工单草稿确认 |
| 网络与边界 | `mlps-net-objects.html`、`mlps-net-topology.html`、`mlps-net-changes.html`、`mlps-net-access.html`、`mlps-net-checks.html` | 网络对象、拓扑版本、策略变更、远程接入、检查项 |
| 预算及采购 | `mlps-pm-budgets.html`、`mlps-pm-budget-dashboard.html`、`mlps-pm-flow.html`、`mlps-pm-requirements.html`、`mlps-pm-projects.html`、`mlps-pm-survey.html`、`mlps-pm-procurement.html`、`mlps-pm-deliveries.html`、`mlps-pm-acceptance.html`、`mlps-pm-payments.html`、`mlps-pm-warranty.html`、`mlps-pm-dashboard.html` | 预算编制（预算理由必填）、预算看板、预算调整（0275 调增/调减与历史）、采购全流程管理（需求工单→调研→立项→采购协同→到货→验收→付款→质保预警） |
| 项目全流程管理 | `mlps-pm-lc-hub.html`、`mlps-pm-lc-projects.html`、`mlps-pm-lc-project.html`、`mlps-pm-lc-approvals.html`、`mlps-pm-lc-archives.html`、`mlps-pm-lc-warranty.html`、`mlps-pm-lc-reminders.html`、`mlps-pm-lc-evaluations.html`、`mlps-pm-lc-acceptance-pay.html`、`mlps-pm-lc-collab.html`、`mlps-pm-lc-supplier.html` | 建设项目台账、报批台账、档案库、质保运维、提醒中心、后评价与供应商绩效、验收付款台账、项目协同视图、供应商只读协同页 |
| 工单与绩效 | `mlps-tickets.html`、`mlps-ticket-performance.html`、`mlps-kb.html`、`ticket-report.html` | 运维工单闭环、问题分类字典与使用次数（0271/0274）、AI 处置助手、外部系统接入、工作量与绩效（影子运行/暂停计时/手工调整）、值班排班、知识库词条与审核入库；外部上报终端免登录上报 |
| 知识库与 AI 助手 | `mlps-kb.html`、`mlps-settings-ai.html`、全局 `Ctrl+K` 命令面板 | 知识库检索/维护、AI 问答（SSE 流式、多轮追问、引用跳转）、实时数据只读查询、知识治理看板、模型配置 |
| 制度与运维记录 | `mlps-records.html`、`mlps-form-home.html`、`mlps-form.html`、`mlps-module.html` | 制度评审、审批、巡检、培训、备份、外来人员等 JL-3 表单记录 |
| 报表与导出 | `mlps-reports.html`、`mlps-exports.html`、`mlps-verify.html`、`mlps-screen-*.html` | 报表、导出任务（`gp_export_job`）、校验码回查、各业务大屏 |
| 本系统审计 | `mlps-audit.html` | 事件日志（检索/导出）、异常告警（扫描/处置）、审计报告（按月生成）；哈希链校验（`GET /api/mlps/audit/verify`） |
| 应急代行 | `mlps-emergency.html` | 平台管理员申请限时授权、关闭授权；审计管理员事后复核 |
| 系统设置 | `mlps-settings-hub.html` 及各页签页 | 统一入口（仅平台管理员）：角色授权矩阵、数据分类分级台账、表单角色使用权限、工单绩效规则、AI 助手配置、安全设备接入、工单问题分类、业务系统设备对应、印章管理、知识库分类、预算基础设置、值班排班、通知与备份 |

## AI 助手（1.5.3 起）

- **入口**：任意主系统页面按 `Ctrl+K` 打开命令面板，默认停在「AI 助手」页签；输入即对话，支持多轮追问、新会话、Esc 关闭、移动端顶栏按钮；「知识库检索」保留为同面板第二页签；外部单位角色无入口。
- **能力**：混合 RAG（已发布词条 `gp_kb_entry` + 已闭环工单及处理时间线，关键词 + 向量 RRF 融合）；SSE 流式问答；长会话上下文压缩；实时数据只读查询（按 RBAC 与数据范围裁剪并写审计）；工单「AI 处置助手」（建议/相似工单/处置记录草稿，仅填入表单不直接改单）；告警「AI 解读」与工单草稿确认；知识治理看板。
- **模型接入**：Ollama（`/api/chat`、`/api/embed` 等）或 OpenAI 兼容服务；模型地址、模型名、超时、并发、开关与检索参数在「系统设置 → AI 助手配置」维护（`settings` 表 `ai.config`）；`AI_MODEL_KEY` 为可选的 API Key 加密密钥。模型不可用时自动降级为关键词检索，本系统不内置模型或推理服务。
- **数据安全**：凭据/密钥/手机号脱敏；本院设备与 IP 只取台账数据；越权内容与口令不外泄；问答会话、引用与反馈落库并按保留期清理。

## 应急演练子系统（保留）

| 模块 | 页面 | 说明 |
|---|---|---|
| 指挥台 | `dashboard.html` | 项目态势与关键指标 |
| 工作台 | `workbench.html` | 个人任务、代填标记 |
| 协同 | `collab.html` | 角色协同与消息 |
| 项目 | `projects.html` | 演练项目、参演角色 |
| 证据 | `evidence.html` | 截图/文件取证 |
| 复盘 | `replay.html` | 时间线与回放 |
| 考评 | `evaluation.html` | 自动评分与人工修正 |
| 台账 | `ledger.html` | 演练台账 |
| 知识库 | `knowledge.html` | 预案与制度条目 |
| 监视大屏 | `screen.html` | 只读大屏 |
| 剧本 | `scenarios.html`、`drill-roles.html` | 剧本与节点、角色定义 |
| 报告 | `report.html` | 复盘报告与 PDF 导出 |

## 表单引擎（JL-3）

- 主系统表单入口：表单首页 `mlps-form-home.html`（`?code=JL-3-xx`）、单表单填报 `mlps-form.html`（`mlps-form.js` + `mlps-form-panels.js`，含签名/用印）、按模块的记录表单目录 `mlps-module.html`、填报记录与漏填统计 `mlps-records.html`。
- 旧页面 `gp.html`、`gp-form.html`、`dictionary.html` 已下线，仅剩占位跳转（字典并入系统设置）。
- 模板共 33 张（JL-3-01 ~ JL-3-34，缺号按实际模板表为准）；表单定义/版本/菜单由 `gp_form_def`/`gp_form_menu` 等库表驱动，导出走 Word/PDF/OFD 与印章流程。
- 1.4.x 增强：连续签署提示（0256）、表单角色身份（0252）、步骤角色映射、JL-3-04 外来人员进机房（陪同人按部门授权 0254）。

## 应急演练子系统入口

- 主系统菜单"进入应急演练"→ 多角色账号弹身份选择 → `POST /api/auth/switch-role` 换令牌后按新身份落地 `dashboard.html` / `workbench.html` / `collab.html`；"返回等保工作台"凭 `mlps_return_role` 切回。
- 演练记录表单 JL-3-28/29/30 已回挂主系统表单引擎。

## 共通约定

- 主系统外壳为 `public/mlps-shell.js`（命名空间 `window.MLPS`）：菜单由服务端 `GET /api/mlps/nav` 按角色裁剪下发，含 `modules/writable/deletable/approvable` 权限位与 `canViewAssetCredentials` 等能力位，前端不硬编码角色权限。
- 演练子系统共享 `public/app.js` 的导航骨架与品牌占位（`data-brand="unit|system|version"`），单位名、系统名、版本均由服务端 `/api/system/brand` 与 `/api/health` 提供，不在页面里硬编码；1.6.0 起默认系统名为「医院信息科运维管理系统」。
- 权限由主系统模块矩阵（`internal/auth/mlps_rbac.go`）与 `sys_role_permission`（角色 × 资源 × 动作，统一授权灰度）控制，页面侧只做展示裁剪，最终以服务端校验为准。详见 [权限矩阵](Permissions)。
