# 🗣️ Giscus 评论系统设置指南

本项目集成了 **Giscus** - 一个基于 GitHub Discussions 的现代评论系统。

## ⚠️ 前置要求

1. **GitHub 账户** - 并拥有 `xiaozhe-blog` 仓库
2. **启用 Discussions** - 在仓库设置中启用
3. **安装 Giscus App** - 给予必要权限

## 📋 完整设置步骤

### 第 1 步：在仓库启用 Discussions

1. 进入 GitHub 仓库 → **Settings**（设置）
2. 在左侧菜单找到 **Features**（功能）
3. ✅ 勾选 **Discussions** 选项
4. 确认启用

### 第 2 步：安装 Giscus GitHub App

1. 访问 [https://github.com/apps/giscus](https://github.com/apps/giscus)
2. 点击 **Install** 按钮
3. 选择你的账户和仓库 `XiaozheQAQ/xiaozhe-blog`
4. 授予以下权限：
   - ✓ Read/Write access to Discussions
   - ✓ Read access to Metadata
5. 完成安装

### 第 3 步：获取 Giscus 配置

1. 访问 [https://giscus.app](https://giscus.app)
2. 在 **Language** 选择：**中文(简体)**
3. 在 **Repository** 填入：`XiaozheQAQ/xiaozhe-blog`
4. 点击 **Search** 搜索
5. 选择 **Discussion category**：
   - 推荐选择 **Announcements** 或创建 **Comments** 分类
6. 其他设置保持默认即可

### 第 4 步：复制配置值

页面下方会生成一段代码，你需要：

```html
<script
  src="https://giscus.app/client.js"
  data-repo="XiaozheQAQ/xiaozhe-blog"
  data-repo-id="R_kgDO..."
  data-category-id="DIC_kwDO..."
  ...
></script>
```

**复制这三个值：**
- `data-repo-id` → `PUBLIC_GISCUS_REPO_ID`
- `data-category-id` → `PUBLIC_GISCUS_CATEGORY_ID`

### 第 5 步：配置环境变量

在项目根目录创建或编辑 `.env` 文件：

```env
# Giscus 评论系统配置
PUBLIC_GISCUS_REPO=XiaozheQAQ/xiaozhe-blog
PUBLIC_GISCUS_REPO_ID=R_kgDO...
PUBLIC_GISCUS_CATEGORY_ID=DIC_kwDO...
PUBLIC_GISCUS_ENABLED=true
```

### 第 6 步：验证

1. 重新构建项目：`npm run build`
2. 预览：`npm run preview`
3. 打开任何文章页面，应该在页面底部看到评论框

## 🎨 外观定制

评论框会自动适配网站的亮色/深色主题。样式定义在 [`src/components/Comments.astro`](src/components/Comments.astro)。

## 🆘 常见问题

### Q: 显示"评论功能暂未配置"

**A:** 检查：
1. `.env` 文件中的 `PUBLIC_GISCUS_REPO_ID` 和 `PUBLIC_GISCUS_CATEGORY_ID` 是否为空
2. `PUBLIC_GISCUS_ENABLED` 是否设为 `true`
3. 重新运行 `npm run build && npm run preview`

### Q: 评论框无法加载

**A:** 可能原因：
1. Giscus App 未在 GitHub 仓库安装
2. Discussions 功能未启用
3. 配置值不正确

### Q: 如何禁用评论功能

**A:** 在 `.env` 中设置：
```env
PUBLIC_GISCUS_ENABLED=false
```

## 📚 官方资源

- [Giscus 官网](https://giscus.app)
- [GitHub Discussions 文档](https://docs.github.com/en/discussions)
- [Giscus 配置选项](https://github.com/giscus/giscus#configuration)
