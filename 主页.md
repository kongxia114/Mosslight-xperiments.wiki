# 欢迎来到 Mosslight 实验室档案馆

这里存放了 `Mosslight` 启动器在开发过程中的底层协议分析、踩坑记录以及各种硬核教程。由于内容过于详尽，我们将它们拆分成了以下几个部分：

### 📚 核心技术文档

*   **[Minecraft 正版验证开发指南](Minecraft-Auth-Guide)**：包含微软 OAuth2 六步验证链、Azure 应用注册、Mojang API 白名单申请避坑，以及 authlib-injector (外置登录) 协议深度分析。
*   **[启动器开发 23 个血泪踩坑记录](Pitfalls)**：从 PyQt5 跨线程崩溃、DNS 压缩指针解析，到微软 token 轮换机制，每一条都是实打实的排错经验。

### 🚀 关联项目

*   [Mosslight-xperiments](https://github.com/kongxia114/Mosslight-xperiments)：本实验仓库（包含 Forge/Fabric 自动化、账号验证等早期原型）。
*   [Mosslight-Launcher](https://github.com/kongxia114/Mosslight-Launcher)：Python + PyQt5 初代实现版（史山代码纪念版）。
*   [Mosslight-Launcher-2](https://github.com/kongxia114/Mosslight-Launcher-2)：C# 现代重构版（当前主力开发方向）。
