# 成长积分（MasonPoints）

面向手机使用的 H5：家长维护加减分规则与奖品，孩子查看积分并兑换；打开网页登录后进入首页，底部为 **首页 / 快速记分 / 积分兑换 / 更多功能**。

## 本地开发

### 1. 安装依赖（首次）

在项目根目录的上一级进入项目，或直接在根目录执行：

```bash
cd server && npm install && cd ../client && npm install && cd .. && npm install
```

### 2. 启动（必须在项目根目录）

根目录指含有本 `README.md` 和根目录 `package.json` 的文件夹（与 `server/`、`client/` 同级）。

```bash
cd /path/to/MasonPoints
npm run dev
```

终端里应出现 **server** 与 **client** 两行日志：

- 前端（页面）：终端里 Vite 打印的地址，一般为 **http://127.0.0.1:5173** 或 **http://localhost:5173**（浏览器打开这个，不要只开 8787）
- 后端 API：**http://127.0.0.1:8787**（由 Vite 把 `/api` 代理到该地址，一般无需单独在浏览器打开）

### 3. 若 `npm run dev` 报错

| 现象 | 处理 |
|------|------|
| **EMFILE: too many open files, watch**（多出现在 macOS） | 在根目录改用：`npm run dev:simple`（后端不监视文件变化，改代码后需手动重启 server 进程）。或在本机终端执行：`ulimit -n 10240` 后再 `npm run dev`。 |
| **端口被占用**（EADDRINUSE） | 关掉占用 **5173** / **8787** 的旧进程，或修改 `client/vite.config.ts` 的 `port` / 服务端监听端口。 |
| **Vite 启动时报网络 / uv_interface_addresses** | 已默认只监听本机；请用 **http://127.0.0.1:5173** 访问。需要手机连本机时：在 `client` 目录执行 `npm run dev:host`，并确保电脑与手机同一 Wi‑Fi。 |
| **只起了后端，浏览器打不开页面** | 必须同时有 **client**（Vite）进程；请确认用的是根目录的 `npm run dev`，且 client 没有报错退出。 |

也可手动开两个终端（不依赖 concurrently）：

```bash
# 终端 A — 后端（无 watch，最省事）
cd server && npm run dev:simple

# 终端 B — 前端
cd client && npm run dev
```

### 4. 首次使用

浏览器打开前端地址 → **注册 / 登录** → 在 **更多功能** 里维护大类与分数项目、奖品、孩子信息 → **首页** 选日期查看流水；**快速记分** 里按项目记分；**积分兑换** 里兑换奖品。

## 生产部署注意

- 设置环境变量 `JWT_SECRET` 为足够长的随机字符串。
- 可选：`SQLITE_PATH` 指定 SQLite 文件路径。
- 前端 `npm run build` 后，将 `client/dist` 交给任意静态资源服务；并把 API 部署到可访问域名，前端需将请求指向该域名（开发时代理仅在本地生效，生产要在 `client` 内配置 `VITE_API_BASE` 或同源反向代理）。

## 技术栈

- 前端：Vite + React + TypeScript + React Router
- 后端：Node.js + Express + better-sqlite3 + bcrypt + JWT

## 数据说明

- 一个家庭对应一个家长账号；当前版本默认一个孩子档案（数据结构预留多孩子扩展）。
- 登录后会保存家长令牌与孩子令牌；读接口优先使用家长令牌。
