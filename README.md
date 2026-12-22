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

## English

### Overview
A pure static download page for AIDE+. The browser fetches the latest GitHub Release API / jsDelivr data directly. No PHP or database is required.

### Usage
1. Deploy `index.html` to EdgeOne Pages, Nginx, Apache, or GitHub Pages.
2. Open the root URL of the site.
3. The page automatically shows the latest main, beta, and coexist APK builds, proxy speed results, and SHA256 values.
4. The download button opens a domain confirmation page before redirecting to the selected mirror.

## 日本語

### 概要
AIDE+ の純粋な静的ダウンロードページです。ブラウザから GitHub Releases API または jsDelivr を直接取得するため、PHP やデータベースは不要です。

### 使い方
1. `index.html` を EdgeOne Pages、Nginx、Apache、または GitHub Pages に配置します。
2. サイトのルート URL を開きます。
3. 最新の本体・テスト版・共存版 APK、回線速度、SHA256 が自動的に表示されます。
4. ダウンロードボタンは、リダイレクト前に接続先ドメインの確認画面を表示します。

