# hunsable.com：周煜轩个人作品集

纯静态网站（一个 `index.html` 加 `img/` 文件夹），不需要构建，直接部署到 GitHub Pages。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 整个网站。作品、技能、经历、联系方式都在文件底部 `<script>` 的 `WORKS` / `SKILLS` / `TL` / `CONTACT` 数组里，改内容只改这里 |
| `img/` | 作品图片 |
| `favicon.svg` | 浏览器标签页图标 |
| `CNAME` | 自定义域名 `hunsable.com`，GitHub Pages 会读取它 |
| `.nojekyll` | 让 GitHub Pages 原样发布文件，不经过 Jekyll 处理 |

## 部署步骤

### 1. 买域名
在阿里云、腾讯云、Cloudflare、Namecheap 等平台购买 `hunsable.com`。

### 2. 建仓库并上传
1. 在 GitHub 新建一个**公开**仓库，例如 `hunsable.github.io` 或 `portfolio`。
2. 在本文件夹里运行（把 `<你的用户名>` 和仓库名换成你自己的）：

```powershell
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
```

```powershell
git push -u origin main
```

### 3. 打开 GitHub Pages
仓库页面 → **Settings → Pages**：
- **Source**：Deploy from a branch
- **Branch**：`main`，文件夹 `/ (root)`，点 Save
- **Custom domain**：应该已经自动填好 `hunsable.com`（来自 `CNAME` 文件）

### 4. 配置 DNS（在你买域名的平台操作）

| 类型 | 主机记录 | 记录值 |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `<你的用户名>.github.io` |

如果需要 IPv6，再加四条 AAAA 记录：`2606:50c0:8000::153`、`2606:50c0:8001::153`、`2606:50c0:8002::153`、`2606:50c0:8003::153`。

### 5. 开启 HTTPS
DNS 生效后（几分钟到 24 小时），回到 **Settings → Pages**，勾选 **Enforce HTTPS**。

## 以后怎么更新
改完文件后运行：

```powershell
git add -A
```

```powershell
git commit -m "更新作品集"
```

```powershell
git push
```

一两分钟后网站自动更新。

## 注意
- GitHub Pages 服务器在海外，不需要 ICP 备案，但在国内访问有时偏慢。
- 单个文件不要超过 100MB。游戏 Demo 建议放网盘或 itch.io，网站上只放链接。
- 字体从 Google Fonts 异步加载；如果在国内加载失败，会自动换成系统字体（苹方 / 微软雅黑），不会白屏。
