# Heart-Mirror（心镜）

基于 Flask 的心理健康 / 情绪记录 Web 应用，包含道德人格测试与管理员后台，部署于 Railway。

## 功能简介

- 道德人格测试（多种测试模式）
- 情绪记录与数据可视化分析
- 管理员后台（超级管理员 / 受限管理员两级权限）
- 测试人员数据管理

## 技术栈

- 后端：Flask、SQLite、JWT（Flask-JWT-Extended）、bcrypt
- 前端：HTML、CSS、JavaScript、Chart.js
- 部署：Gunicorn、Railway

## 本地运行

```bash
git clone https://github.com/baimocn/heart-mirror.git
cd heart-mirror

python3 -m venv venv
source venv/bin/activate  # Linux/Mac；Windows 用 venv\Scripts\activate

pip install -r requirements.txt
```

配置环境变量（可写入 `heart_mirror/.env` 或直接导出）：

```bash
JWT_SECRET_KEY=<随机字符串>
ADMIN_PASSWORD=<强密码>
```

初始化数据库与超级管理员（账号通过环境变量传入，不写死在代码里）：

```bash
cd heart_mirror
python -c "from models import init_db; init_db()"
ADMIN_ACCOUNT=<管理员账号> python init_admin.py
```

启动开发服务器（应用代码使用裸导入，需在 `heart_mirror/` 目录下运行）：

```bash
python app.py
# 访问 http://localhost:5000
```

## 管理员说明

- 超级管理员：完整管理权限（数据修改、受限管理员管理），登录需密码，密码由环境变量 `ADMIN_PASSWORD` 设置
- 受限管理员：只能查看数据，不能修改
- 管理员账号通过 `init_admin.py` 初始化，账号值由环境变量 `ADMIN_ACCOUNT` 传入；仓库内不保存任何明文账号密码

## 部署

详见 [DEPLOYMENT.md](DEPLOYMENT.md)（Railway 部署完整步骤）。注意：生产环境必须通过环境变量设置 `JWT_SECRET_KEY` 与 `ADMIN_PASSWORD`，不要使用代码内置的兜底默认值（未设置时启动会打印警告）。

## 项目结构

```
heart-mirror/
├── heart_mirror/           # 应用主包（运行目录）
│   ├── app.py              # 主应用
│   ├── models.py           # 数据模型与业务逻辑
│   ├── init_admin.py       # 初始化超级管理员（账号走环境变量）
│   ├── routes/             # API 路由（auth / admin / quiz / donation / community / knowledge）
│   ├── services/           # 服务层
│   ├── utils/              # 工具模块
│   ├── static/             # 静态文件
│   ├── templates/          # HTML 模板
│   ├── scripts/            # 一次性检查/部署脚本（check_*.py、deploy_final.py；部署脚本凭据走环境变量）
│   └── requirements.txt    # 依赖（与根目录保持一致）
├── Procfile                # Railway 启动配置
├── runtime.txt             # Python 版本
├── requirements.txt        # 依赖
├── DEPLOYMENT.md           # 部署指南
└── README.md               # 本文件
```

## License

MIT

© 2026 baimocn
