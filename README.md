# 原力未来邮局 1.2 · 仅限演示
Windows 独立版完整解压，双击「启动扫码邮局.bat」，见本地版说明.txt。使用 portable.py 打包，依赖 CPython 3.14.10 embed amd64 与 pycryptodomex 3.24.2 cp37 abi3 win_amd64。
运行 python build.py 生成 post.html。直接打开仅在当前页面内存中保存一组信，刷新、离场或关闭页面即丢失。网页只模拟倒计时。完整演示先用 python -m pip install -r requirements.txt，再运行 python postbox.py --lan，在浏览器访问 http://127.0.0.1:8787/post 。不加 --lan 时仅本机可用。运行 python test_post.py 检查到期与销毁。

展机与手机连接同一可信的私有 Wi-Fi。手机服务绑定私有 IPv4 端口 8788，若有多个网卡可通过 FC_POST_IP 指定。仅开放邮局页面及演示接口，禁止转发至公网。手机端用 HTTP 传输，使用虚构内容及独立的测试口令。手机扫码写信或录制媒体，封存后大屏显示取信码。取信时大屏用本机摄像头识码。详见使用说明.txt。

模拟 1/5/10 年为 30/60/90 秒。服务器保存到用户目录 .forcecity-post-demo/post.db，正文与媒体通过 AES-GCM 保存，六位演示口令经 PBKDF2 派生密钥。时间与是否寄出等元数据可见。24 小时后停止访问，启动及运行期间每五分钟清理过期记录。下载文件不自动删除。没有密码找回、永久域名或长期存储承诺。真实运营前需另建 HTTPS、认证、备份与密钥托管，并完成隐私与安全审查。禁止用于真实私人留言。

qrcode.js © 2009 Kazuhiko Arase (MIT). See QR-LICENSE.txt.
jsQR (Apache-2.0). See jsQR-LICENSE.txt.
