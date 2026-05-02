# 安装与配置指南

本文详细说明如何从零部署 MijiaPilot（米家 × MCP × AI Agent × HomeKit 全桥接智能家居平台）。

## 环境要求

| 依赖 | 最低版本 | 说明 |
|------|----------|------|
| Python | 3.9+ | 推荐 3.10 或 3.11 |
| MySQL | 5.7+ | 推荐 8.0，需支持 utf8mb4 |
| pip | 最新 | 用于安装 Python 依赖 |
| Git | 任意 | 克隆仓库 |

## 1. 克隆项目

```bash
git clone https://github.com/handsomejustin/mijia-control.git
cd mijia-control
```

## 2. 创建虚拟环境

```bash
python -m venv venv

# Linux / macOS
source venv/bin/activate

# Windows (CMD)
venv\Scripts\activate

# Windows (PowerShell)
venv\Scripts\Activate.ps1
```

## 3. 安装依赖

```bash
# 安装运行时 + 开发依赖
pip install -e ".[dev]"
```

这会自动安装以下核心依赖：

| 包 | 用途 |
|----|------|
| flask >= 3.0 | Web 框架 |
| flask-sqlalchemy >= 3.1 | ORM |
| flask-migrate >= 4.0 | 数据库迁移 (Alembic) |
| flask-jwt-extended >= 4.6 | JWT 认证 |
| flask-socketio >= 5.3 | 实时通信 |
| mijiaAPI >= 3.0 | 米家设备 SDK |
| marshmallow >= 3.21 | 数据序列化/校验 |
| flasgger >= 0.9 | Swagger API 文档 |
| gunicorn >= 22.0 | 生产服务器 |

仅安装运行时依赖（不需要开发工具时）：

```bash
pip install -e .
```

## 4. 配置环境变量

复制示例文件并编辑：

```bash
cp .env.example .env
```

### `.env` 完整配置说明

```env
# ---- 必填 ----

# Flask 应用标识，不要修改
FLASK_APP=app:create_app

# 运行环境：development / testing / production
FLASK_ENV=development

# Flask 会话加密密钥（生产环境务必使用随机字符串）
# 生成方式：python -c "import secrets; print(secrets.token_hex(32))"
SECRET_KEY=your-secret-key-here

# MySQL 数据库连接字符串
# 格式：mysql+pymysql://用户名:密码@主机:端口/数据库名
DATABASE_URL=mysql+pymysql://user:password@127.0.0.1:3306/mijia

# JWT Token 加密密钥（生产环境务必使用随机字符串）
# 生成方式：python -c "import secrets; print(secrets.token_hex(32))"
JWT_SECRET_KEY=your-jwt-secret-key-here

# ---- 可选 ----

# go2rtc 摄像头流服务地址（不使用摄像头可留空或保持默认）
GO2RTC_URL=http://127.0.0.1:1984

# 测试数据库（仅开发/测试时需要）
TEST_DATABASE_URL=mysql+pymysql://user:password@127.0.0.1:3306/mijia_test
```

### 安全密钥生成

```bash
# 快速生成 SECRET_KEY
python -c "import secrets; print(secrets.token_hex(32))"

# 快速生成 JWT_SECRET_KEY
python -c "import secrets; print(secrets.token_hex(32))"
```

> ⚠️ **安全提示**：生产环境切勿使用默认密钥或示例中的 `your-secret-key-here`。

## 5. 初始化数据库

### 创建 MySQL 数据库

```bash
mysql -u root -p -e "CREATE DATABASE mijia CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

如果需要单独的测试库：

```bash
mysql -u root -p -e "CREATE DATABASE mijia_test CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

### 执行数据库迁移

```bash
flask db upgrade
```

迁移脚本位于 `migrations/versions/` 目录，会自动创建所需的全部表结构。

## 6. 启动服务

### 开发模式

```bash
python run.py
```

默认监听 `0.0.0.0:5000`，支持热重载和 SocketIO。

访问 http://127.0.0.1:5000 ，注册账号后即可使用。

### 生产模式

```bash
gunicorn --worker-class eventlet -w 1 -b 0.0.0.0:5000 "app:create_app()[0]"
```

> ⚠️ SocketIO 使用 `threading` 模式，生产环境建议配合 eventlet 或 gevent worker。

## 7. 验证安装

启动后检查以下端点确认服务正常：

| 端点 | 说明 |
|------|------|
| http://127.0.0.1:5000 | Web 管理界面 |
| http://127.0.0.1:5000/api/docs/ | Swagger API 文档 |
| http://127.0.0.1:5000/api/auth/register | 注册接口 |

CLI 也应该可用：

```bash
mijia-control --help
```

## 8. 绑定小米账号

1. 登录 Web 界面
2. 进入「小米账号」页面
3. 使用小米账号扫码绑定
4. 绑定成功后即可查看和控制设备

也可通过 CLI 绑定：

```bash
mijia-control login
mijia-control xiaomi status
```

## 摄像头支持（可选）

如需使用摄像头实时画面功能，需额外安装 [go2rtc](https://github.com/AlexxIT/go2rtc)：

1. 安装并启动 go2rtc
2. 参考 `go2rtc.yaml.example` 配置小米设备信息
3. 在 `.env` 中设置 `GO2RTC_URL`

## 常见问题

详见 [[FAQ]] 页面。

---

下一步：[[API Reference]] — 了解 REST API 的完整用法。
