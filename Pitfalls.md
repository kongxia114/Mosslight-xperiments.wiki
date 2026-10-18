## 以下是开发过程中踩过的 23 个深坑，每一条都是实打实的排错经验。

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