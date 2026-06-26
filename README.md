# FastAPI PostgreSQL 权限认证后端

这是一个后端 API 项目，基于 FastAPI 和 PostgreSQL 搭建，重点展示认证授权、数据库迁移、Docker 本地运行和自动化测试能力。

## 项目亮点

- 使用 `FastAPI` 构建异步 Web API，提供 OpenAPI 文档。
- 使用 `PostgreSQL 18`、`SQLAlchemy Async` 和 `asyncpg` 实现异步数据库访问。
- 使用 `Alembic` 管理数据库 schema 迁移。
- 实现用户注册、登录、当前用户查询、密码重置和账号删除。
- 使用 `JWT access token` 与数据库持久化的 `refresh token` 完成令牌刷新链路。
- 提供 `/probe/live` 和 `/probe/health` 健康检查接口，便于部署和监控接入。
- 使用 `Docker Compose` 启动本地 PostgreSQL 环境。
- 使用 `pytest`、`pytest-asyncio`、`pytest-cov` 覆盖认证链路和健康检查，当前验证结果为 `42 passed`、覆盖率 `100%`。
- 使用 GitHub Actions 运行测试、Ruff 检查、Mypy 类型检查和格式校验。

## 技术栈

`Python 3.14`、`FastAPI`、`PostgreSQL`、`SQLAlchemy Async`、`Alembic`、`JWT`、`Docker`、`pytest`、`GitHub Actions`

## 本地运行

```bash
docker compose up -d
.venv/Scripts/python.exe -m alembic upgrade head
.venv/Scripts/python.exe -m uvicorn app.main:app --reload --port 8000
```

访问：

- OpenAPI 文档：`http://127.0.0.1:8000/`
- 存活检查：`http://127.0.0.1:8000/probe/live`
- 数据库健康检查：`http://127.0.0.1:8000/probe/health`

## 测试

```bash
.venv/Scripts/python.exe -m pytest
```

