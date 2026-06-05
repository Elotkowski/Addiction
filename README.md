# 网络沉迷分级预警系统

面向未成年人的网络沉迷分级预警系统。包含沉迷风险评估、游戏行为监控、社交互动分析、浏览内容监测、家长监护中心、预警干预方案、数据统计分析 7 大模块。

## 技术栈

| 层 | 技术 |
|---|------|
| 前端 | Vue 3 + Element Plus + ECharts + Pinia + Axios |
| 后端 | Django 4.2 + MySQL + PyJWT |
| 构建 | Vite 5 |

## 项目结构

```
├── frontend/              # 前端项目（Vue 3）
│   ├── src/
│   │   ├── api/modules/   # API 接口模块（8 个）
│   │   ├── components/    # 公共组件
│   │   ├── views/auth/    # 登录/注册/忘记密码
│   │   ├── views/main/    # 7 个业务页面
│   │   ├── router/        # 路由配置
│   │   └── stores/        # Pinia 状态管理
│   ├── package.json
│   └── vite.config.js
│
├── backend/               # 后端项目（Django 4.2）
│   ├── api/
│   │   ├── auth/          # 登录/注册/忘记密码
│   │   ├── assessment/    # 沉迷风险评估
│   │   ├── game/          # 游戏行为监控
│   │   ├── social/        # 社交互动分析
│   │   ├── browse/        # 浏览内容监测
│   │   ├── parent/        # 家长监护中心
│   │   ├── intervention/  # 预警干预方案
│   │   ├── stats/         # 数据统计分析
│   │   ├── models/        # 数据库模型（6 个子模块）
│   │   └── management/commands/seed_data.py  # 种子数据
│   ├── config/            # Django 配置
│   ├── utils/             # JWT 鉴权 + 响应封装
│   ├── dist/              # 前端构建产物（自动生成）
│   ├── manage.py
│   └── requirements.txt
```

## 新电脑启动步骤

### 1. 环境准备

**必需软件：**
- Python 3.10+ (推荐 Anaconda/Miniconda)
- Node.js 18+
- MySQL 5.7+（已安装并启动服务）

### 2. 创建 Python 虚拟环境

```bash
conda create -n internet_addiction python=3.10
conda activate internet_addiction
```

### 3. 安装 Python 依赖

```bash
cd backend
pip install -r requirements.txt
```

如果 `requirements.txt` 不存在，手动安装：

```bash
pip install django==4.2 pymysql==1.2.0 pyjwt==2.12.1 django-cors-headers==4.0.0 reportlab==4.5.1
```

### 4. 创建 MySQL 数据库

登录 MySQL 执行：

```sql
CREATE DATABASE IF NOT EXISTS internet_addiction DEFAULT CHARACTER SET utf8mb4;
```

MySQL 8+ 用户可跳过。MySQL 5.7 用户需要额外执行（已在 settings.py 中处理）：

```sql
SET GLOBAL sql_mode = 'STRICT_TRANS_TABLES';
```

### 5. 配置数据库连接

编辑 `backend/config/settings.py`，修改 `DATABASES` 配置：

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'internet_addiction',   # 数据库名
        'USER': 'root',                  # 你的 MySQL 用户名
        'PASSWORD': '',                  # 你的 MySQL 密码
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

### 6. 配置邮箱（用于验证码发送）

编辑 `backend/config/settings.py` 末尾：

```python
EMAIL_HOST = 'smtp.qq.com'           # QQ邮箱；163 改为 smtp.163.com
EMAIL_HOST_USER = '你的邮箱@qq.com'
EMAIL_HOST_PASSWORD = '你的邮箱授权码'  # 不是登录密码！
```

> QQ邮箱授权码获取：QQ邮箱 → 设置 → 账户 → POP3/SMTP服务 → 开启 → 生成授权码
> 163邮箱：设置 → POP3/SMTP/IMAP → 新增授权码

### 7. 初始化数据库表

```bash
cd backend
python manage.py migrate
```

### 8. 导入种子数据

```bash
python manage.py seed_data
```

此命令会创建：
- 管理员账号（admin / 123）
- 10 个测试用户（user_a ~ user_j，密码均为 123）
- 全部模块的示例数据（评估记录、游戏记录、社交记录、浏览记录、家长设置等）

### 9. 构建前端

```bash
cd frontend
npm install
npm run build
```

构建产物输出到 `backend/dist/`，由 Django 直接提供静态文件服务。

### 10. 启动后端服务

```bash
cd backend
python manage.py runserver 0.0.0.0:8080
```

打开浏览器访问 **http://localhost:8080**，用 `admin / 123` 登录。

---

## 一键启动（Windows）

项目根目录提供了 `startup.bat`，首次在新电脑上运行即可自动完成 **建表 → 导入数据 → 启动服务**：

1. 确保已完成环境准备（conda 环境、MySQL 已启动、`frontend/` 已 `npm install && npm run build`）
2. 双击 `startup.bat`

脚本会自动执行：
```
conda activate internet_addiction
python manage.py migrate --run-syncdb
python manage.py seed_data
python manage.py runserver 0.0.0.0:8080
```

> `migrate` 只在首次运行时创建表，后续启动不会重复创建，直接按 Ctrl+C 退出后重新运行即可。

---

## 开发模式（前后端分离调试）

```bash
# 终端 1：启动后端
cd backend
python manage.py runserver 0.0.0.0:8080

# 终端 2：启动前端开发服务器
cd frontend
npm run dev
```

前端开发服务器运行在 **http://localhost:1234**，API 请求自动代理到后端 8080 端口。

## 默认账号

| 账号 | 密码 | 说明 |
|------|------|------|
| admin | 123 | 管理员 |
| user_a ~ user_j | 123 | 10 个测试用户，各不同风险等级/年龄/地区 |

## API 端点总览

| 模块 | 端点 | 说明 |
|------|------|------|
| 认证 | POST `/api/auth/login` | 登录 |
| 认证 | POST `/api/auth/register` | 注册（需邮箱验证码） |
| 认证 | POST `/api/auth/forgot-password` | 发送重置验证码 |
| 认证 | POST `/api/auth/reset-password` | 重置密码 |
| 评估 | GET `/api/assessment/data` | 评估数据 |
| 评估 | GET `/api/assessment/behavior-records` | 行为记录 |
| 游戏 | GET `/api/game/duration` | 游戏时长 |
| 游戏 | GET `/api/game/consumption` | 游戏消费 |
| 游戏 | GET `/api/game/risk` | 游戏风险 |
| 游戏 | GET `/api/game/types` | 游戏类型分布 |
| 游戏 | GET `/api/game/records` | 游戏记录 |
| 社交 | GET `/api/social/stats` | 社交统计 |
| 社交 | GET `/api/social/duration-trend` | 社交时长趋势 |
| 社交 | GET `/api/social/platform-friends` | 平台好友 |
| 社交 | GET `/api/social/records` | 社交记录 |
| 浏览 | GET `/api/browse/stats` | 浏览统计 |
| 浏览 | GET `/api/browse/categories` | 浏览分类 |
| 浏览 | GET `/api/browse/keywords` | 关键词 |
| 浏览 | GET `/api/browse/records` | 浏览记录 |
| 家长 | GET `/api/parent/settings` | 监护设置 |
| 家长 | POST `/api/parent/update-settings` | 更新设置 |
| 家长 | GET `/api/parent/realtime` | 实时监控 |
| 家长 | GET `/api/parent/content-filter` | 内容过滤 |
| 家长 | POST `/api/parent/device-lock` | 远程锁定 |
| 家长 | GET `/api/parent/usage-stats` | 使用统计 |
| 家长 | GET `/api/parent/generate-report` | 生成 PDF 报告 |
| 干预 | GET `/api/intervention/plans` | 干预方案 |
| 干预 | GET `/api/intervention/progress` | 干预进度 |
| 干预 | GET `/api/intervention/evaluation` | 效果评估 |
| 统计 | GET `/api/stats/user-composition` | 年龄分布 |
| 统计 | GET `/api/stats/report` | 报告数据 |
| 统计 | GET `/api/stats/intervention-effect` | 干预效果 |
| 统计 | GET `/api/stats/risk-factors` | 风险因素聚合 |

所有除认证外的接口需带 `Authorization: Bearer <token>` 请求头。

## 数据库表（24 张）

| 模块 | 表 |
|------|-----|
| 评估 | assessment_record, risk_factor_item, intervention_item, risk_detail_item, behavior_record |
| 游戏 | game_record, game_duration, game_consumption, game_risk, game_type_stat |
| 社交 | social_record, social_duration, social_platform_friend |
| 浏览 | browse_record, browse_category, browse_keyword |
| 家长 | guardian_settings, filter_site, device_status, parent_usage_stat, realtime_status, user_feedback |
| 统计 | user_profile, intervention_effect_stats |

所有表通过 `user_id` 外键关联 auth_user，JWT 鉴权后按 `request.current_user` 隔离数据。
