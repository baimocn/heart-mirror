# 心镜 · 应用包目录

本目录是 Heart-Mirror（心镜）的 Flask 应用主包。项目介绍、本地运行、环境变量与部署说明统一维护在仓库根目录的 [README.md](../README.md) 与 [DEPLOYMENT.md](../DEPLOYMENT.md)，本文件不再重复维护。

快速提示：

- 应用代码使用裸导入，本地运行请在本目录下执行 `python app.py`
- 初始化超级管理员：`ADMIN_ACCOUNT=<管理员账号> python init_admin.py`（账号与密码均通过环境变量设置，仓库内不保存明文凭据）
- 一次性检查/部署脚本在 `scripts/` 目录下
