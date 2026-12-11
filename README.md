# 天机不可泄露

## 手机部署
1. 在 GitHub 手机浏览器（必要时开启桌面网站）创建公开仓库，默认分支 main。
2. 解压 ZIP，将 index.html、words.json、validate.mjs 上传到仓库根目录；通过 Add file / Create new file 创建 `.github/workflows/validate.yml` 并粘贴对应内容。
3. Settings → Pages → Deploy from a branch → main / root → Save。等待 Actions 完成，打开 Pages 给出的链接。
4. 单机试玩无需后端；联机需要能访问 PeerJS 公共信令及 CDN。建房后复制邀请链接。

## 献宝后台
1. Cloudflare 控制台 Workers & Pages 创建 Worker，编辑代码，将 worker/index.js 全部粘贴并部署。
2. Storage & databases → KV 创建命名空间，在 Worker Settings → Bindings 添加 KV namespace，变量名 KV。
3. GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens，创建仅授权该仓库 Contents read/write 的 token。
4. Worker Settings → Variables and Secrets：添加 REPO（用户名/仓库名）、GITHUB_TOKEN（Secret）、ADMIN_PASSWORD（Secret）。重新部署。
5. 游戏设置填写 Worker HTTPS 地址；管理员另填密码。不要把 token 放在网页中。

## 说明
词库共 7505 词，分 21 个法门、5 个境界，可继续扩充。浏览器本地保存房主状态和管理员密码；不要在共享设备保存管理员密码。房主权威模式无法防止房主本人查看本地状态，公开词库也不能防止玩家自行搜索。KV 限流与重复检测不是原子操作，公开服务应进一步加强认证与并发控制。PeerJS 公共服务不保证可用性。未进行真实跨设备、Cloudflare 或 GitHub 部署验证。
