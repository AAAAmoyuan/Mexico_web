# Robin 网站 · 使用与维护说明

一页三屏的落地页：**第 1 屏手机壳 → 第 2 屏手机膜 → 第 3 屏联系方式**（二维码 + 大号电话 + 营业时间 + 一键拨号）。

| | 地址 |
|---|---|
| 官网 | https://mexico-web.luyonghuang.workers.dev |
| 后台 | https://mexico-web.luyonghuang.workers.dev/admin/ |

改文字、换图片都在后台网页里点，**不用装软件、不用碰代码**。

---

## 一、进后台（给同事用，不用你的电脑）

后台是云端网页，谁在自己电脑或手机上登录都一样 —— 你电脑关掉也不影响他们改。

**第一次给某个同事开权限，做两件事：**

1. 让对方注册一个 GitHub 账号（免费，2 分钟）：https://github.com/signup
2. 你把对方加成仓库协作者：GitHub 仓库 → **Settings → Collaborators → Add people**，输入他的 GitHub 用户名
   对方会收到邮件邀请，点同意即可

**之后他自己操作：**

1. 浏览器打开 https://mexico-web.luyonghuang.workers.dev/admin/
2. 点「使用 GitHub 登录」→ 授权
3. 左侧「网站内容 → 首页」，右边就是表单
4. 改完点右上角 **Publish**，等 1～2 分钟刷新官网就能看到

![后台编辑界面](_preview/cms-admin.png)

> 每次保存都以**他自己的 GitHub 身份**提交，谁改了什么在仓库的 commit 记录里一清二楚。
> 两个人同时改不冲突：后保存的会覆盖前面的同一条内容。

---

## 二、换图片

> **上传前先把文件名改成英文**（如 `qr-contacto.jpg`、`funda-1.webp`）。
> 中文文件名在网页地址里会变成 `%E4%BA%8C%E7%BB%B4` 这种乱码，复制链接、分享都容易出问题。
> 后台已经加了自动转英文的规则，但自己命名规范一点最省事。

| 页面位置 | 后台字段 | 规格 |
|---|---|---|
| 第 1 屏 产品图 | 第 1 屏 · 手机壳 → 产品图 | 1200×1600 PNG，透明底或白底，1 MB 以内 |
| 第 2 屏 产品图 | 第 2 屏 · 手机膜 → 产品图 | 同上 |
| 第 3 屏 二维码 | 第 3 屏 · 联系方式 → 二维码图片 | 600×600 PNG，黑白、四周留白 |

上传的新图会存进 `assets/img/uploads/`，**不会覆盖原来的图**；想换回去，把字段里的路径改回
`/assets/img/case-product.png` 就行。

图片内容要求：产品**完整、居中**，四周留 5~10% 空白，不要带文字、水印、边框、多余道具。
尺寸比例差一点页面也不会坏，只是会多一点留白。

### AI 生图提示词（把手机拍的图变成 1200×1600 透明底）

```
把这张产品图做成电商主图：去掉背景，改成完全透明底；只保留产品本身，产品完整、居中，四周留出约 8% 的透明空白；输出竖版 3:4、1200×1600 像素；保持产品的颜色、材质、光影和细节不变；不要添加任何文字、水印、阴影、边框或装饰。
```

英文版（国外工具用这段）：

```
Turn this product photo into a transparent-background product image: remove the background completely, keep only the product, fully visible and centered with about 8% empty transparent margin, portrait 3:4 at 1200×1600 px, preserve the exact colors, materials, lighting and details. Do not add text, watermark, shadow, border or decorations.
```

做不出透明底也没关系：**白底 1200×1600 的 PNG 一样能用**（版块本来就是白底）。

---

## 三、改文字

后台里从上到下就是页面从上到下的顺序：

| 后台分区 | 改的是 |
|---|---|
| 品牌 → 品牌名 | 左上角品牌名 |
| 顶栏按钮 | 右上角的「直达尾页」按钮文字（留空则不显示） |
| 搜索引擎信息 | 浏览器标签页标题、搜索结果简介、分享到 WhatsApp/Facebook 的图 |
| **商品展示屏** | ★ 一屏商品。点「新增一屏」加，按住左侧手柄拖动排序，右侧 ✕ 删除 |
| 联系方式（最后一屏） | 小标题、电话号码、营业时间、打电话按钮、二维码、页脚版权 |

**填写小贴士**

- **大标题**里想换行就**按回车**，页面会自动换行显示
- **三条卖点**是「一行一条」，编辑框里敲几行就显示几条
- **营业时间**想分两行就按回车
- **二维码下方文字**留空就不显示
- **电话号码**只填一次（例如 `+52 55 1234 5678`），「Call Now」按钮的拨号链接会自动跟着变
- **图文左右**：每屏可以单独选「文左图右 / 图左文右 / 自动交替」
- 页脚年份在构建时自动生成，不用管

---

## 四、联系方式（第 3 屏）

- 电话：后台「第 3 屏 · 联系方式 → 电话号码」，按钮点了直接拨号
- 二维码：`600×600 PNG`，扫码打开 `www.f-lexin.com`（网址文字也在后台里改）
- 服务时间、网址文字都在同一个分区

---

## 五、常见问题

1. **改完刷新没变化？** 后台保存后要等 Cloudflare 重新部署，通常 1～2 分钟。按 `Ctrl + F5` 强制刷新再看。
2. **点「使用 GitHub 登录」报错、或提示没权限？** 说明这个 GitHub 账号还没被加成仓库协作者，找管理员加。
3. **图片上传后没显示 / 后台预览是破图？**
   先看是不是刚上传：**上传的图要等 1～2 分钟构建完成才会出现在线上**，这期间后台预览请求不到文件，
   显示破图是正常的，不是故障。等 1～2 分钟，回后台按 `Ctrl + Shift + R` 刷新即可。
   如果几分钟后还是破图，再检查格式和大小。
4. **两个人一起改会打架吗？** 不会报错，但同一条内容以最后保存的为准；建议不同时改同一屏。
5. **加了/删了一屏，线上没变化？** 先看 Cloudflare 的构建有没有成功（失败时线上保持旧版）。
8. **改坏了想退回？** 让我帮你看仓库的提交记录，可以回滚到任意一次保存之前。

---

## 六、给技术同学

> 需要改代码的协作成员，先看 [PUSH-GUIDE.md](PUSH-GUIDE.md)（推送规范、冲突处理、禁止事项）。

### 结构

```
src/pages/index.astro      ★ 首页：screens.map() 决定渲染几屏
src/components/            ProductScreen（一屏商品）/ ContactScreen（固定最后一屏）/ Topbar / Figure
src/layouts/Base.astro     构建时写入 title / description / og / canonical
src/content/home.json      ★ 后台编辑的唯一数据源
src/styles/global.css      样式（一屏 100svh + scroll-snap）
src/scripts/main.js        顶栏状态、平滑滚动（直达尾页）、入场动画
src/worker.js              Worker：OAuth 代理 + config.yml 域名替换
public/admin/              Decap CMS 后台（/admin/）
public/uploads/            图片（后台新上传的也在这里）
public/_headers            缓存与安全头
public/robots.txt
astro.config.mjs           Astro 配置（site 里是正式域名）
wrangler.jsonc             Worker 部署配置（main + assets=dist）
_preview/                  设计稿截图，不对外
versions/                  每一版设计包的存档（0.2 / 0.2.1），不对外
dist/                      构建产物，已 gitignore
```

### 本地开发

```bash
npm install          # 第一次
npm run dev          # http://localhost:4321
npm run build        # 生成 dist/
npm run preview      # 预览构建产物
```

想在本地用后台改内容：另开一个终端跑 `npx decap-server`，再访问 `/admin/` 即可免登录编辑本地文件。

### 部署

线上是 **Worker + 静态资源**，不是 Pages（Pages Functions 在 Workers 上不执行，所以登录代理写在
`src/worker.js` 里）。

后台保存 → 提交到 GitHub → Workers 自动重新部署，所以 **Worker 必须连上仓库**：

1. Cloudflare 控制台 → Workers & Pages → `mexico-web` → Settings → Build → Connect
2. 仓库 `AAAAmoyuan/Mexico_web`，分支 `main`
3. **构建命令 `npm ci && npm run build`**（不要留空），**部署命令 `npx wrangler deploy`**

> Astro 是构建型项目，静态资源目录已改成 `./dist`。构建命令必须先生成 `dist/`，
> 否则 `wrangler deploy` 找不到文件会失败（失败时 Cloudflare 保留上一版，站点不会挂）。

也可以本机手动发布：

```bash
npm run build && npx wrangler deploy
```

### 一次性配置（已做完就不用管）

1. **GitHub OAuth App**：https://github.com/settings/applications/new
   - Homepage URL：`https://mexico-web.luyonghuang.workers.dev`
   - Authorization callback URL：`https://mexico-web.luyonghuang.workers.dev/api/callback`
2. **Worker 变量**（Settings → Variables and Secrets）
   - `GITHUB_CLIENT_SECRET`（**Secret**）← 只有这一个需要手动加
   - `GITHUB_CLIENT_ID` 写在 `wrangler.jsonc` 的 `vars` 里，每次部署自动带上
     （它会在授权链接里明文出现，不算密码；而 wrangler 部署时会把后台手动加的
     普通变量删掉，所以放在配置文件里才不会丢。`keep_vars: true` 是第二道保险）
3. 换域名时：**`admin/config.yml` 不用改**（里面写的是 `__ORIGIN__`，由 `src/worker.js`
   按当前访问的域名替换）。只需要回 GitHub OAuth App 加一条 Redirect URI：
   `https://新域名/api/callback`

### 绑定自定义域名（可选）

1. 把域名作为 zone 加到 Cloudflare（输入**根域名**，如 `f-lexin.com`）
2. 核对扫描出来的 DNS 记录：**MX 必须保留**（企业邮），指向服务器的 A 记录建议设成「仅 DNS」（灰云）
3. 去域名注册商把 NS 改成 Cloudflare 给的两条，等生效
4. Workers & Pages → `mexico-web` → 设置 → 域和路由 → 添加 → **自定义域** → 填域名
5. 回 GitHub OAuth App 加 Redirect URI：`https://新域名/api/callback`
6. 重新部署一次（不用改任何文件）

站点同时挂在 workers.dev 和自定义域名上都能用，后台登录会自动跟着当前域名走。

### 首页 SEO / 分享标签

页面正文是 ssets/js/content.js 在浏览器里填的，但 **WhatsApp、Facebook、微信的爬虫不执行 JS**，
只能读原始 HTML。所以 Worker 在返回 / 时会把 content/site.json 里的
seo.title / description / og_title / og_description / og_image 直接写进 HTML，
并补上 og:url 和 canonical（分享图必须是绝对地址才有效）。

改了这三项之后：

- 网页标题、搜索描述：刷新页面就生效
- **分享卡片**：WhatsApp / Facebook 自己有缓存，可能几天不变；
  想立刻看到效果，用 [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) 输入网址点「再次抓取」

wrangler.jsonc 里的 ssets.run_worker_first 列出了必须先过 Worker 的路径
（/、/index.html、/admin/config.yml），改路由时注意同步。

### 缓存策略

`_headers` 里分区设置，别再把 CSS/JS 设成长期缓存（文件名不变，改了用户看不到）：

| 路径 | Cache-Control | 原因 |
|---|---|---|
| `/assets/css/*`、`/assets/js/*` | `max-age=0, must-revalidate` | 文件名固定，必须每次校验 |
| `/assets/img/*` | `max-age=31536000, immutable` | 后台换图会生成新文件名 |
| `/content/*` | `max-age=0, must-revalidate` | 后台改的字要立刻生效 |
| `/admin/*` | `no-store` | 后台不能缓存 |

改 CSS/JS 后如果想让已缓存的老访客立刻更新，把 `index.html` 里的 `?v=2` 递增一位。

### 注意

- 三屏结构固定 3 屏；后台只能改内容，不能加第 4 屏
- `content/site.json` 里图片路径以 `/` 开头（从站点根目录算），后台选图后自动是 `/assets/img/uploads/...`
- `.assetsignore` 里的东西（README、_preview、src、wrangler.jsonc 等）不会出现在网站上
