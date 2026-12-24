# ADM Cube

ADM Cube 是面向科研团队的基础设施平台。成员使用一个 **Cube ID** 登录个人中心，连接计算节点、查看资源用量、调用 AI 模型，或与合作者共同撰写 LaTeX 论文。

[平台文档](https://github.com/adm-cube-infra/Docs) · [部署顺序](https://github.com/adm-cube-infra/Docs/blob/main/deployment/README.md) · [权限对照](https://github.com/adm-cube-infra/Docs/blob/main/admin-guide/iam-permissions.md) · [开发待办](https://github.com/adm-cube-infra/Docs/blob/main/TODO.md)

## 从个人中心开始

登录 Cube Portal 后，个人中心会列出你有权使用的应用和计算节点。选择网页应用即可通过统一认证进入对应的工作台。连接计算节点时，可以在个人中心登记 SSH 公钥，查看节点地址和端口。

| 我想做什么 | 在哪里操作 |
| --- | --- |
| 连接计算节点 | 在 **Cube Portal** 查看各节点的内网地址、已获授权的外网入口和 SSH 权限 |
| 查看实验消耗了多少资源 | 在 **Cube Usage** 按节点和时间段查询个人 CPU、内存与 GPU 用量，导出 CSV 或 XLSX 报表 |
| 在研究代码中调用模型 | 在 **Cube AI** 创建 API 密钥，查看调用记录和用量 |
| 协作撰写论文 | 在 **Ayakaleaf** 共同编辑 LaTeX 项目、管理 BibTeX 文献，或通过 Git 同步源码 |
| 结束其他设备上的登录 | 在 **Cube Portal** 分别管理网页和 SSH 会话，可单独断开一条 SSH 连接，也可按计算节点批量断开 |

## 一个身份，按需授权

**已有账号可逐个迁移。** 同一成员可以在不同节点保留各自的 Linux UID 和主目录。超级管理员分别关联节点账号和台账历史记录，成员按授权查看对应时间段的用量。账号关联不会自动授予 SSH 登录权。

**权限按应用和节点分别分配。** 同一位成员可以管理一台计算节点，在另一台上只有 SSH 登录权限，同时以普通用户身份使用 AI 和论文协作服务。管理员可以通过角色批量授权，提交前预览最终权限，提交后查看各服务和节点的生效进度。

**网页和 SSH 会话分开管理。** 在电脑上退出一个通过 Cube ID 登录的网页应用，同一浏览器中的关联网页会话会一并退出。手机上的登录和正在运行的 SSH 会话保持独立。

## 管理与维护

管理员提交授权前可以按账号和应用核对权限变化，查看预计断开的 SSH 会话和受影响的任务。超级管理员降权需要另一位超级管理员操作。

目录查询、权限同步和统一退出使用独立的服务账号。超级管理员可以从门户轮换服务凭据，核对分发结果。详见[凭据轮换与网络维护](https://github.com/adm-cube-infra/Docs/blob/main/superadmin-guide/changes.md)。

## 部署顺序

1. 在管理机使用 [Toolkit](https://github.com/adm-cube-infra/Toolkit) 的 `bin/init` 和 `bin/up` 安装 Cube SSO 与 Cube Portal，验证统一登录和 LDAPS。
2. 在门户按需登记业务站点、计算节点和 BMC。计算节点逐台确认启用。Usage 可先空载部署，节点接入后再配置采集和转发。
3. 同一类服务可以登记多个实例，各自领取配置、分配权限并查看回执。存量账号按站点迁移，AI 密钥和 Git 令牌在关联变更后需要重新签发。

## 代码与部署

Cube SSO 与 Cube Portal 部署在同一台管理主机上。SSO 负责身份认证，Portal 管理成员、角色、应用和会话。计算节点和业务应用按需逐个接入，同一类服务可以登记多个实例。

| 组件 | 职责 | Cube ID 集成分支 |
| --- | --- | --- |
| Cube Toolkit | 管理端首次部署、门户配置接入和实例生命周期管理 | [Toolkit · main](https://github.com/adm-cube-infra/Toolkit/tree/main) · [部署指南](https://github.com/adm-cube-infra/Docs/blob/main/deployment/toolkit.md) |
| Cube SSO | 基于 authentik 提供 OIDC 登录、LDAP 目录与网页单点退出 | [SSO · main](https://github.com/adm-cube-infra/SSO/tree/main) · [部署指南](https://github.com/adm-cube-infra/SSO/blob/main/Deploy.md) |
| Cube Portal | 个人中心、IAM 管理控制台、身份关联与策略下发 | [Portal · main](https://github.com/adm-cube-infra/Portal/tree/main) · [部署指南](https://github.com/adm-cube-infra/Portal/blob/main/Deploy.md) |
| Cube Compute | 接入计算节点，按节点执行 SSH、外网访问和 sudo 授权，回报会话与策略状态 | [Compute · main](https://github.com/adm-cube-infra/Compute/tree/main) · [部署指南](https://github.com/adm-cube-infra/Compute/blob/main/Deploy.md) |
| Cube BMC | 按设备登记 RADIUS 配置、授予管理员权限和撤权 | [BMC · main](https://github.com/adm-cube-infra/BMC/tree/main) · [部署指南](https://github.com/adm-cube-infra/BMC/blob/main/Deploy.md) |
| Cube Usage | 节点采集、实时监控、跨节点统计与报表导出 | [Usage · cube-main](https://github.com/adm-cube-infra/Usage/tree/cube-main) · [部署指南](https://github.com/adm-cube-infra/Usage/blob/cube-main/Deploy.md) |
| Cube AI | 模型路由、API 密钥管理、按用户限流和用量统计 | [AI · main](https://github.com/adm-cube-infra/AI/tree/main) · [部署指南](https://github.com/adm-cube-infra/AI/blob/main/Deploy.md) |
| Ayakaleaf | 在线 LaTeX 协作、管理员身份同步与 Git 访问控制 | [Ayakaleaf · cube-server-pro](https://github.com/adm-cube-infra/Ayakaleaf/tree/cube-server-pro) · [部署指南](https://github.com/adm-cube-infra/Ayakaleaf/blob/cube-server-pro/Deploy.md) |

Usage 默认使用 `cube-main`，Ayakaleaf 默认使用 `cube-server-pro`。原分支继续维护[独立版资源台账](https://github.com/adm-cube-infra/Usage/tree/main)和[独立版论文协作站点](https://github.com/adm-cube-infra/Ayakaleaf/tree/server-pro)。

## 应用文档与运维工具

[Cube AI 文档](https://github.com/adm-cube-infra/AI-docs) · [Ayakaleaf 文档](https://github.com/adm-cube-infra/Ayakaleaf-docs) · [Ayakaleaf 部署工具](https://github.com/adm-cube-infra/Ayakaleaf-toolkit) · [TeX Live 沙箱镜像](https://github.com/adm-cube-infra/Ayakaleaf-texlive-full)
