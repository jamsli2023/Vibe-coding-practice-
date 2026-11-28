# Octop 机房部署指南（高中信息科技课堂版）

> [Octop](https://github.com/TencentCloud/Octop) 是腾讯开源的自托管多用户多 Agent AI 助手平台（⭐12k+，MIT 协议）。本指南面向**高中机房场景**：教师机部署一次，学生通过浏览器使用，并完成面向未成年人的**权限收紧**。
>
> ⚠️ 当前上游版本为 v1.0.3**b8**（Beta），正式课前请先完整试运行一轮。

## 1. 部署架构

```
机房局域网
├── 教师机 / 机房服务器（部署 Octop，常开）
│     └── Docker: Octop  →  端口 8088
│           ├── 模型：DashScope(通义/DeepSeek) API 或 Ollama 本地模型
│           └── 数据：~/.octop/（SQLite；整班并发建议 PostgreSQL）
└── 学生机（零安装）：浏览器访问 http://<教师机IP>:8088
```

**硬件建议**：教师机/服务器 16GB 内存以上（API 模式 8GB 可跑但并发吃紧）；走 Ollama 本地模型需 GPU/更高配置，机房首选 **API 模式**控制成本。

## 2. 部署方式（三选一）

### 方案 A：教师机 Docker 部署（推荐）

```bash
git clone https://github.com/TencentCloud/Octop.git
cd Octop

# 国内环境直接拉官方镜像（推荐）
docker compose -f deploy/docker/docker-compose.cn.yml up -d

# 或完整构建本地镜像
docker compose -f deploy/docker/docker-compose.yml up -d
```

首次启动两种情况：
- 环境变量 `OCTOP_DEFAULT_PASSWORD` 设置了合格密码（≥8 位且含字母+数字）→ 自动创建管理员，凭据在 `/data/.octop/credential.txt`
- 未设置 → 打开页面走设置向导（向导口令在 `/data/.octop/octop-login.txt`）

端口默认 **8088**，可用 `OCTOP_PORT` 修改；`OCTOP_ADMIN_USERNAME` 可覆盖管理员用户名。

### 方案 B：教师机为 Windows 且无 Docker

```powershell
irm https://download.octop.cloud/octop/scripts/install.ps1 | iex
# 新开终端后：
octop init     # 交互式向导：创建数据库、JWT 密钥、首个管理员账号
octop run --host 0.0.0.0 --port 8088
# 注册为系统服务（开机自启，机房推荐）
octop service start
```

### 方案 C：腾讯轻量云（机房内网出不去或教师机配置不足时）

README 提供"部署到轻量云"一键镜像入口，选广州地域，部署后学生在机房内访问云服务器 IP（注意学校出口与内网策略）。

## 3. 模型配置

```bash
octop models          # 查看/设置模型
octop provider list   # 查看供应商
```

| 方案 | 配置 | 适合 |
|------|------|------|
| **DashScope 通义千问（推荐）** | 控制台 → 供应商 → DashScope，填 API Key（百炼平台申请） | 机房首选，成本低、稳定、国内直连 |
| DeepSeek / 其他 OpenAI 兼容 | 供应商选 "OpenAI 兼容 API"，BaseURL + Key | 同上 |
| Ollama 本地模型 | 供应商选 Ollama，指向 `http://<服务器IP>:11434` | 服务器有 GPU、要求零外网 API 时 |

> 💡 成本控制：教师统一充值/配置 API Key，不要把 Key 发给学生；观察一节课的实际 Token 用量后再定额度。

## 4. 🔒 学生权限收紧清单（部署后必做）

面向未成年人使用，以下每一项都要过一遍（控制台界面路径可能随版本微调，以实际界面为准）：

| # | 检查项 | 操作 |
|---|--------|------|
| 1 | **账号由教师统一创建** | `octop user list` 确认账号体系；学生账号用"姓名拼音+学号"命名，禁止自行注册 |
| 2 | **禁用 Shell / 终端 AI** | 学生 Agent 不授予终端/Shell 类工具——这是最大风险面 |
| 3 | **禁用浏览器自动化** | 关闭无头浏览器会话工具，避免学生操控网页 |
| 4 | **禁用远程桌面** | 不开启远程桌面/桌面控制组件 |
| 5 | **关闭 IM 通道** | 不配置微信/QQ/飞书等通道，只保留 Web 控制台 |
| 6 | **开启工具审批** | 保留"工具审批"开启状态，敏感操作需教师确认 |
| 7 | **只发"课助教"专家** | 在专家库创建「信息科技课助教」，系统提示词限定只回答课程相关内容、拒绝无关话题，学生对话仅指向该专家 |
| 8 | **挂载课程知识库** | 上传课程标准、课件、项目任务卡到知识库，让回答锚定教学内容 |
| 9 | **数据备份** | `octop backup`；Docker 用户注意挂载卷 `~/.octop` 的持久化 |
| 10 | **机房出口策略** | 服务器仅监听内网（`--host 0.0.0.0` 时确认机房网段），不要暴露公网 8088 |

## 5. 课堂使用流程建议

1. **课前**：教师确认服务运行（`docker ps` / `octop service status`）、知识库已更新
2. **课中**：学生浏览器打开 `http://<教师机IP>:8088` 登录 → 切换到「信息科技课助教」提问 → 学生把有价值的对话过程记入作品提交的 Prompt 记录
3. **课后**：学生到「作品收集评价系统」（本仓库 `tools/`）提交作品与 Prompt/迭代记录 → 教师三维评分
4. **每学期**：`octop backup` 备份一次数据，升级前先备份

## 6. AI 素养教学结合点

Octop 本身就是一套现成的教学素材，对应必修1与人工智能素养课程：

| Octop 概念 | 可演示的教学内容 |
|-----------|------------------|
| 多 Agent / 专家库 | 什么是智能体（Agent）？角色设定如何影响回答 |
| 知识库 RAG | 检索增强生成：为什么"挂了课件的 AI"回答更准 |
| 记忆系统 | AI 的"长期记忆"是怎么实现的 |
| 工具审批 | AI 安全：为什么 AI 执行操作要人审核（可作为讨论课素材） |

## 7. 常见问题

| 问题 | 处理 |
|------|------|
| GHCR 镜像拉取失败 | 用 `deploy/docker/docker-compose.cn.yml`（国内源） |
| 学生打不开页面 | 确认 `--host 0.0.0.0` 或端口映射 `-p 8088:8088`；检查机房防火墙 |
| 回答质量差 | 检查模型供应商配置；给专家挂知识库；调高上下文 |
| 升级 | `octop update`（数据保留）；Docker 拉新镜像重建，升级前 `octop backup` |
| 忘记管理员密码 | 重建管理员或按官方文档重置 JWT/凭据文件 |

## 8. 相关链接

- 仓库：https://github.com/TencentCloud/Octop （README_CN.md 有完整变量表与 Helm/K8s 部署）
- 部署参考：`deploy/docker/README`、`deploy/helm/octop/README_CN.md`
