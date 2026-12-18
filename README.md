# 年度书影报告 · Annual Review

两年记录，各年独立：
**2025（87 部电影）** 与 **2026（138 部电影 + 14 本书）**。
全部是本地静态页面，双击即开，不需要联网、不需要服务器。

---

## 一、文件目录

```
E:\Annual-MovieBook-Report\
├─ index.html                    ← 入口页：选年份（建议从这里进）
├─ README.md                     ← 本文件：两年之间的关系、部署、更新
├─ .nojekyll                     ← GitHub Pages 用，别删
├─ 2025\
│  └─ 2025.MovieReview.html      ← 2025 年度报告（87 部 · 平均 3.91）· 老版式
└─ 2026\
   ├─ 2026.hjq.MovieReview.html  ← 2026 影视报告（138 部 · 平均 3.76）· 含 L 键熄灯与窄屏自适应
   ├─ 2026.hjq.BookReview.html   ← 2026 书籍报告（14 本）· 3D 书架 / 表格 / 图表
   ├─ 2026.hjq.Theme.css         ← 两页共用主题（基础色板与公共规则）
   ├─ README.md                  ← 2026 双页说明：两张页面怎么分工、书架规则、统计口径、改版记录
   └─ 海报\                        ← 可选：离线兜底海报（线上 10 张年度十佳海报放在独立图库仓库 Image-link）
```

> 本文只管**整站**：各年份怎么并存、年份怎么切、怎么部署和更新。
> 2026 的细节（L 键熄灯、封面抽屉、3D 书架、页数表、`CONFIG` 年末项、统计口径、断点、改版记录）
> 全部写在 `2026\README.md`，改报告前先看那份。

---

## 二、2026 是两张页面，不是一张

| 页面 | 内容 | 从哪进 |
|---|---|---|
| `2026.hjq.MovieReview.html` | 影视报告，138 部电影长片 | `index.html` 的 2026 卡片 |
| `2026.hjq.BookReview.html` | 书籍报告，14 本 | 影视页封面第三格「**14 本书**」，点击跳过去 |

两张之间靠**相对路径**互跳（书籍页左上角和页底都回影视页），所以 `2025\`、`2026\` 必须同级，**两张 html 也必须待在同一个目录**。2025 还是单页，没有书籍页。

---

## 三、怎么打开、怎么跳年份

| 入口 | 说明 |
|---|---|
| `index.html` | 两张卡片，点哪张进哪一年 |
| 报告右上角 `2026 ▾` / `2025 ▾` | **点击展开年份列表**，选 2025 / 2026 直接跳转 |
| 2025 页脚 | 底部「查看 2026 年度报告 →」 |
| 2026 页脚 | 只留一行小字「电脑端按 L 键可关灯，再按一次即亮起」。翻回 2025 的入口已经删掉，换年份请走右上角下拉 |

> 注意：`index.html` 用的是**相对路径**（`2025/…`、`2026/…`），整包一起移动没问题，单独拖走一份会断链。
> 2026 报告里也是同一套相对跳转：右上角下拉的 2025 写 `../2025/2025.MovieReview.html`，右侧圆点导航与页底回到顶部写同页锚点 `#s00…#s08`。
> 这套写法本地双击和 GitHub Pages 通用，仓库改名、换自定义域名都不会断——只要 `2025/`、`2026/` 保持同级。
> 2026 右侧圆点导航的每一节都是同页锚点，本地点击与线上点击行为一致。

### 两年 / 两张的差别

| | 2025 | 2026 影视 | 2026 书籍 |
|---|---|---|---|
| 体量 / 均分 | 87 部 · 3.91 | 138 部 · 3.76 | 14 本 |
| 版式 | 老版式，单栏长文 | 新版式：封面统计条 + 分章节数据图 | 3D 书架（默认）/ 表格 + 类型环、三巨头、阅读方式 |
| 海报位 | 没有 | 有，年度十佳 10 张外链自图库仓库 `Image-link/2026.poster/`，缺图自动占位 | 没有 |
| L 键熄灯 | 没有 | 有，仅电脑端 | 没有 |
| 手机端 | 基本跟随 | 三卡 / 三格强制同行、柱图九列等分 | 只留原书单表格，书架与图表隐藏 |
| 页底模型署名 | `胡嘉祺 · DeepSeek-R1`（写作「年度总结撰写」） | `胡嘉祺、DeepSeek-V4.1-Flash-1017` | `胡嘉祺、GLM-5.4` |

> 三个报告页的页底都写了模型署名，**三页各记各的、不要串**：2025 用 DeepSeek-R1，2026 影视用 DeepSeek-V4.1-Flash-1017，2026 书籍用 GLM-5.4。`index.html` 只是入口页，不带署名。

---

## 四、以后加 2027、2028

1. 新建文件夹 `2027\`，把新年度的报告放进去
2. 在 `index.html` 的 `.years` 里照抄一张卡片，改年份、部数、链接
3. 打开新报告，在右上角下拉里加上往年的入口
4. 顺手把 `2026\2026.hjq.MovieReview.html` 里的下拉补一行指向 2027

下拉里对应的代码只有一行，形如：

```html
<a role="menuitem" href="../2027/2027.MovieReview.html">2027</a>
```

---

## 五、部署到 GitHub Pages

整个文件夹就是站点根目录（`index.html` 在根），所有链接都是相对路径，可以直接发布。

**准备：** 仓库必须是 **Public**（免费账号的 Pages 只支持公开仓库）。

### 方式 A · 网页上传（不用命令行）

1. GitHub 右上角 **＋ → New repository**，名字随意，如 `annual-movie-report`，选 **Public**，创建
2. 进入仓库 → **Add file → Upload files**
3. 把 `index.html`、`README.md`、`.nojekyll`、`2025\`、`2026\` **一起拖进去**（拖文件夹会自动保留层级）
   —— `2026\` 里的两个 html、`README.md`、`海报\` 会跟着一起上传
4. **Commit changes**
5. 仓库 **Settings → Pages** → Build and deployment
   - Source 选 **Deploy from a branch**
   - Branch 选 **main**，目录选 **/ (root)** → **Save**
6. 等 1–2 分钟，地址是：

```
https://<你的用户名>.github.io/annual-movie-report/
```

### 方式 B · Git 命令行

```bash
cd "E:\Annual-MovieBook-Report"
git init
git add .
git commit -m "2025-2026 annual review"
git branch -M main
git remote add origin https://github.com/<用户名>/annual-movie-report.git
git push -u origin main
```

推送后在 Settings → Pages 里按上面第 5 步开启即可。以后更新：`git add . && git commit -m "update" && git push`。

### 三个容易踩的坑

| 坑 | 说明 |
|---|---|
| **少了 `.nojekyll`** | GitHub Pages 默认用 Jekyll 构建，可能忽略某些文件。根目录的空文件 `.nojekyll` 已经在，别删。 |
| **中文文件名** | `2026.hjq.MovieReview.html`、`海报/` 这类文件名能正常访问（浏览器会自动转成 `%E8%A7%82...`），但复制链接时建议直接点站内链接，别手打。 |
| **大小写** | 服务器是 Linux，大小写敏感。改文件名时保持和链接里完全一致。 |

> 换成自定义域名：Settings → Pages → Custom domain 填域名，再在 DNS 里加一条 CNAME 指向 `<用户名>.github.io`。

---

## 六、以后更新文件（不用再动任何设置）

**Pages 已经开好了（源 = main 分支 / 根目录），以后只要往 main 分支传文件，30–60 秒后自动重新构建，Settings 一次都不用再点。**

### 三种更新场景

| 场景 | 怎么做 |
|---|---|
| **换 / 加海报** | 一般不用动网页仓库：改 `HJQSculptingInTime/Image-link` 仓库 `2026.poster/` 里的同名文件即可。新增 / 换名时，把文件名写进影视页 `CONFIG.top10` 对应条目的 `poster` 字段；图库仓库名、文件夹名在 `CONFIG.posterRepo` / `CONFIG.posterFolder` |
| **换整份 2026 报告** | 仓库根 → **Add file → Upload files** → 选新的 `2026/2026.hjq.MovieReview.html`、`2026/2026.hjq.BookReview.html` 和 `2026/2026.hjq.Theme.css` → 覆盖同名文件 → Commit（**三个要一起换**） |
| **加 2027** | 新建文件夹 `2027/` 上传报告，再改 `index.html` 的卡片和两份报告的年份下拉（见第四节） |

### 网页上传的固定动作

1. 进仓库 → **Add file → Upload files**
2. 把文件拖进去（**保持层级**：`2026/海报/xxx.jpg` 不要拖成根目录的 `xxx.jpg`）
3. 下面 Commit 框留默认 → **Commit changes**
4. 等 30–60 秒，刷新网站

### 更新后看不到变化？

GitHub Pages 有 CDN 缓存，**普通刷新可能还是旧的**：

- 按 **Ctrl + F5**（Windows）强刷
- 或者加个查询串：`…/2026/2026.hjq.MovieReview.html?v=2`

### 三个不要动

- **不要删** 根目录的 `.nojekyll`
- **不要改** 文件夹层级（`2025/`、`2026/` 必须同级；2026 的两个 html 必须同目录）
- **不要改** 文件名大小写（Linux 服务器区分大小写）

### 想让我代跑

把新的 xlsx 发我，我按表把两张页面里的 `DATA`、书单表格和正文数字一起改好再推送——这只需要一个 **Contents: Read and write** 的临时 token（`Pages` 权限只在首次开通时要，以后不用）。

---

*数据源：豆瓣个人书影记录（ID 286590474）· 所有页面均为单文件、可离线打开*
