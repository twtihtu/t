# 部署指南

## 部署到 GitHub Pages

### 第一步：创建 GitHub 仓库

1. 在 GitHub 上创建一个新的仓库
2. 仓库名称可以设置为 `my-links` 或任何你喜欢的名称

### 第二步：上传文件到 GitHub

将以下文件上传到你的仓库：

- `index.html` - 主页面文件
- `README.md` - 说明文档
- `manifest.json` - PWA清单文件
- `.gitignore` - Git忽略文件
- `.github/workflows/deploy.yml` - 自动部署工作流

### 第三步：启用 GitHub Pages

1. 进入仓库的 **Settings** 选项卡
2. 向下滚动到 **Pages** 部分
3. 在 **Source** 下拉菜单中选择 **GitHub Actions**
4. 保存设置

### 第四步：访问你的网址导航

部署完成后，访问：
```
https://你的用户名.github.io/仓库名
```

例如：
```
https://xiaoming.github.io/my-links
```

## 本地测试

在部署前，你可以在本地测试：

1. 用浏览器打开 `index.html` 文件
2. 测试所有功能是否正常工作
3. 添加一些测试链接并验证保存功能

## 自定义配置

### 修改默认链接

编辑 `index.html` 文件中的 `defaultLinks` 数组：

```javascript
const defaultLinks = [
    { name: "GitHub", url: "https://github.com" },
    { name: "知乎", url: "https://zhihu.com" },
    // 添加你自己的常用网站...
    { name: "你的网站", url: "https://example.com" }
];
```

### 修改主题颜色

在 CSS 的 `:root` 部分修改颜色变量：

```css
:root {
    --bg-primary: #121212;     /* 主背景色 */
    --accent: #bb86fc;          /* 强调色 */
    --text-primary: #e0e0e0;    /* 主文字色 */
    /* 更多颜色变量... */
}
```

## 故障排除

### 部署失败

如果部署失败，检查：
1. 所有必需文件是否已上传
2. GitHub Actions 是否正常工作
3. 仓库设置中的 Pages 配置是否正确

### 功能异常

如果在部署后功能异常：
1. 检查浏览器控制台是否有错误信息
2. 确保所有文件路径正确
3. 清除浏览器缓存后重试

## 自动更新

每次向 `main` 分支推送代码时，GitHub Actions 会自动重新部署网站。

---

**部署成功！现在你可以随时随地访问你的个人网址导航了！** 🎉