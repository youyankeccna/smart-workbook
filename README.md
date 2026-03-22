# 智能字帖生成小程序

基于 uni-app + TypeScript + Node.js 的微信小程序项目。

## 项目概述

一款面向家长、老师、幼小衔接及小学低年级学生的字帖练习小程序，核心能力是形成"生成-练习-记录-分享-回炉训练"的学习闭环。

## 技术栈

- **前端**: uni-app 3.0 + Vue 3 + TypeScript + Pinia + SCSS
- **后端**: Node.js + Express + Jimp (图片生成)
- **运行端**: 微信小程序

## 项目结构

```
智能字帖生成/          # 小程序前端
├── src/
│   ├── pages/        # 页面 (12个)
│   │   ├── home/    # 首页
│   │   ├── create/  # 选择类型
│   │   ├── config/ # 配置页
│   │   ├── preview/ # 预览导出
│   │   ├── templates/  # 模板中心
│   │   ├── history/   # 历史记录
│   │   ├── profile/   # 个人中心
│   │   ├── checkin/   # 每日打卡
│   │   ├── retrain/   # 错字回炉
│   │   ├── content/   # 内容包
│   │   ├── practice/  # 拍照评估
│   │   └── assignment/ # 老师作业
│   ├── stores/      # Pinia 状态管理
│   ├── types/       # TypeScript 类型
│   ├── constants/  # 常量配置
│   └── services/   # API 服务

字帖生成服务/         # 后端服务
├── src/
│   ├── modules/
│   │   ├── export/    # 字帖导出
│   │   ├── template/  # 模板管理
│   │   ├── history/   # 历史记录
│   │   ├── checkin/   # 打卡服务
│   │   ├── retrain/   # 错字回炉
│   │   ├── content/   # 内容包
│   │   ├── user/      # 用户/班级
│   │   └── ai/        # AI 评估
│   └── common/       # 类型定义
```

## 功能清单

### 第一阶段 (MVP)
- [x] 字帖类型选择 (汉字/词组/段落/拼音/数字/英文/控笔)
- [x] 参数配置 (方格/字体/描红/辅助选项)
- [x] 实时预览
- [x] 图片导出 (后端生成)
- [x] 模板保存/加载
- [x] 历史记录
- [x] 分享传播

### 第二阶段
- [x] 每日练习计划
- [x] 打卡体系
- [x] 错字回炉
- [x] 教材/内容包
- [x] 家长端练习记录

### 第三阶段
- [x] 拍照识别 (简化版)
- [x] AI 批改建议 (模拟)
- [x] 老师布置作业
- [x] 班级功能基础
- [ ] 会员权益 (需支付系统)

## 运行指南

### 前端

```bash
cd 智能字帖生成
npm install
npm run dev:mp-weixin
# 微信开发者工具打开 dist/dev/mp-weixin
```

### 后端

```bash
cd 字帖生成服务
npm install
npm run dev
# 服务运行在 http://localhost:8080
```

## API 文档

### 字帖导出
- `POST /api/workbook/export` - 创建导出任务
- `GET /api/workbook/export/:taskId` - 查询任务状态
- `POST /api/workbook/preview` - 预览数据

### 模板
- `GET /api/template/list` - 模板列表
- `POST /api/template/save` - 保存模板
- `POST /api/template/favorite/:id` - 收藏

### 历史
- `GET /api/history/list` - 历史记录
- `DELETE /api/history/:id` - 删除记录

### 打卡
- `POST /api/checkin` - 打卡
- `GET /api/checkin/streak` - 连续天数
- `POST /api/plan` - 创建每日计划

### 错字回炉
- `POST /api/wrongchar` - 记录错字
- `POST /api/retrain/create` - 创建回炉任务

### 内容包
- `GET /api/content/packages` - 内容包列表

### AI 评估
- `POST /api/practice/upload` - 上传练习
- `POST /api/ai/evaluate` - AI 评估

### 用户/班级
- `POST /api/user/login` - 用户登录
- `POST /api/class` - 创建班级
- `POST /api/assignment` - 布置作业

## 版本

- v1.0.0 - MVP 完成
