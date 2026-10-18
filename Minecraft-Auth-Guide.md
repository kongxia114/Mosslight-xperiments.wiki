本项目是一个独立的实验项目，用于验证“正版账号验证”在启动器中应该如何实现。UI 仅作为外壳，核心在于验证层。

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