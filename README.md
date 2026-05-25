<!-- ========================================
个人网站框架 - Personal Website Framework
======================================== -->

# ✨ 个人网站框架

一个现代化、响应式的个人网站框架，采用蓝粉渐变配色，具有动态交互、触屏反馈和平滑滚动效果。完美适合设计师、开发者、内容创作者等展示个人作品和联系方式。

## 🎨 核心特性

### 视觉设计
- **蓝粉渐变配色** - 清新但富有科技感，兼具女性审美偏好
- **渐变背景** - 柔和的背景层次，视觉层次感强
- **现代化设计** - 圆角、阴影、空白间距的合理运用
- **动画效果** - 淡入淡出、浮动、弹跳等自然动画

### 交互功能
- **动态按键** - 按钮具有悬停、点击、触屏反馈
- **水波纹效果** - 点击按钮时的涟漪动画
- **触屏反馈** - 针对移动设备优化的触碰反馈
- **平滑滚动** - 页面滚动时带有阻滞感的自然感受
- **导航栏** - 固定导航栏，响应式汉堡菜单

### 页面结构
1. **Hero 区域** - 展示个人头像、名字、简短自我介绍和行动按钮
2. **关于我** - 个人背景、技能展示（带进度条动画）
3. **作品集** - 网格布局展示项目，支持悬停效果
4. **联系我** - 联系表单和社交媒体链接导航
5. **页脚** - 版权信息和品牌宣言

### 响应式设计
- 🖥️ 桌面端 (1200px+)
- 📱 平板端 (768px - 1199px)
- 📲 手机端 (480px - 767px)
- ⌚ 超小屏 (< 480px)

## 📁 文件结构

```
personal-website/
├── index.html          # 主 HTML 文件（页面结构）
├── styles.css          # 样式表（所有 CSS 样式）
├── script.js           # JavaScript（交互逻辑）
├── README.md           # 项目说明文档
├── placeholder-avatar.jpg       # 个人头像占位符
├── placeholder-about.jpg        # 关于我部分图片占位符
├── placeholder-project-1.jpg    # 作品 1 占位符
├── placeholder-project-2.jpg    # 作品 2 占位符
├── placeholder-project-3.jpg    # 作品 3 占位符
└── placeholder-project-4.jpg    # 作品 4 占位符
```

## 🚀 快速开始

### 1. 克隆或下载项目
```bash
git clone https://github.com/lulling644/personal-website.git
cd personal-website
```

### 2. 在本地运行
直接在浏览器中打开 `index.html` 文件，或使用 Live Server：

```bash
# 使用 Python
python -m http.server 8000

# 或使用 Node.js http-server
npx http-server
```

然后在浏览器中打开 `http://localhost:8000`

### 3. 自定义你的内容

#### 修改基本信息（index.html）
```html
<div class="logo">✨ Your Name</div>  <!-- 改为你的名字 -->

<h2 class="hero-name">Your Name</h2>  <!-- 改为你的名字 -->
<p class="hero-subtitle">创意设计师 / 前端开发者 / 内容创作者</p>  <!-- 改为你的职位 -->
```

#### 添加图片
1. 将你的图片文件放入项目文件夹
2. 更新 HTML 中的图片路径：
```html
<img src="your-avatar.jpg" alt="个人头像">
```

#### 添加社交媒体链接
更新联系方式部分的链接：
```html
<a href="mailto:your.email@example.com" class="social-btn" title="Email">
    <span class="icon">📧</span>
    <span class="label">邮箱</span>
</a>

<a href="https://linkedin.com/in/yourprofile" class="social-btn" title="LinkedIn">
    <span class="icon">💼</span>
    <span class="label">LinkedIn</span>
</a>
```

#### 修改配色（可选）
在 `styles.css` 中修改 CSS 变量：
```css
:root {
    --primary-blue: #667eea;      /* 主蓝色 */
    --primary-pink: #ff6b9d;      /* 主粉色 */
    --light-blue: #a8d8f0;        /* 浅蓝色 */
    --light-pink: #ffc9e3;        /* 浅粉色 */
    /* ...其他变量 */
}
```

## 🎯 内容编辑指南

### Hero 区域
- 更新头像图片
- 修改名字和职位描述
- 调整按钮文案和链接

### 关于我部分
- 编写个人介绍段落
- 添加个人照片
- 修改技能列表和进度值

### 作品集
- 添加 4 个或更多项目
- 修改项目标题和描述
- 上传项目图片
- 更新项目标签

### 联系我
- 更新社交媒体链接
- 修改表单处理（如需后端支持）
- 添加邮箱地址

## 💫 核心技术

### HTML5
- 语义化标签
- 表单元素
- 响应式元素

### CSS3
- CSS 渐变
- Flexbox & Grid 布局
- 媒体查询响应式设计
- 过渡动画和关键帧动画
- CSS 变量

### JavaScript (Vanilla)
- DOM 操作
- 事件监听
- Intersection Observer API（元素进入视口检测）
- 触屏事件处理
- 平滑滚动

## 🎨 色彩方案

| 用途 | 颜色 | 十六进制 |
|------|------|---------|
| 主蓝色 | 🔵 | #667eea |
| 主粉色 | 🌸 | #ff6b9d |
| 浅蓝色 | 💙 | #a8d8f0 |
| 浅粉色 | 💕 | #ffc9e3 |
| 背景 | ⚪ | #f8f9ff |
| 深灰 | ⬛ | #2d3748 |

## 📱 响应式断点

- **Desktop**: 1200px 及以上
- **Tablet**: 768px - 1199px
- **Mobile**: 480px - 767px
- **Small Mobile**: 480px 以下

## 🔧 常见自定义

### 改变主题色
编辑 `styles.css` 中的 CSS 变量：
```css
--primary-blue: #5b7dea;
--primary-pink: #ff5fa5;
```

### 调整动画速度
修改 CSS 中的过渡时间：
```css
--transition-smooth: all 0.5s cubic-bezier(...);  /* 改为 0.5s */
```

### 添加新的社交链接
在 `index.html` 的社交链接部分添加：
```html
<a href="your-link" class="social-btn" title="Platform Name">
    <span class="icon">📱</span>
    <span class="label">平台</span>
</a>
```

### 禁用某些动画（性能优化）
在 `script.js` 中注释掉相关初始化函数：
```javascript
// animateSkillBars();  // 注释掉不需要的动画
```

## 📸 图片建议

### 个人头像
- 尺寸: 400x400px 及以上
- 格式: JPG 或 PNG
- 背景: 简洁、突出人物

### 项目展示图
- 尺寸: 600x600px 或以上
- 格式: JPG 或 PNG
- 宽高比: 1:1 或 16:9

### 背景图片
- 尺寸: 1920x1080px
- 格式: JPG（压缩优化）
- 色调: 与蓝粉渐变互补

## 🌐 部署

### GitHub Pages
1. 将项目推送到 GitHub
2. 在仓库设置中启用 GitHub Pages
3. 选择 main 分支作为源

### Netlify
1. 连接 GitHub 仓库
2. 构建设置留空（无需构建）
3. 发布目录: `/`
4. 自动部署

### Vercel
1. 导入 GitHub 仓库
2. 选择框架: 其他 (Static)
3. 一键部署

## 📝 浏览器兼容性

- ✅ Chrome (最新版)
- ✅ Firefox (最新版)
- ✅ Safari (最新版)
- ✅ Edge (最新版)
- ✅ 移动浏览器 (iOS Safari, Chrome Mobile)

## 🎓 学习资源

如需学习相关技术，推荐资源：
- [MDN Web Docs](https://developer.mozilla.org/)
- [CSS-Tricks](https://css-tricks.com/)
- [JavaScript.info](https://javascript.info/)

## 📄 许可证

本项目采用 MIT 许可证。你可以自由使用、修改和分发。

## 💬 反馈和改进

如有建议或问题，欢迎提出 Issue 或 Pull Request！

---

**祝你的个人网站闪闪发光！✨**

> 💡 提示：定期更新你的作品、技能和联系方式，让你的网站始终保持新鲜活力！
