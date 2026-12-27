# SKI:PHIX的天气预报局 · 内部制作工作台

## 部署
1. 在 Supabase 项目页面的 Connect 或 Project Settings > API Keys 中找到 Project URL 和 Publishable Key（旧版 anon public key 也支持）。
2. 用记事本打开 config.js，替换两个占位字符串；不要使用 secret、service_role 或数据库密码。
3. 解压 ZIP 后，将 index.html、app.js、config.js、toolbox.html、README.md 五个文件直接上传到 GitHub 仓库 main 分支根目录（不要放进子文件夹）。
4. Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save。
5. 等待部署完成，访问 Pages 提供的网址，使用已经在 Supabase Authentication 创建且在 profiles 表中启用的账号登录。

## 准备和安全
- 依赖之前已经运行成功的五张数据表、RLS 规则、claim_task 和 update_task_status RPC；无需重复运行建表脚本。
- 建议在 Supabase Auth 的配置中关闭公开注册（Allow new users to sign up）；通过管理后台手动创建 Auth 用户，然后在此网站成员管理中添加其 UID。禁止把数据库密码、secret key 或 service_role key 写入网页。
- 管理员、组员权限由既有数据库规则强制执行；网页按钮不是安全边界。
- 数据刷新：每次操作后、切回页面时和前台每 30 秒同步一次。非即时推送。
- 交稿在 QQ 群完成，网页只保存任务和状态，不上传文件。
- 截止时间使用北京时间；一个任务一个负责人。多人工作用多个分段任务。
- 发给成员前，使用管理员和两个普通成员账号检查：非成员不可查看任务；普通成员不能发布任务；两个成员同时认领只有一个成功；普通成员不能修改他人任务；交稿后只有管理审核；停用成员不能访问；在国内网络试用 GitHub Pages、Supabase 及 jsDelivr 的实际连接。
- 免费服务可能暂停或变更，定期备份数据库。

## 当前版本范围
包含任务大厅、我的任务、物料进度、公告、管理后台、字幕工具箱。账号创建仍在 Supabase 完成，管理后台支持关联已有 UID 和修改岗位权限。没有邮件自动通知、文件上传或 AI 打轴。
