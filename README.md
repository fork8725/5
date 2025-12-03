# AeroNetB 设备与工艺协同数据库（5.2 仪表盘版）使用说明

本项目是一个基于 FastAPI + SQLAlchemy 的轻量级后台与前端仪表盘，已实现《AeroNetB Aerospace 设备与工艺协同数据库设计说明书》“五、逻辑数据模型设计（5.2）”中的三张核心业务表：
- 设备精度档案（equipmentprecisionarchive）
- 工艺参数方案（processparamscheme）
- 设备工艺匹配（equipmentprocessmatch）

并提供对应的 REST API 与前端仪表盘页面用于浏览、检索、创建和删除数据。

## 环境准备

1. 安装 Python（推荐 3.8+）。
2. 安装依赖：

```powershell
pip install -r C:\Users\W\Desktop\Assesment\5\requirements.txt
```

> 说明：默认使用 SQLite 数据库，数据文件为 `app.db`，无需额外配置即可运行。

## 启动服务

在 PowerShell 中运行：

```powershell
python C:\Users\W\Desktop\Assesment\5\main.py
```

成功启动后，默认监听：
- API 根地址：http://127.0.0.1:8000/
- 仪表盘页面：http://127.0.0.1:8000/dashboard

首次启动会自动在数据库中创建一个管理员用户：
- 用户名：`admin`
- 密码：`admin123`

## 仪表盘使用

1. 打开浏览器访问 `http://127.0.0.1:8000/dashboard`。
2. 使用上方登录框登录（仅管理员可创建/删除数据）。
3. 顶部三个标签切换数据集：
   - 设备精度档案
   - 工艺参数方案
   - 设备工艺匹配
4. 支持：
   - 搜索（当前页内 JSON 包含式检索）
   - 分页浏览
   - 管理员创建记录（右侧表单）
   - 管理员删除记录（表格行内“删除”）

## API 说明（简要）

以下接口均返回 JSON；除读取列表接口外，创建/删除需要管理员登录（在仪表盘登录后自动携带 token）。

- 设备精度档案 EquipmentPrecisionArchive
  - 列表：`GET /equipment-precision-archives`
  - 创建：`POST /equipment-precision-archives`
  - 删除：`DELETE /equipment-precision-archives/{precisionarchiveid}`

- 工艺参数方案 ProcessParamScheme
  - 列表：`GET /process-param-schemes`
  - 创建：`POST /process-param-schemes`
  - 删除：`DELETE /process-param-schemes/{schemeid}`

- 设备工艺匹配 EquipmentProcessMatch
  - 列表：`GET /equipment-process-matches`
  - 创建：`POST /equipment-process-matches`
  - 删除：`DELETE /equipment-process-matches/{matchid}`

- 登录与用户
  - 登录：`POST /auth/login`（表单：username、password、grant_type=password）
  - 当前用户：`GET /me`（需要 Authorization: Bearer <token>）

> 额外保留的接口：原材料追溯记录、批次追溯关系、质量风险预警的 CRUD 也在 `main.py` 中，仪表盘当前聚焦 5.2 三张表。

## 快速自测

1. 启动服务后，在仪表盘登录为 admin。
2. 在“工艺参数方案”页创建一条记录（方案ID、部件ID、工艺类型、适用设备类型、核心参数 JSON 等）。
3. 切换到“设备工艺匹配”页，使用刚创建的 `schemeid` 创建匹配记录。
4. 在“设备精度档案”页创建若干检测记录。
5. 使用顶部搜索输入框检索关键字（例如设备ID或方案ID）。

## 常见问题

- 仪表盘没有数据？请先登录为 admin 并通过右侧表单创建记录。
- 创建工艺匹配时报错 `schemeid not found`？需要先创建对应的工艺参数方案。
- `app.db` 没有出现新表？确认已运行 `main.py` 并看到无错误；应用启动时会调用 `Base.metadata.create_all` 自动建表。

## 进阶与扩展

- 迁移到 PostgreSQL：设计文档建议核心业务层使用 PostgreSQL 16 与 JSONB；可把 `SQLALCHEMY_DATABASE_URL` 切换为 PostgreSQL 连接串，随后使用 Alembic 管理迁移。
- 增加编辑/更新：可为三张表增加 PUT/PATCH 接口，并在仪表盘提供行内编辑或弹窗编辑。
- 权限与审计：根据第 7 章权限与审计要求，扩展 RBAC 与操作日志记录。

## 文件结构（简要）

- `main.py`：FastAPI 应用、路由与 Pydantic 模型
- `models.py`：SQLAlchemy ORM 模型（含 5.2 三张表）
- `templates/index.html`：仪表盘前端页面
- `static/styles.css`：仪表盘样式
- `AeroNetB Aerospace 设备与工艺协同数据库设计说明书.md`：设计文档
- `requirements.txt`：Python 依赖
- `app.db`：SQLite 数据库文件（首次运行创建）

---
如需我继续添加更详细的接口文档或示例请求（HTTP 测试脚本），请告知。
