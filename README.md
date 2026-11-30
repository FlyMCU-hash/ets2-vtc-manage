# Peak 车队中心

版本 **V4.1.1**。面向欧卡 / 美卡车队的全栈管理平台：成员用 TMP ID 登录后接档、查在线；管理员按权限管理成员、积分、活动、商城和游戏内容 DLC。

同一套 Vue 界面有网站和 Windows 桌面程序两个入口：

- 网站由 `server/` 提供。改页面后重新构建网页并上传即可，已安装的桌面程序会自动用到新页面，不用重新打包安装程序。
- Windows 桌面程序是启动器。正式包加载上面的网站，额外提供本机欧卡能力：存档部署、工具箱、欧卡路径、更新检测。更新日志只在桌面端弹出。

车队数据在网站的 MySQL 里。桌面程序不带数据库，也不保存数据库密码。

## 功能特性

- **双轨登录**：成员用 TMP ID 登录；管理员在设置中创建账号，支持 Session 与桌面端 Token 两种认证。
- **细粒度权限**：7 项权限键按需授予（见下表），后端每个业务接口都按权限真实拦截，前端菜单与操作随权限显隐。
- **权限即时生效**：管理员身份或权限变更时，服务端主动吊销该成员全部已登录会话；`/api/me` 刷新即拿到最新权限。
- **管理员身份开关**：新增 / 编辑成员时可勾选「管理员身份」，列表中以标签标识；超级管理员可一键回收全部成员的权限。
- **操作留痕**：所有后台修改写入操作记录（oplog），所有管理员可见。
- **登录界面美化**：极光渐变背景、玻璃态卡片、轨道环、浮动光斑、Logo 旋转光晕、按钮扫光动画，支持深浅主题。
- **移动端适配**：`≤640px` 下侧栏压缩成图标导航、表单单列、表格横向滚动、弹窗适配 `100dvh`，手机浏览器可直接使用。

## 权限一览

| 权限键 | 覆盖菜单 | 说明 |
| --- | --- | --- |
| `members` | 新增成员、成员管理 | 成员查看、新增、编辑、退队与删除 |
| `points` | 积分管理 | 给成员增减积分并查看流水 |
| `activities` | 活动管理、签到记录 | 活动设置与查看签到记录 |
| `store` | 商品管理、兑换记录 | 商城商品管理与兑换记录 |
| `dlc` | 游戏内容 DLC | DLC 管理与封面缓存 |
| `monitor` | 在线用户 | 查看在线用户会话 |
| `settings` | 账号创建 / 账号设置 / 权限管理 | 账号与权限的管理 |

判定规则：`permissions[key] !== false` 为默认允许，显式设为 `false` 才回收；管理员且未配置权限时默认全开；超级管理员不受限制，并拥有「一键回收全部权限」能力。

## 模块

每个功能是 `src/modules/某功能/`。`module.ts` 写编号、标题、分组、排序、图标和权限，`Page.vue` 是页面。壳子按 `groupOrder`（`['', '接档器', '车队管理', '商城管理', '系统设置']`）收集，再按账号权限显示。`local: true` 的模块只在桌面程序里出现。

| 模块 | 菜单名 | 分组 | 谁能看见 |
| --- | --- | --- | --- |
| home | 首页 | 顶部 | 已登录 |
| changelog | 更新日志 | 弹层 | 桌面端弹出 |
| deploy | 存档部署 | 接档器 | 仅桌面端 |
| fleet | 在线成员 | 接档器 | 已登录 |
| servers | 服务器 | 接档器 | 已登录 |
| toolbox | 工具箱 | 接档器 | 仅桌面端 |
| member-add | 新增成员 | 车队管理 | 成员权限 |
| members | 成员管理 | 车队管理 | 成员权限 |
| points | 积分管理 | 车队管理 | 积分权限 |
| activities | 活动管理 | 车队管理 | 活动权限 |
| checkins | 签到记录 | 车队管理 | 活动权限 |
| store | 积分商店 | 商城管理 | 已登录 |
| my-redeems | 我的兑换 | 商城管理 | 已登录 |
| products | 商品管理 | 商城管理 | 商城权限 |
| redeems | 兑换记录 | 商城管理 | 商城权限 |
| profile | 账号设置 | 系统设置 | 已登录 |
| online-users | 在线用户 | 系统设置 | 监控权限 |
| permissions | 权限管理 | 系统设置 | 设置权限 |
| settings | 平台设置 | 系统设置 | 已登录 |
| accounts | 账号创建 | 系统设置 | 设置权限 |
| oplog | 操作记录 | 系统设置 | 仅管理员 |
| about | 关于 | 系统设置 | 已登录 |

新加一页时，建目录并写出 `module.ts` 和 `Page.vue`。分组名已经在 `groupOrder` 里时，不用改壳子。

## 目录结构

```
src/
  kernel/            会话、权限、接口、本机调用、依赖 DLC
  shell/             登录页、主框架
  modules/           功能模块，每个目录自带 module.ts 和 Page.vue
  ui/                通用 UI 组件
src-tauri/
  src/lib.rs         窗口、托盘、本机命令
  src/native/        存档部署、改档、备份、TMP 前缀
  tauri.conf.json    正式包加载线上网站
server/              网站和接口，页面在 server/dist
scripts/build-web.mjs  构建网页到 server/dist
scripts/pack.mjs     打安装包、解压包、调试包
打包.bat             双击打包
发布/                打包产物（由 pack 时自动创建）
```

## 如何运行

需要 Node.js、Rust，以及 Windows 上的 WebView2。网站还需要 MySQL。

```powershell
npm install
cd server
npm install
```

调试桌面窗口，页面来自本机 Vite：

```powershell
npm run tauri dev
```

只看网页，地址 `http://localhost:1420`。浏览器里没有存档部署、工具箱和检查更新。

```powershell
npm run dev
```

构建网站并放到 `server/dist`：

```powershell
npm run build:web
cd server
copy .env.example .env
npm start
```

浏览器打开 `http://127.0.0.1:3000`。把 `server/dist` 上传到线上后，已安装的桌面程序会直接用到新页面。

打安装包。产物在 `发布/`，也可以双击 `打包.bat`。只有本机能力或安装程序本身变了，才需要发新的安装包。

```powershell
npm run pack
```

## 服务端（server/）

Express + MySQL。核心文件：

| 文件 | 作用 |
| --- | --- |
| `server.js` | 入口：网页、后台接口、权限中间件、定时任务 |
| `db.js` | 成员、登录、权限定义（`PERMISSION_DEFS` 共 7 项） |
| `adminAuth.js` | 管理员认证、权限校验、会话吊销（`revokeAdminTokensForMember`） |
| `bizDb.js` | 活动、签到、商品、兑换 |
| `clientApi.js` | 桌面端 `/api/client/*`，以及安装包更新 |
| `openApi.js` | 机器人只读接口 `/api/open/*` |
| `checkinAuto.js` | 按地图坐标自动签到 |

环境变量复制 `.env.example`，至少填写 `SESSION_SECRET`、MySQL 和 `BOT_API_TOKEN`；详情见 `server/README.md`。生产用 PM2：

```bash
pm2 start ecosystem.config.js
pm2 save
```