# 部署指南

## 项目文件结构
```
product-website/
├── index.html          # 首页
├── about.html          # 关于我们
├── services.html       # 服务详情
├── blog.html           # 博客列表
├── blog-post.html      # 博客详情模板
├── README.md           # 说明文档
└── DEPLOY.md           # 部署指南（本文件）
```

## 推送到 GitHub

### 1. 初始化 Git 仓库
```powershell
# 进入项目目录
cd "C:\Users\YeFei\AppData\Roaming\Tencent\Marvis\User\oAN1i2VdxrZjJarQgnDKGccsBfgM\workspace\conv_19e5eb11b9a_633abda6e879\output\product-website"

# 初始化仓库
git init

# 添加所有文件
git add .

# 提交
git commit -m "Initial commit: Complete business website with 5 pages"

# 重命名分支（如果默认不是 main）
git branch -M main
```

### 2. 连接到 GitHub 仓库
```powershell
# 添加远程仓库（替换 YOUR_USERNAME）
git remote add origin https://github.com/YOUR_USERNAME/product-website.git

# 推送到 GitHub
git push -u origin main
```

### 3. 如果遇到错误（已有远程仓库）
```powershell
# 强制推送（覆盖远程仓库）
git push -f origin main

# 或者先拉取再推送
git pull origin main --allow-unrelated-histories
git push origin main
```

## 部署到 Vercel（推荐）

### 方法一：通过 GitHub 自动部署
1. 将代码推送到 GitHub
2. 访问 [vercel.com](https://vercel.com)
3. 使用 GitHub 账号登录
4. 点击 "New Project" → "Import" → 选择你的仓库
5. 保持默认设置，点击 "Deploy"
6. 获得类似 `https://product-website.vercel.app` 的网址

### 方法二：直接拖拽部署
1. 将整个 `product-website` 文件夹压缩为 ZIP
2. 访问 [vercel.com/new](https://vercel.com/new)
3. 拖拽 ZIP 文件到上传区域
4. 点击 "Deploy"

### 方法三：Vercel CLI
```powershell
# 安装 Vercel CLI
npm i -g vercel

# 登录
vercel login

# 部署
vercel

# 部署到生产环境
vercel --prod
```

## 部署到 Netlify（备选）

### 方法一：拖拽部署
1. 访问 [app.netlify.com](https://app.netlify.com)
2. 将 `product-website` 文件夹拖到上传区域
3. 获得类似 `https://your-site.netlify.app` 的网址

### 方法二：通过 GitHub
1. 连接 GitHub 仓库
2. 自动构建和部署

## 自定义域名

### Vercel
1. 在 Vercel 项目设置 → Domains
2. 添加你的域名（如 `www.yourdomain.com`）
3. 按照提示配置 DNS 记录

### Netlify
1. 在 Netlify 项目设置 → Domain management
2. 添加自定义域名
3. 配置 DNS 指向 Netlify

## 后续维护

### 更新网站
```powershell
# 修改文件后
git add .
git commit -m "Update: description of changes"
git push origin main
# Vercel/Netlify 会自动重新部署
```

### 添加新页面
1. 创建新的 HTML 文件
2. 在导航栏中添加链接
3. 推送到 GitHub

### 修改样式
所有样式都在每个 HTML 文件的 `<style>` 标签中，直接修改即可。

## 常见问题

### 1. GitHub 推送失败
```powershell
# 检查远程仓库
git remote -v

# 如果远程仓库错误
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/product-website.git
```

### 2. 页面 404 错误
- 确保所有链接路径正确
- 检查文件名大小写（GitHub Pages 区分大小写）

### 3. 样式不生效
- 清除浏览器缓存
- 检查 CSS 路径
- 确保所有 CSS 正确内嵌在 `<style>` 标签中

### 4. 移动端显示异常
- 使用浏览器开发者工具模拟移动设备
- 检查响应式断点（480px/768px）

## 性能优化建议

1. **图片优化**：添加真实图片时使用 WebP 格式
2. **代码分割**：将 CSS/JS 拆分为独立文件
3. **CDN 加速**：使用 Vercel/Netlify 的全球 CDN
4. **缓存策略**：配置适当的 HTTP 缓存头

## 技术支持
- 网站基于纯 HTML/CSS/JavaScript
- 无需后端服务器
- 支持所有现代浏览器
- 完全响应式设计