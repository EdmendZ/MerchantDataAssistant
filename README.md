# Merchant Data Assistant（掌柜问数）

Merchant Data Assistant 是一个面向零售数据分析场景的自然语言问数示例项目。用户在网页中输入中文业务问题，后端通过元数据与指标知识库召回上下文、生成并校验 SQL、查询数据仓库，最后以流式进度和表格形式返回结果。

## 技术栈

- 前端：Vue 3、Vite
- 后端：Python 3.12、FastAPI、LangChain、LangGraph
- 大模型：DeepSeek（可在配置文件中更换模型）
- 数据与检索：MySQL 8、Elasticsearch 8、Qdrant
- 向量模型：BAAI/bge-large-zh-v1.5、Text Embeddings Inference
- 环境与依赖：Docker Compose、uv、npm

## 项目结构

```text
MerchantDataAssistant/
├─ assets/                 # 运行说明中的截图资源
├─ data-agent/             # FastAPI 后端与问数 Agent
│  ├─ app/                 # API、Agent、服务、仓储和模型代码
│  ├─ conf/                # 应用与元数据配置
│  ├─ prompts/             # SQL 生成、纠错和召回提示词
│  ├─ main.py              # 后端入口
│  └─ pyproject.toml       # Python 项目与依赖声明
├─ date-agent-frontend/    # Vue 3 前端（目录名沿用当前项目）
├─ docker/                 # MySQL、ES、Qdrant、Embedding 服务
└─ 项目运行说明文档.md       # 原始图文运行说明
```

## 环境要求

- Windows 10/11（当前命令以 PowerShell 为例）
- Docker Desktop，并支持 `docker compose`
- Python 3.12+
- [uv](https://docs.astral.sh/uv/)
- Node.js 20+ 与 npm

首次启动前请确认以下端口未被占用：

| 服务 | 端口 |
| --- | ---: |
| 前端 | 5173 |
| FastAPI 后端 | 8000 |
| MySQL | 3306 |
| Elasticsearch | 9200 |
| Kibana | 5601 |
| Qdrant HTTP / gRPC | 6333 / 6334 |
| Embedding | 8081 |

## 快速开始

### 1. 配置后端

编辑 `data-agent/conf/app_config.yaml`，检查 MySQL、Qdrant、Elasticsearch、Embedding 与大模型配置，尤其要将 `llm.api_key` 替换为自己的有效密钥。

该文件包含敏感信息，已加入 `.gitignore`，请勿提交真实 API Key。若其中曾写入并分享过真实密钥，请立即在对应平台撤销并重新生成。

### 2. 启动基础服务

如果使用项目附带的离线镜像包，先加载镜像：

```powershell
Set-Location .\docker
docker load -i .\all-images.tar
```

随后启动 MySQL、Elasticsearch、Kibana、Qdrant 和 Embedding 服务：

```powershell
docker compose up -d
docker compose ps
Set-Location ..
```

如果 MySQL 容器无法启动，请检查 Windows 中是否已有 MySQL 服务占用 `3306` 端口。可用以下命令查看服务日志：

```powershell
docker compose -f .\docker\docker-compose.yaml logs -f
```

### 3. 安装后端依赖并构建知识库

```powershell
Set-Location .\data-agent
uv sync
uv run python -m app.scripts.build_meta_knowledge
```

知识库构建脚本会读取 `conf/meta_config.yaml`，并将表、字段和指标元数据同步到 MySQL、Qdrant 与 Elasticsearch。首次运行前应等待所有 Docker 服务健康可用。

### 4. 启动后端

在 `data-agent` 目录执行：

```powershell
uv run python -m main
```

后端默认监听 `http://127.0.0.1:8000`，查询接口为 `POST /api/query`。

### 5. 启动前端

另开一个 PowerShell 窗口，在项目根目录执行：

```powershell
Set-Location .\date-agent-frontend
npm install
npm run dev
```

浏览器访问：<http://127.0.0.1:5173/>

Vite 开发服务器会将 `/api` 请求代理到 `http://localhost:8000`。

## 示例问题

- 华北地区销售总额
- 2025 年各地区平均销售额
- 各个地区 iPhone 去年卖了多少钱
- 各地区销量排名前三的商品

## 常用命令

构建前端生产文件：

```powershell
Set-Location .\date-agent-frontend
npm run build
```

停止基础服务：

```powershell
docker compose -f .\docker\docker-compose.yaml down
```

停止并删除 Docker 命名卷中的数据库及索引数据（不可恢复，请谨慎执行）：

```powershell
docker compose -f .\docker\docker-compose.yaml down -v
```

## 配置说明

- `data-agent/conf/app_config.yaml`：服务地址、数据库账号、日志与大模型配置。
- `data-agent/conf/meta_config.yaml`：需要同步的表、字段、别名及业务指标定义。
- `docker/docker-compose.yaml`：本地基础服务编排。
- `date-agent-frontend/vite.config.js`：前端开发服务器与 API 代理配置。

修改 `meta_config.yaml` 后，请重新执行知识库构建命令，使检索端的数据与最新元数据保持一致。

## 注意事项

- `docker/all-images.tar` 和本地模型权重体积很大，已由 `.gitignore` 排除，不建议提交到 Git。
- Python 虚拟环境、Node.js 依赖、前端构建产物、缓存和日志均不会进入版本库。
- 当前项目根目录尚未初始化 Git；如需启用版本管理，可在根目录执行 `git init`，再检查 `git status` 后提交。
- 生产环境请使用环境变量或密钥管理服务保存凭据，并限制数据库与中间件的网络访问范围。

