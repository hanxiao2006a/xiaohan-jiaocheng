# 《GitHub》使用教程 · 第6集《Pages 网站发布》中英文对照解释文档

**Episode 6: Publishing with Pages** · 本集时长约 08:11（横屏/竖屏同旁白）

本集视频文件：
- 横屏版：`github-mg-ep06-横屏.mp4`（1280×720）
- 竖屏版：`github-mg-ep06-竖屏.mp4`（720×1280）

说明：下表与 MG 视频同步，时间点为该按钮在视频中开始讲解的位置（横竖双版时间一致）。
Note: This table is synced with the MG video; timestamps mark where each button is explained.

| 时间 Time | 按钮英文原文 Button | 中文名称 Chinese | 作用说明 What it does | 操作步骤 Steps |
|---|---|---|---|---|
| **00:14–00:55** | **What Is GitHub Pages** | **Pages 是什么** | 本节讲解 | — |
| 00:14 | Pages | 网站发布 | 把仓库网页文件托管成可访问网站的服务 / Hosts repository web files as an accessible website | 在仓库 Settings 左侧点 Pages 进入 / Open Settings and click Pages in the sidebar |
| 00:14 | index.html | 网站首页 | 网站默认打开的首页文件，名字必须准确 / The default homepage file; the name must be exact | 把首页文件命名为 index.html 放在发布目录 / Name the homepage index.html in the published folder |
| 00:14 | Visit site | 访问网站 | 打开已发布的网站确认效果 / Opens the published site to check the result | 发布成功后点 Visit site 预览 / After publishing, click Visit site to preview |
| **00:55–01:34** | **The Entry Is in Settings** | **入口在 Settings 里** | 本节讲解 | — |
| 00:55 | Settings | 仓库设置 | 管理仓库改名、权限、Pages 等设置的页面 / Manages repository renaming, permissions and Pages | 在仓库顶部标签栏最右侧点 Settings / Click Settings at the right end of the tab bar |
| 00:55 | Code | 代码标签 | 回到文件列表检查网页文件是否齐全 / Back to files to check your web files are ready | 发布前点 Code 确认有 index.html / Before publishing, click Code and confirm index.html exists |
| 00:55 | Actions | 自动构建 | 部署过程的运行记录也显示在这里 / Deployment runs also appear here | 发布后点 Actions 看部署进度 / After publishing, click Actions to watch deployment |
| **01:34–02:13** | **Finding Pages in the Sidebar** | **左侧栏逐项找 Pages** | 本节讲解 | — |
| 01:34 | General | 基本设置 | 仓库改名、默认分支、危险区等基本选项 / Basics such as renaming, default branch and the danger zone | 点 General 查看仓库基本设置 / Click General for basic repository settings |
| 01:34 | Access | 访问权限 | 管理谁能查看和修改这个仓库 / Manages who can view and change this repository | 点 Access 添加或移除协作者 / Click Access to add or remove collaborators |
| 01:34 | Actions | 构建设置 | 自动构建的开关和工作流权限 / Automation switches and workflow permissions | 点 Actions 调整构建权限 / Click Actions to adjust build permissions |
| 01:34 | Pages | 网站发布 | 设置网站发布来源和查看网址的页面 / Where you set the publishing source and see the address | 点 Pages 进入发布设置 / Click Pages to open publishing settings |
| 01:34 | Security | 安全设置 | 代码安全扫描和漏洞提醒相关设置 / Code security scanning and vulnerability alerts | 点 Security 查看安全选项 / Click Security for security options |
| **02:13–02:48** | **Choosing the Publishing Source** | **选择发布来源** | 本节讲解 | — |
| 02:13 | Build and deployment | 构建与部署 | 设置网站发布方式的区域 / The section that sets how the site is published | 在 Pages 页找到 Build and deployment 区域 / Find Build and deployment on the Pages page |
| 02:13 | Source | 发布来源 | 选择网站内容来自分支还是自定义流程 / Chooses whether content comes from a branch or a custom flow | 点 Source 下拉框进行选择 / Click the Source dropdown to choose |
| 02:13 | Deploy from a branch | 从分支发布 | 直接把某个分支的文件夹发布成网站 / Publishes a folder of a branch directly as the site | 在 Source 里选 Deploy from a branch / Select Deploy from a branch under Source |
| **02:48–03:27** | **Choosing the main Branch** | **选择分支 main** | 本节讲解 | — |
| 02:48 | Branch | 发布分支 | 指定从哪个分支取网页文件发布 / Specifies which branch provides the web files | 点 Branch 下拉框选 main / Click the Branch dropdown and choose main |
| 02:48 | main | 主分支 | 仓库的默认主线分支 / The repository's default mainline branch | 在分支列表里选 main / Select main in the branch list |
| 02:48 | None | 不发布 | 选 None 表示暂时关闭网站发布 / Choosing None turns publishing off | 想下线网站时把 Branch 选回 None / Select None to take the site offline |
| **03:27–04:09** | **Choosing the Root Folder** | **选择文件夹 / (root)** | 本节讲解 | — |
| 03:27 | / (root) | 根目录 | 把仓库最外层作为网站根目录发布 / Publishes the repository top level as the site root | 文件夹下拉框选 / (root) / Choose / (root) in the folder dropdown |
| 03:27 | /docs | docs 文件夹 | 把 docs 文件夹里的文件发布成网站 / Publishes files inside the docs folder as the site | 网页在 docs 里时选 /docs / Choose /docs when web files live in docs |
| 03:27 | Save | 保存 | 保存分支和文件夹设置并开始部署 / Saves branch and folder choices and starts deployment | 选好后点 Save 等待部署 / Click Save and wait for deployment |
| **04:09–04:47** | **Clicking Save to Deploy** | **点 Save 开始部署** | 本节讲解 | — |
| 04:09 | Save | 保存 | 保存发布设置并触发第一次部署 / Saves publishing settings and triggers the first deployment | 选好分支文件夹后点 Save / Choose branch and folder, then click Save |
| 04:09 | Branch | 发布分支 | 保存前最后确认分支选择无误 / Final check of the branch choice before saving | 点 Save 前看 Branch 是否为 main / Check Branch is main before saving |
| 04:09 | Folder | 发布文件夹 | 保存前最后确认文件夹层级正确 / Final check of the folder level before saving | 点 Save 前看文件夹是否为 / (root) / Check the folder is / (root) before saving |
| **04:47–05:28** | **Watching Deployment in Actions** | **在 Actions 看部署过程** | 本节讲解 | — |
| 04:47 | Actions | 自动构建 | 查看 pages 部署运行记录的入口 / Entry to view the Pages deployment run | 点顶部 Actions 看部署进度 / Click Actions to watch deployment progress |
| 04:47 | pages build and deployment | 网站部署运行 | GitHub 自动生成的网站构建部署任务 / The automatic site build and deployment job | 在列表里点这一行看每一步 / Click this row to see each step |
| 04:47 | Workflow runs | 运行记录列表 | 部署记录和普通构建排在同一列表 / Deployment runs share the list with normal builds | 按时间找最新一条部署记录 / Find the newest deployment run by time |
| **05:28–06:08** | **Your Site Is Live** | **网站上线与网址** | 本节讲解 | — |
| 05:28 | Your site is live | 网站已上线 | 横幅提示网站发布成功并给出网址 / Banner confirming the site is published with its address | 看到横幅即确认发布成功 / Seeing the banner confirms success |
| 05:28 | Visit site | 访问网站 | 在新窗口打开已发布的网站 / Opens the published site in a new window | 点 Visit site 预览网站效果 / Click Visit site to preview the site |
| 05:28 | Custom domain | 自定义域名 | 把自己的域名绑定到这个网站 / Binds your own domain name to this site | 在 Custom domain 填域名后保存 / Enter your domain under Custom domain and save |
| **06:08–06:51** | **Updating Your Site** | **更新网站内容** | 本节讲解 | — |
| 06:08 | index.html | 网站首页 | 网站默认打开的首页文件 / The default homepage file of the site | 点开 index.html 修改页面内容 / Open index.html to edit page content |
| 06:08 | Edit this file | 编辑文件 | 在网页编辑器里修改文件内容 / Edits the file in the web editor | 点铅笔图标进入编辑模式 / Click the pencil icon to enter edit mode |
| 06:08 | Commit changes | 提交修改 | 保存修改并触发自动重新部署 / Saves changes and triggers automatic redeployment | 改完点 Commit changes 提交 / Click Commit changes when done |
| 06:08 | Add file | 添加文件 | 上传新的图片或页面文件到仓库 / Uploads new images or page files to the repo | 点 Add file 上传新文件再提交 / Click Add file, upload, then commit |
| **06:51–07:34** | **When the Site Will Not Open** | **打不开怎么办** | 本节讲解 | — |
| 06:51 | 404 | 页面未找到 | 网址能打开但找不到对应文件的提示 / The address works but the file was not found | 先等几分钟刷新，再查文件名和路径 / Wait and refresh, then check name and path |
| 06:51 | index.html | 网站首页 | 必须全小写命名的首页文件 / The homepage file, lowercase only | 确认首页文件名为 index.html / Confirm the homepage is named index.html |
| 06:51 | Pages | 发布设置 | 回设置页核对分支与文件夹选择 / Recheck branch and folder in settings | 进 Settings 的 Pages 核对两项选择 / Open Settings, Pages, and verify both choices |
| **07:34–08:10** | **Episode Summary** | **本集小结** | 本节讲解 | — |
| 07:34 | Pages | 网站发布 | 回到发布设置查看网址和状态 / Back to publishing settings for address and status | 进 Settings 的 Pages 查看横幅 / Open Settings, Pages, to see the banner |
| 07:34 | Visit site | 访问网站 | 打开网站确认最新内容已生效 / Opens the site to confirm the latest content | 更新后点 Visit site 检查效果 / After updating, click Visit site to check |
| 07:34 | Actions | 自动构建 | 查看每次部署的运行结果 / Shows the result of every deployment run | 点 Actions 确认部署是对勾 / Click Actions to confirm the green check |

## 本集旁白全文（中英对照）Narration Transcript

### 00:14 Pages 是什么 · What Is GitHub Pages

- 这一集我们讲 GitHub Pages，它是 GitHub 提供的免费静态网站托管服务，把仓库里的网页文件发布出去，全世界都能打开访问。
  - This episode covers GitHub Pages, GitHub's free static website hosting: publish the web files in your repository and anyone in the world can open them.
- 静态网站就是由 HTML、CSS 和图片组成的页面，不需要数据库和服务器程序，个人主页、项目说明页、教程站点都适合用它。
  - A static site is made of HTML, CSS and images, with no database or server program needed; homepages, project pages and tutorial sites all fit it well.
- 发布成功后你会得到一个固定网址，格式是用户名点 github 点 io 斜杠仓库名，把网址发给别人，对方点开就能看你的网站。
  - Once published you get a fixed address in the form username.github.io/repository; send that link to anyone and they can open your site right away.
- 这一集我们依次走入口、选择发布来源、保存生效、看部署过程、拿到网址，最后讲更新网站的方法和打不开时的排查顺序。
  - We will walk through the entry point, choosing the publishing source, saving, watching the deployment, getting your address, then updating and troubleshooting.

### 00:55 入口在 Settings 里 · The Entry Is in Settings

- 发布网站的入口不在代码页，而在设置里，先进入你要发布网站的仓库，看红色框选的顶部标签栏最右边的 Settings 并点它。
  - The publishing entry lives in settings, not on the code page: open the repository you want to publish and click Settings, boxed at the right of the tab bar.
- 箭头指的 Settings 是仓库级设置，改名、权限、分支保护这些管理功能都在这里，Pages 的开关也藏在这个设置页的左侧栏里。
  - The Settings the arrow points to holds repository-level controls such as renaming, permissions and branch protection, and the Pages switch hides in its left sidebar.
- 放大特写里确认自己进的是仓库的 Settings，不是右上角头像里的个人 Settings，进错了页面是找不到 Pages 选项的。
  - In the magnified inset, confirm you opened the repository Settings, not the personal Settings under your avatar; the wrong page has no Pages option.
- 如果你看不到 Settings 标签，说明你对这个仓库没有管理员权限，Pages 只能由仓库所有者或管理员开启，先确认账号身份。
  - If you cannot see the Settings tab, you lack admin rights on this repository; only owners and admins can enable Pages, so check your account first.

### 01:34 左侧栏逐项找 Pages · Finding Pages in the Sidebar

- 进入 Settings 后看左侧栏，我们从上往下逐项带过，General 是基本设置，Access 管谁能访问这个仓库，Branches 管分支规则。
  - In Settings, walk the left sidebar top to bottom: General holds basic settings, Access controls who can reach the repo, and Branches manages branch rules.
- 再往下 Tags 管版本标签，Actions 管自动构建的权限，Webhooks 管事件通知，然后红色框选的这一项就是我们要找的 Pages。
  - Further down, Tags manages version tags, Actions controls automation permissions, Webhooks handles event notifications, and then the boxed item is Pages.
- 箭头指的 Pages 位置在 Webhooks 下方、Security 上方，放大特写里把这几项对照着看，点 Pages 就进入网站发布设置页。
  - The arrow points to Pages, between Webhooks above and Security below; compare them in the magnified inset, then click Pages to open the publishing settings.
- 如果左侧栏里没有 Pages 这一项，先确认仓库不是空的、账号有管理员权限，刷新页面后再看，多数情况是权限或进错仓库。
  - If Pages is missing from the sidebar, confirm the repo is not empty and your account is an admin, then refresh; usually it is a permission or wrong-repo issue.

### 02:13 选择发布来源 · Choosing the Publishing Source

- 进 Pages 设置页先找 Build and deployment 区域，看红色框选的 Source 下拉框，它决定网站从哪里发布。
  - On the Pages settings page, find the Build and deployment section and look at the boxed Source dropdown; it decides where the site is published from.
- 箭头指的下拉框里选 Deploy from a branch，意思是直接从分支发布，选好之后下面才会出现选分支和选文件夹的选项。
  - In the dropdown the arrow points to, choose Deploy from a branch; only after that do the branch and folder selectors appear below.
- 放大特写里注意另一个选项 GitHub Actions 是给高级用户自定义部署流程用的，普通静态网站用从分支发布就足够了。
  - In the magnified inset, note the other option, GitHub Actions, is for custom deployment flows; a plain static site only needs Deploy from a branch.
- 如果下拉框里没有 Deploy from a branch，先确认仓库里已经有提交记录，空仓库没有分支可选，先上传一个文件再回来。
  - If Deploy from a branch is missing, make sure the repository has at least one commit; an empty repo has no branch to pick, so upload a file first.

### 02:48 选择分支 main · Choosing the main Branch

- 选好来源后看 Branch 这一项，红色框选的是分支下拉框，箭头指的位置要选 main，也就是发布主分支上的网页文件。
  - After choosing the source, look at Branch: the boxed dropdown the arrow points to should be set to main, publishing the web files on the main branch.
- 分支的意思是代码的一条线，main 是默认主线，你平时提交网页文件到哪个分支，这里就选哪个分支，两边必须对上。
  - A branch is one line of your code and main is the default; whichever branch you normally commit web files to is the one to select here, they must match.
- 放大特写里点开下拉框能看到全部支线列表，选错分支会出现网站内容是旧的或干脆空白，因为那个分支上可能没有网页文件。
  - Open the dropdown in the magnified inset to see all branches; picking the wrong one yields stale or blank pages because that branch may hold no web files.
- 如果下拉框里找不到 main，先回 Code 页面看分支按钮显示的是什么名字，老仓库的默认分支可能叫 master，就选实际存在的那个。
  - If main is not listed, check the branch button on the Code page; older repos may call the default branch master, so pick the one that actually exists.

### 03:27 选择文件夹 / (root) · Choosing the Root Folder

- 分支右边紧挨着的是文件夹下拉框，看红色框选的位置，箭头指的这一项选 / (root)，意思是把仓库根目录当作网站根目录发布。
  - Right beside the branch is the folder dropdown: the boxed item the arrow points to should be / (root), publishing the repository root as the site root.
- 选 / (root) 时，index.html 必须放在仓库最外层；网页文件都在 docs 文件夹里，就选 /docs，网站会从那个文件夹取文件。
  - With / (root), index.html must sit at the top level; if your web files live in a docs folder, choose /docs so the site serves files from there.
- 放大特写里把分支、文件夹和右边的 Save 按钮连起来看，三者是一组，选完分支和文件夹，还要点 Save 保存才会真正生效。
  - In the magnified inset, see branch, folder and the Save button as one group: after choosing branch and folder you must still click Save for it to take effect.
- 如果保存后网站是空白或 404，先回来核对文件夹选得对不对，index.html 实际在哪一层，这里就选哪一层，差一层就找不到首页。
  - If the site is blank or shows 404 after saving, recheck the folder: pick the level where index.html actually lives, one level off and the homepage is not found.

### 04:09 点 Save 开始部署 · Clicking Save to Deploy

- 分支和文件夹都选好后，看红色框选的 Save 按钮，箭头指的位置就是它，点下去设置才保存，GitHub 随即开始部署你的网站。
  - With branch and folder chosen, look at the boxed Save button the arrow points to; clicking it saves the settings and GitHub starts deploying your site.
- 点完 Save 页面会刷新，Build and deployment 区域下方出现正在部署的提示，这时不要反复改设置，等它部署完再看结果。
  - After Save the page refreshes and a deploying notice appears under Build and deployment; do not keep changing settings, wait for deployment to finish.
- 放大特写里确认 Save 按钮在分支和文件夹右侧，点它之前再扫一眼两个下拉框，分支是 main、文件夹是 / (root) 就没有错。
  - In the magnified inset, confirm Save sits right of the two dropdowns, and glance once more before clicking: branch main and folder / (root) is correct.
- 如果点了 Save 却报错，先看报错原文是分支不存在还是权限问题，回到前面几步逐项核对，改对后再点一次 Save 即可。
  - If Save reports an error, read whether it is a missing branch or a permission issue, recheck the earlier steps, fix it, and click Save again.

### 04:47 在 Actions 看部署过程 · Watching Deployment in Actions

- 点了 Save 后部署要一两分钟，这时点 Actions 标签，能看到名为 pages build and deployment 的运行在后台工作。
  - Deployment takes a minute or two after Save; click the Actions tab and you will see a run named pages build and deployment doing the work in the background.
- 看红色框选的这一行，箭头指在行首的图标上，黄点表示正在部署，变成绿色对勾就说明部署成功，网站已经可以访问了，打开网址就能确认。
  - Look at the boxed row: the arrow points to its leading icon, where a yellow dot means deploying and a green check means the site is live and reachable.
- 放大特写里点开这一行能看部署的每一步，卡在哪一步、哪一步报错都写得清清楚楚，和上一集讲的查日志方法是同一套，照着做就行。
  - Open the row in the magnified inset to see every deployment step; where it stalls or errors is spelled out, using the same log-reading method as last episode.
- 如果这条运行是红色叉号，先点进去看日志报错，常见的是首页文件缺失或路径不对，改好文件重新提交后会自动再部署一次。
  - If the run shows a red cross, open its log first; a missing homepage or wrong path is common, and fixing the file and pushing again redeploys automatically.

### 05:28 网站上线与网址 · Your Site Is Live

- 部署成功后回到 Pages 设置页，看红色框选的这一条横幅，写着 Your site is live，意思是你的网站已经上线，后面跟着完整网址。
  - After a successful deployment, return to the Pages settings and look at the boxed banner: Your site is live means your site is online, followed by its full address.
- 网址格式固定是用户名点 github 点 io 斜杠仓库名，箭头指的位置就是网址，点旁边的 Visit site 就能在新窗口打开你的网站。
  - The address always follows username.github.io/repository; the arrow points to it, and Visit site beside it opens your website in a new window.
- 放大特写里把横幅和网址看清楚，看到这条横幅就是发布成功的标志，把网址复制下来发给别人，对方不用登录就能直接访问。
  - Read the banner and address closely in the magnified inset: this banner is the sign of success, and anyone can open the copied link without logging in.
- 如果横幅迟迟不出现，先去 Actions 看部署运行是不是成功，再等两三分钟刷新页面，刚部署完时网址生效需要一点时间。
  - If the banner does not appear, check the deployment run in Actions first, then wait two or three minutes and refresh; a fresh address needs a little time.

### 06:08 更新网站内容 · Updating Your Site

- 网站更新不用再进设置页，看红色框选的文件列表，箭头指的区域里找到 index.html，点开它修改内容，提交后网站会自动重新部署。
  - Updating needs no settings page: in the boxed file list, find index.html in the area the arrow points to, edit it, and committing redeploys the site automatically.
- 具体做法是点开 index.html，点铅笔图标进入编辑，改好文字或图片引用后点 Commit changes 提交，剩下交给 GitHub。
  - Open index.html, click the pencil icon to edit, change text or image references, then click Commit changes and let GitHub handle the rest.
- 放大特写里注意文件列表中 index.html 的位置，它必须在你选定的发布文件夹里，文件放错层级，网站打开就会是空白或 404。
  - In the magnified inset, note where index.html sits in the list: it must be inside your chosen publishing folder, or the site opens blank or as 404.
- 提交后等一两分钟再刷新网站，如果看到的还是旧内容，先确认 Actions 里的部署运行已成功，再用强制刷新绕过浏览器缓存。
  - Wait a minute or two after committing, then refresh; if content still looks old, confirm the deployment run succeeded, then hard-refresh to bypass the browser cache.

### 06:51 打不开怎么办 · When the Site Will Not Open

- 网站打不开出现 404 时先别慌，第一步是等几分钟再刷新，刚部署完或刚改完内容时，全球节点同步需要一点时间，这很常见。
  - If the site shows 404, do not panic: first wait a few minutes and refresh, because freshly deployed content needs time to sync worldwide, which is normal.
- 第二步检查文件名，首页必须叫 index.html，写成 Index.html 或 index.htm 都不行，服务器只认全小写的这个名字。
  - Second, check the file name: the homepage must be index.html in all lowercase; Index.html or index.htm will not be recognised by the server.
- 第三步核对路径大小写，页面里引用的图片和链接写的是大写还是小写，要和仓库里的实际文件名一字不差，差一个字母就找不到。
  - Third, verify path case: image and link references in your pages must match the actual file names letter for letter, one wrong case and the file is not found.
- 三步都查过还不行，就回 Pages 设置页核对分支和文件夹，再去 Actions 看部署日志的报错原文，按原文提示改好重新提交。
  - If all three checks pass and it still fails, recheck branch and folder in Pages settings, then read the deployment log in Actions and fix what it says.

### 07:34 本集小结 · Episode Summary

- 完整流程是进 Settings 左侧点 Pages，在 Build and deployment 里选从分支发布，分支 main、文件夹根目录。
  - The full flow: open the repository Settings, click Pages in the sidebar, choose Deploy from a branch under Build and deployment, with branch main and folder root.
- 点 Save 后到 Actions 看部署运行，变绿色对勾后回 Pages 页，Your site is live 横幅就是成功标志。
  - After Save, watch the pages build and deployment run in Actions; when it turns green, return to Pages and the Your site is live banner confirms success.
- 以后更新网站只要改 index.html 并提交，GitHub 会自动重新部署；打不开时按等几分钟、查文件名、查大小写的顺序排查。
  - From now on, just edit index.html and commit; GitHub redeploys automatically. If the site will not open, check in order: wait, file name, then letter case.
- 到这里你已经会用 Actions 自动构建、用 Pages 发布网站了，下一集我们继续讲仓库协作与权限管理，敬请期待。
  - You can now build automatically with Actions and publish sites with Pages; next episode covers collaboration and permission management. See you there.

---
作者：韩晓寒 · QQ：710013903 · 更多各类软件使用教程，欢迎联系作者。