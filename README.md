# RCBF 鱼尾铣刀三站研磨教学演示

国内直连（推荐）：<https://mcp.edgeone.site/share/MUsKkAxrId4P7644e60Ic>

GitHub Pages 备用：<https://rand0m1y.github.io/rcbf-demo/>

![演示界面](share-cover.jpg)

这是一个单文件、纯前端的 3D 交互演示，包含三站：

1. 鱼尾与段差
2. 左旋沟槽
3. 右旋交叉齿

页面内置全部脚本和样式，不需要服务器端程序。打开网页后可以播放、暂停、切换工站与视角，并在右侧调整示例参数、保存或导入本地 JSON 方案。

## 使用说明

- 建议使用支持 WebGL 2 的现代浏览器（Chrome、Edge、Safari 或 Firefox）。
- 手机和电脑均可访问；手机竖屏时刀柄朝上、砂轮在右侧。
- 页面为纯静态内容，参数方案仅保存在访问者自己的浏览器 `localStorage` 中。
- 演示采用示例参数，仅用于工艺讲解，未经实机校准。

## 发布

- 国内直连版：由 `edgeone-loader.html` 部署至腾讯 EdgeOne Pages 分享通道，页面从 jsDelivr 镜像读取压缩后的 `demo.html.gz`，再在浏览器内解压展示。该通道免登录、免备案，适合直接转发；如需绑定自有域名或长期管理，请把仓库导入 EdgeOne Makers 控制台。
- 海外 / 备用版：`index.html` 是完整独立的单文件，已通过 GitHub Pages 发布，也可直接上传到任意静态托管。
