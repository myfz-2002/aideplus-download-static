# AIDE+ 下载站（静态版）

纯静态的 AIDE+ 下载页面，浏览器直接访问 GitHub Releases API / jsDelivr，不依赖 PHP 或数据库。

## 文件

```text
index.html    完整静态页面
```

## 部署

把 `index.html` 放到任意静态托管：

- EdgeOne Pages
- Nginx
- Apache
- GitHub Pages

访问根路径即可作为下载站首页。

## 功能

- 自动读取 AIDE+ 最新 GitHub Release
- 展示主应用 / 测试版 / 共存版
- 公益代理线路测速
- SHA256 校验值展示
- 下载跳转前确认目标域名

## 说明

原项目中的 PHP 版下载站、PHP 统计后端、EdgeOne 统计后端是独立仓库，不在本项目内。
