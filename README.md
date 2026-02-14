# 📚 读书进度追踪器

一个简单美观的读书进度追踪网页应用，帮助你记录和管理阅读进度。

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

## ✨ 功能特性

### 核心功能
- ✅ **书籍管理** - 添加、编辑、删除书籍
- ✅ **阅读进度** - 记录当前页数和总页数
- ✅ **状态追踪** - 未开始、正在阅读、已读完
- ✅ **数据统计** - 实时显示阅读统计
- ✅ **进度可视化** - 美观的进度条展示
- ✅ **数据持久化** - 使用 localStorage 本地存储

### 界面特点
- 🎨 **精美 UI** - 渐变背景、卡片设计
- 📱 **响应式设计** - 支持桌面和移动设备
- ⚡ **流畅动画** - 平滑的过渡效果
- 🎯 **直观展示** - 统计卡片和进度条

## 🚀 快速开始

### 方法一：直接打开
1. 下载 `index.html` 文件
2. 双击打开或拖入浏览器
3. 开始使用！

### 方法二：本地服务器
```bash
# 使用 Python 3
python -m http.server 8000

# 使用 Node.js
npx serve

# 使用 PHP
php -S localhost:8000
```
然后访问 `http://localhost:8000`

### 方法三：部署到 Vercel
```bash
cd reading-tracker
vercel --prod
```

## 📖 使用说明

### 添加书籍
1. 点击 "添加书籍" 按钮
2. 填写书籍信息：
   - 书名（必填）
   - 作者（必填）
   - 总页数（必填）
   - 当前页数（必填）
   - 阅读状态（可选）
   - 备注（可选）
3. 点击 "添加" 按钮

### 更新进度
1. 在书籍卡片上点击进度条
2. 输入新的页数
3. 系统自动更新进度和状态

### 删除书籍
1. 点击卡片右上角的 "×" 按钮
2. 确认删除

### 数据管理
- 所有数据存储在浏览器的 localStorage 中
- 清除浏览器数据会丢失所有记录
- 建议定期备份重要数据

## 🎨 功能演示

### 统计卡片
- 📚 总书籍数 - 显示你添加的所有书籍数量
- 📖 已读完 - 显示已完成的书籍数量
- ⏳ 正在阅读 - 显示当前正在阅读的书籍
- 🚧 未开始 - 显示尚未开始的书籍

### 书籍卡片
- 📊 进度条 - 直观显示阅读进度
- 🎯 状态标识 - 不同颜色标识阅读状态
- 📅 日期记录 - 记录开始日期和完成日期

## 🛠️ 技术栈

- **HTML5** - 语义化标签和结构
- **CSS3** - 渐变、动画、Grid 布局
- **JavaScript (ES6+)** - 原生 JS，无依赖

## 📂 项目结构

```
reading-tracker/
├── index.html      # 主应用文件
├── README.md       # 项目说明
└── .git/           # Git 仓库
```

## 🔄 更新日志

### v1.0.0 (2026-02-14)
- ✨ 初始版本发布
- ✅ 实现书籍管理功能
- ✅ 添加阅读进度记录
- ✅ 数据统计和可视化
- ✅ 美观的 UI 设计
- ✅ 响应式布局

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📧 联系方式

- 项目链接：https://github.com/Joshualover/reading-tracker
- 作者：Joshualover

---

⭐ 如果你觉得这个项目有用，请给它一个 Star！
