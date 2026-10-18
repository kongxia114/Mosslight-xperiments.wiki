
## 本项目是一个独立的实验项目，用于验证“正版账号验证”在启动器中应该如何实现。UI 仅作为外壳，核心在于验证层。

> 注：本目录仅拷贝了主项目的样式和头像模块，不修改主项目任何代码。

## 三种验证方式对比

| 验证方式 | 微软登录 (OAuth2) | 外置登录 (authlib) | 玩家列表 (旧方式) |
| :--- | :--- | :--- | :--- |
| **用户输入** | Azure 客户端 ID | 验证站地址 + 角色名 | 服务器地址 + 玩家名 |
| **验证主体** | Mojang/Microsoft | 第三方验证站 | 服务器代 Mojang 验证 |
| **能证明什么** | 这是真正的正版，且属于你 | 在该站拥有该角色，密码证明归属 | 是真正的正版账号 |
| **是否需要密码** | 走微软官方网页，本地不留密码 | 查名不需，证明归属需要 | 不需要 |

---

## 1. 微软登录 (正版验证)

### 旧的复制链接方法已失效
旧流程需要浏览器重定向到 `login.live.com` 并复制 URL 回启动器，现在此路径已被微软封禁，会返回 `removed=true`。

现在的正规路径有两种：
1. **设备代码流 (Device Code Flow)**：在启动器显示代码，用户在网页输入（本项目采用，PCL CE 也在用）。
2. **授权码 + 本地回环**：自动打开浏览器并重定向到本地服务器接收回调。

### 微软六步验证链
```text
1. OAuth2: 获取 Microsoft access_token (devicecode → token)
2. Xbox Live 验证: user.auth.xboxlive.com/user/authenticate
3. XSTS 授权: xsts.auth.xboxlive.com/xsts/authorize
4. Minecraft 登录: api.minecraftservices.com/authentication/login_with_xbox
5. 检查游戏拥有权: api.minecraftservices.com/entitlements/mcstore ← 只有这步才是“正版”
6. 获取玩家档案: api.minecraftservices.com/minecraft/profile
```
⚠️ **注意**：任何普通的微软账号都能通过前四步，只有第 5 步（`mcstore`）才能真正查验是否购买了游戏。“能登录”和“拥有游戏”是两码事。

### 如何申请 Minecraft API 权限（白名单）
这是最容易卡脖子的地方。仅配置 Azure 是不够的，Mojang 官方还需要人工审核。
1. 前往 `portal.azure.com` 注册应用（选择支持个人账号的选项）。
2. 在“身份验证”中开启“允许公共客户端流”。
3. 复制“应用程序(客户端) ID”填入程序。
4. **⚠️ 必须申请白名单**：前往 `https://aka.ms/mce-reviewappid` 提交表单。否则第 4 步永远报 403 `Invalid app registration`。
5. （成功案例参考）：有开发者提交表单后，Mojang 审核确认应用符合要求，随后将 Client ID 加入了白名单。

### 常见问题：Azure 登录报错 `AADSTS16000`
如果你在 Azure 门户登录时看到此错误，原因是：个人微软账号默认登录的是没有目录的“Microsoft Services”系统租户，无法在此创建应用。
**解决办法**：使用无痕模式，前往 `https://azure.microsoft.com/free/` 注册一个全新的免费租户，成为该租户的管理员即可。

> 注：注册租户需要信用卡/借记卡验证，但不扣费，只要不主动点击“升级”即可。虚拟信用卡会被拒绝，虚拟卡申请会违反条款。

---

## 2. 外置登录 (authlib-injector / Yggdrasil)

### 原理
`authlib-injector` 会劫持游戏客户端的 Mojang 验证请求，重定向到第三方皮肤/验证站。本质上是模拟了 Yggdrasil API。

### 自动检测
用户只需输入验证站地址（如 `demo.lunch.ink`），启动器请求后读取响应头：
`X-Authlib-Injector-API-Location: /api/yggdrasil/`
需要使用 `urljoin` 拼接为真实 API 路径。

### 实测记录 (demo.lunch.ink)
*   `GET /` 返回 200 和正确的 API 路由。
*   未知角色名在 `POST /api/profiles/minecraft` 中返回空数组。
*   未知 UUID 在 `GET /sessionserver/.../profile` 返回 204（非 404）。
*   **缺少全量列表接口**：无法获取所有玩家列表，只能按名字查询。
*   **皮肤未上传**：测试账号 `kongxia_114` 的 `textures` 属性为空（`{}`）。此时需回退到本地默认皮肤，不要请求 mc-heads 等站（它们不认第三方 UUID）。

### 非标准兼容处理（必须实现）
1.  **信封包裹**：标准规范中接口返回纯数组，但该站返回了 `{"success": true, "data": [...]}`。代码必须通过 `_unwrap()` 兼容。
2.  **错误对象**：标准规范 `error` 是字符串，该站返回的是对象 `{"code": ..., "message": ...}`。需要优先读取 `errorMessage`。

### 两种查询模式
*   **仅查名（无密码）**：通过 `POST /api/profiles/minecraft` 判断角色是否存在。
*   **登录验证（需密码）**：通过 `POST /authserver/authenticate` 获取 token，证明归属。密码仅在内存中流转，不落盘、不记录日志。

### 头像获取
通过解析 `textures` 字段获取皮肤 URL（需校验 `skinDomains`）。下载 64x64 原图，使用主项目的 `face_pixmap()` 裁切面部和帽子层。

---

## 3. 玩家列表 (旧方式)

*   **正版验证服 (`online-mode=true`)**：服务器向正版服务器请求验证，玩家在列表中即为正版。
*   **离线服 (`online-mode=false`)**：不验证，任何人都能进。

### 查询状态分类
1.  `verified`：在列表中，验证通过。
2.  `absent`：不在列表中（未加入或非正版）。
3.  `inconclusive`：SLP 只返回 12 个样本，如果你不在样本中，无法下结论。
4.  `error`：连接失败。

⚠️ 优先使用 Query 协议（返回全量），如果服务器没开 Query，再退回 SLP（最多12人）。大服务器（如 Hypixel）SLP 样本基本不可用。
```

