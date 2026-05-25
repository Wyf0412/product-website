# 产品展示网站

这是一个响应式的产品展示网站，适用于企业产品推广、服务介绍和在线咨询。

## 功能特点

- **响应式设计**: 完美适配手机、平板和电脑设备
- **产品展示**: 清晰展示产品特点、优势和核心价值
- **价格方案**: 三种套餐对比，支持在线咨询
- **联系表单**: 收集潜在客户信息，支持表单提交
- **社交媒体**: 集成微信、微博等社交平台链接
- **现代化设计**: 采用现代UI设计，视觉体验优秀

## 文件结构

```
product-website/
├── index.html          # 主页面文件
├── README.md           # 说明文档
└── (可添加更多资源文件)
```

## 如何部署到 Vercel

### 方法一：通过 GitHub 部署（推荐）

1. **创建 GitHub 仓库**
   - 访问 https://github.com/new
   - 创建新仓库，名称如 `product-website`
   - 选择"Public"（公开）

2. **上传文件到 GitHub**
   ```bash
   # 克隆仓库到本地
   git clone https://github.com/你的用户名/product-website.git
   
   # 复制所有文件到仓库目录
   cp -r product-website/* product-website/
   
   # 提交并推送
   cd product-website
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

3. **部署到 Vercel**
   - 访问 https://vercel.com
   - 使用 GitHub 账号登录
   - 点击"New Project"（新建项目）
   - 导入你的 `product-website` 仓库
   - 保持默认设置，点击"Deploy"（部署）
   - 等待部署完成，获得类似 `https://product-website.vercel.app` 的网址

### 方法二：直接拖拽部署（最简单）

1. **压缩网站文件夹**
   - 将 `product-website` 文件夹压缩为 ZIP 文件

2. **上传到 Vercel**
   - 访问 https://vercel.com/new
   - 选择"Drag & Drop"（拖放）
   - 将 ZIP 文件拖到上传区域
   - 点击"Deploy"（部署）

### 方法三：通过 Vercel CLI（开发者）

1. **安装 Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **部署**
   ```bash
   cd product-website
   vercel
   # 按照提示操作
   vercel --prod  # 部署到生产环境
   ```

## 自定义修改

### 修改网站内容
直接编辑 `index.html` 文件中的：
- 公司名称和Logo
- 产品描述和特点
- 价格方案和套餐内容
- 联系信息和社交媒体链接

### 修改样式
CSS样式内嵌在 `index.html` 的 `<style>` 标签中，可以修改：
- 颜色变量（`:root` 部分）
- 字体大小和间距
- 布局和响应式断点

### 添加图片
如需添加产品图片：
```html
<img src="images/product1.jpg" alt="产品图片" style="width:100%; border-radius:8px;">
```
将图片放在 `images/` 文件夹中，并更新图片路径。

## 后续步骤

1. **绑定自定义域名**（可选）
   - 在 Vercel 项目设置中添加域名
   - 在域名注册商处配置 DNS 记录

2. **添加分析工具**
   - 添加 Google Analytics 或百度统计
   - 在 `<head>` 部分插入跟踪代码

3. **SEO 优化**
   - 修改 `<title>` 和 `<meta>` 标签
   - 添加结构化数据（Schema.org）

4. **表单后端处理**
   - 当前表单仅前端演示
   - 实际使用时需连接后端API（如 Formspree、Netlify Forms 等）

## 技术支持

- 网站基于纯 HTML/CSS/JavaScript，无需服务器端语言
- 兼容所有现代浏览器
- 支持 HTTPS 安全连接
- 自动 CDN 加速

## 许可证

MIT License - 可自由修改和使用