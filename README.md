# Webhook Tester for TOS

Webhook Tester captures HTTP requests so you can check what your webhook sender delivers. Install the package for your NAS architecture on TOS 7 with Docker Engine.

1. Use the app at `http://127.0.0.1:19237/` on the NAS. From another device, use an authenticated private proxy connected to the NAS loopback port.
2. Create a test session and copy its capture URL. Send a sample request to that URL using a client that can reach it.
3. Open the session and inspect the received request method, path, headers and body. Use synthetic test data. Session URLs and captured requests can contain private information, so share them only with their intended users.

The package uses in-memory storage. Sessions expire and restarting the container clears them. The standalone app uses the upstream health endpoint at `/healthz`.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。应用监听 NAS 本机回环端口 19237。其他设备可经带身份验证的私有代理访问应用界面。

在界面新建会话并复制接收地址，将合成样例请求发到这个地址，再在会话里查看请求方法、路径、请求头和正文。请妥善保管会话地址。会话与记录保存在内存中，重启后会清空。健康检查路径为 `/healthz`。

[Upstream instructions / 上游说明](https://github.com/tarampampam/webhook-tester/tree/v2.3.0) · [Upstream license / 上游许可证](https://github.com/tarampampam/webhook-tester/blob/v2.3.0/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
