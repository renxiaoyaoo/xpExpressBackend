# xpExpressBackend

**Express 搭网站** —— 弦圃智能科技（5ibody）官网 + API 后台的早期整套代码（2018 年底）。

> 注意：本仓 `master` 分支只有本文件的最初两行，**全部代码在 `develop` 分支**（97 个文件）。

## 结构

| 入口 | 启动 | 默认端口 | 内容 |
|---|---|---|---|
| `appWeb.js` | `npm run startWeb` | 80（可用 `PORT` 环境变量改） | 官网：`web/`（EJS 视图 + 静态页：首页/产品/关于），静态资源在 `static/` |
| `appServer.js` | `npm run startServer` | 3249（可用 `PORT` 改） | API 与管理后台：`server/`（路由/鉴权/JWT/Mongoose 模型/后台视图），含 `/backend` 管理页、`/login`、`/register`、`/api/v1` 等 |

依赖年代：Express 4.16、Mongoose 5.3、EJS 2.6（见 `package.json`，无 lockfile）。

## 现状（2026-12-02 复活实测）

在 Node **v10.24.1** 下 `npm install` 成功（128 个包），两个入口实测结果：

- **appWeb（官网）：能跑** ✅ —— 首页 `/` 返回 200（标题「首页 - 弦圃智能科技」），`/product.html`、`/about.html`、静态资源均 200。首屏截图存档在构建记录中。
  - ⚠️ 启动前置条件：`appWeb.js` 启动时会 `readFileSync` 读取 `keys/ws5ibody/` 下的 5 个证书文件（`5ibody.com.key/.crt`、`issuer.crt`、`cross.crt`、`root.crt`）。该目录被 `.gitignore` 排除、从未提交，**缺失时进程直接 ENOENT 崩溃**。实际上它用的是 `http.createServer`，证书内容并不被使用——放一份自签桩证书即可启动；真要上 HTTPS 需换回真实证书并改用 `https.createServer`。
- **appServer（API/后台）：进程能起、页面能出，数据库功能不可用** 🟡
  - `GET /backend` 返回 200（管理后台页正常渲染）；`POST /login` 的参数校验逻辑正常应答。
  - ⚠️ `GET /` 与 `/abc` 返回 403 `API not found.`：路由里 `res.render("index")`，但 `server/views/` 下没有 `index.html`（只有 404/backend/backendLogin/sendEmailFindPwd 四个视图），属当年就缺的视图文件。
  - ⚠️ MongoDB 不可用：`server/mongodb/dbConnect.js` 硬编码 `mongodb://user:password@localhost:27017/firstDb`（占位凭据）。无本地 Mongo 时 mongoose 报错但进程不崩；一切查库接口（登录校验、注册、兑换码等）实际不可用，需要自备 MongoDB 并改此连接串。
  - ⚠️ `server/config/`（`smsConfig.json`、`secretKey.json`、`userConfig.json`）被 `.gitignore` 排除、不在仓内，短信验证码等功能缺配置不可用。

## 复活路径

1. 用 Node 10（或兼容年代的版本）`npm install`
2. 给 `keys/ws5ibody/` 放齐 5 个证书文件（自签即可，仅为通过启动读取）
3. `PORT=8080 npm run startWeb` 看官网；`npm run startServer` 起 API
4. 要恢复数据库功能：本地起 MongoDB、建 `firstDb` 与对应用户后改 `dbConnect.js` 的连接串；要恢复短信：补 `server/config/` 三个 JSON
