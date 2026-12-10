Faith PWA 部署与安装
1. 把本文件夹里的所有文件(含 data/ 目录)原样上传到任意 HTTPS 静态托管:
   - GitHub Pages:新建仓库 → 上传全部文件 → Settings → Pages → 选择 main 分支根目录
   - 或 Netlify / Cloudflare Pages / Vercel:直接拖拽文件夹
2. 手机浏览器打开部署后的网址:
   - iPhone(Safari):分享 → 添加到主屏幕
   - Android(Chrome):菜单 → 安装应用 / 添加到主屏幕
3. 首次打开会缓存全部内置内容(古兰经全文+四十圣训),之后可离线使用。
4. 更新版本时修改 sw.js 里的 V 版本号(如 faith-v2),让设备刷新缓存。
注意:不能直接双击 index.html 或用 file:// 打开,PWA 必须通过 HTTPS 或 localhost 访问。
