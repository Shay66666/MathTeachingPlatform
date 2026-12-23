初高中数学智慧教学平台 · v1.0.0
GitHub Pages 在线体验版
==================================

一、部署
1. 在 GitHub 中创建名为 MathTeachingPlatform 的仓库（例如使用公开仓库）。
2. 解压本压缩包。将解压后的全部内容上传至仓库 main 分支根目录。
   必须让 index.html、.nojekyll 与 assets 文件夹直接位于仓库根目录，
   不要把 ZIP 整体上传，也不要多套一层目录。README-GitHub-Pages.txt 可一并上传。
3. 在仓库 Settings > Pages 中，将 Source 设为 Deploy from a branch，
   选择 main 分支与 / (root)，点击 Save。
4. 等待 Pages 部署成功后，在 Settings > Pages 查看实际网站地址并打开。
   项目站点通常形如 https://<用户名>.github.io/MathTeachingPlatform/。
5. 首次部署后请确认各工作中心可打开、二次函数实验正常、浏览器刷新不丢失
   正常保存的本地记录。手机端也需要验证。

二、使用说明及边界
- 网页版由正式课堂运行包中的 dist/ 提取。无需 Node.js 或 BAT，
  不包含源码、服务端代理、开发依赖及私有数据。
- 数学教学、备课、出题组卷、TMC、MITE、模拟学情与档案功能沿用 v1.0.0。
  本版仅覆盖首期二次函数专题；待恢复资源不作填充。
- GitHub Pages 不运行本项目的本地 AI 代理；真实 AI 服务不可用，请保持 AI 关闭。
  已在网页入口增加部署说明和连接限制（connect-src 'none'），
  不允许 Fetch/XHR 等主动网络连接。若需要真实 AI，请使用本地课堂包的受控代理。
- 在线访问本身需要网络。数据保存在设备上当前浏览器的 IndexedDB（或内存降级），
  不等于云端同步，也不会自动继承原本地课堂包里保存的记录。
  需跨设备或迁移时使用平台现有的 JSON 备份导出/导入功能；清理浏览器前请先备份。
- 不录入真实学生个人数据，不上传学生名单、作答、成绩、备份、密钥等内容。
  GitHub Pages 是静态站点服务，不等同于有登录鉴权或真实考试保密能力的教学系统。

三、来源与修改范围
- 来源：MathTeachingPlatform-v1.0.0-classroom.zip 的 dist/。
- 30 个 JS/CSS 资源按原字节保留；index.html 增加网页版说明、connect-src 限制
  与适用描述，新增 .nojekyll 和本文档。未重新构建或修改数学教学核心逻辑。
- 原 source.zip 和 classroom.zip 不受影响。
- 请将该版本作为教师体验和模拟教学的在线发布版本，不作为实证结论。
