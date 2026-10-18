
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

---

### 第二页：`Pitfalls` 正文内容
*(建一个名为 `Pitfalls` 的页面，把下面这段全贴进去)*

```markdown
以下是开发过程中踩过的 23 个深坑，每一条都是实打实的排错经验。

1. **`except Exception` 吞掉 ImportError**：这是导致主项目“默认游戏目录不生效”的元凶。配置文件读取现在只捕获 `OSError` / `ValueError`。
2. **Query 协议偏移量**：响应格式是 `FE FD` + type + session + body。第一版用了固定偏移量 `data[16:]`，导致全部解析失败。必须检查 magic bytes 并动态计算偏移。
3. **DNS 压缩指针**：SRV 响应中的域名可能是压缩指针（以 `0xC0` 开头），不进行解压会读出乱码。
4. **`QByteArray` 悬垂指针**：`QBuffer(QByteArray())` 中的临时对象会被 GC 回收，导致 QBuffer 指向已释放的内存，直接引发 `0xC0000409` 崩溃。必须保持引用。
5. **信号连接了但忘了发请求**：只连接了下载信号却忘了调 `request()`，表现是“头像一直加载中，无报错”。
6. **`self.server` 不是包装对象**：在 `BaseHTTPRequestHandler` 中，`self.server` 是 httpd 本身，不要在外部包一层，否则会报 AttributeError。
7. **204 不是 404**：ALI 的 `profile` 接口在未找到 UUID 时返回 `204 No Content`。如果当成 404 处理，会把“这人不在该站”误判为“服务器坏了”。
8. **修改 `objectName` 后需重新应用样式**：必须调用 `unpolish` 和 `polish`，否则 Qt 不会重新计算 QSS。
9. **布局尾部的 Spacer**：列表容器末尾一定要加 `addStretch()`，插入卡片时用 `insertWidget(count()-1, ...)`，否则内容不足一屏时会拉伸变形。
10. **必须使用 Fusion 样式**：Windows 原生样式会覆盖自定义 QSS（无报错），必须在创建控件前 `app.setStyle("Fusion")`。
11. **控制台编码问题**：中文控制台是 GBK，打印带 emoji 的服务器 MOTD 会触发 `UnicodeEncodeError` 崩溃。启动时需执行 `reconfigure(errors="replace")`。
12. **`host` 字段有两种格式**：玩家列表路径下 `host` 是主机名（需拼端口）；外置登录路径下是全路径 URL。无脑拼端口会产生 `https://.../api:0` 这种错误。
13. **设备代码轮询的“未授权”不是错误**：服务器返回 `authorization_pending` 是正常状态（用户还没输完代码），若直接判失败会导致程序秒崩。
14. **`refresh_token` 会轮换**：每次刷新都会生成新 token 并作废旧 token。若不更新存储，下次将报 `invalid_grant`。测试用的假服务器必须实现轮换机制。
15. **“能登录”≠“拥有游戏”**：微软链前四步能拿 token，第五步 `entitlements/mcstore` 才能验证是否购买。
16. **`RpsTicket` 必须加 `d=` 前缀**：Xbox Live 验证要求 `"RpsTicket": "d=<access_token>"`，漏了前缀会导致极度诡异的失败。
17. **禁用的按钮不显示 Tooltip**：Windows 下 `setEnabled(False)` 的按钮悬停没提示。正确做法是保持按钮可点，点击后在状态栏提示缺少什么。
18. **按钮状态机卡死**：在 `failed` 信号触发时，线程可能还没完全退出（`isRunning()` 还是 True），导致按钮永久置灰。需要配合 `QThread.finished` 信号做兜底。
19. **OAuth 错误码需查看 AADSTS 详情**：`unauthorized_client` 可能是 ID 不存在（`AADSTS700038`）或未开启公共流（`AADSTS700016`）。
20. **日志脱敏关键词太宽泛**：把 `auth` 加入敏感词，导致搜索结果里的 `author` 全变成了 `***`。需精确匹配 `authorization`。
21. **URL 中的敏感信息**：OAuth 授权码在 `?code=...` 中，普通的按键名脱敏无法处理，需单独正则处理 URL。
22. **后台线程直接写日志会闪退**：`logbook` 从后台线程回调直接调 UI 的 `appendHtml` 会导致间歇性崩溃。必须使用 `pyqtSignal` 跨线程传递。
23. **只记录 Body 会漏掉关键信息**：`authlib-injector` 的自动检测依赖响应头 `X-Authlib-Injector-API-Location`。若不记录 Header，排错两眼一抹黑。
```

---
贴完之后，别忘了把这两个页面也加到 `_Sidebar` 的目录里，这样整个文档就彻底长成了。快去试试吧！