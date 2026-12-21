# 《GitHub》使用教程 · 第8集《实战：发布一款软件全流程》中英文对照解释文档

**Episode 8: Hands-On: Releasing Software End to End** · 本集时长约 08:14（横屏/竖屏同旁白）

本集视频文件：
- 横屏版：`github-mg-ep08-横屏.mp4`（1280×720）
- 竖屏版：`github-mg-ep08-竖屏.mp4`（720×1280）

说明：下表与 MG 视频同步，时间点为该按钮在视频中开始讲解的位置（横竖双版时间一致）。
Note: This table is synced with the MG video; timestamps mark where each button is explained.

| 时间 Time | 按钮英文原文 Button | 中文名称 Chinese | 作用说明 What it does | 操作步骤 Steps |
|---|---|---|---|---|
| **00:14–00:55** | **Overview: Releasing Software in Nine Steps** | **实战导览：九步发布一款软件** | 本节讲解 | — |
| 00:14 | New repository | 新建仓库 | 创建存放软件源码的仓库 / Creates the repository that holds your source code | 点右上角加号选 New repository / Click the plus icon and choose New repository |
| 00:14 | Actions | 自动构建 | 云端自动打包软件的地方 / Where the software is built in the cloud | 点仓库顶部 Actions 页签 / Click the Actions tab on the repo header |
| 00:14 | Releases | 发布版本 | 正式发布安装包供用户下载 / Publishes installers for users to download | 点仓库右侧 Releases 入口 / Click the Releases entry on the repo side |
| **00:55–01:34** | **Step 1: Create the Repository** | **第一步：新建仓库** | 本节讲解 | — |
| 00:55 | New repository | 新建仓库 | 打开新建仓库表单 / Opens the new repository form | 点右上角加号选 New repository / Click the plus icon and choose New repository |
| 00:55 | Repository name | 仓库名 | 填写仓库名字，如 xiazhang-pro / Type the repo name, e.g. xiazhang-pro | 在表单里填仓库名 / Fill in the repository name field |
| 00:55 | Public | 公开 | 让用户能打开仓库和下载页 / Lets users open the repo and download page | 可见性选 Public 单选按钮 / Select the Public radio option |
| 00:55 | Create repository | 创建仓库 | 确认创建并进入仓库主页 / Creates the repo and opens its home page | 填好后点绿色 Create repository / Click the green Create repository button |
| **01:34–02:14** | **Step 2: Upload the Source and Commit** | **第二步：上传源码并提交** | 本节讲解 | — |
| 01:34 | Add file | 添加文件 | 打开添加文件菜单 / Opens the add-file menu | 在仓库主页点 Add file / Click Add file on the repo home page |
| 01:34 | Upload files | 上传文件 | 打开网页上传页面 / Opens the web upload page | 在菜单里选 Upload files / Choose Upload files in the menu |
| 01:34 | Choose your files | 选择文件 | 从电脑里挑选要上传的文件 / Picks files from your computer to upload | 点上传区中间的选择文件链接 / Click the choose-files link in the upload area |
| 01:34 | Commit changes | 提交更改 | 确认上传并写入提交记录 / Confirms the upload and records the commit | 填好说明后点绿色 Commit changes / Click the green Commit changes button |
| **02:14–02:56** | **Step 3: Watch the Build List** | **第三步：看构建列表** | 本节讲解 | — |
| 02:14 | Actions | 自动构建页签 | 查看全部构建运行记录 / Shows all build runs | 点仓库顶部 Actions 页签 / Click the Actions tab on the repo header |
| 02:14 | Workflow runs | 工作流运行列表 | 每次提交触发的一次构建记录 / One build record per triggering commit | 在 Actions 页左侧选工作流查看列表 / Pick a workflow on the left to see its runs |
| 02:14 | .github/workflows | 构建配置目录 | 存放自动构建脚本的目录 / Folder holding the build scripts | 在仓库文件列表里确认该目录存在 / Confirm this folder exists in the file list |
| **02:56–03:36** | **Run Details: Every Step Green** | **构建详情：步骤全部变绿** | 本节讲解 | — |
| 02:56 | Steps | 构建步骤 | 构建的每个阶段与状态 / Each build stage and its status | 在运行详情页右侧逐行查看 / Read the steps on the right of the run page |
| 02:56 | Logs | 构建日志 | 每一步的详细输出与报错 / Detailed output and errors for each step | 点开变红的步骤查看日志 / Open the red step to read its log |
| 02:56 | Artifacts | 构建产物 | 构建生成的安装包等文件 / Files produced by the build, like installers | 在运行详情页底部查看产物区 / Check the artifacts area at the bottom of the run page |
| **03:36–04:11** | **Step 4: Fix Permissions When a Build Fails** | **第四步：构建失败先修权限** | 本节讲解 | — |
| 03:36 | Settings | 设置 | 进入仓库设置页 / Opens repository settings | 点仓库顶部 Settings 页签 / Click the Settings tab on the repo header |
| 03:36 | Workflow permissions | 工作流权限 | 构建机器人的读写权限设置 / Read/write permission for build bots | 在 Actions 设置页找到这一节 / Find this section on the Actions settings page |
| 03:36 | Read and write permissions | 读写权限 | 允许构建发布产物到仓库 / Allows builds to publish artifacts to the repo | 选中第二项 Read and write permissions / Select the second option, Read and write permissions |
| 03:36 | Save | 保存 | 保存权限修改 / Saves the permission change | 选好后点 Save / Click Save after selecting |
| **04:11–04:51** | **Re-Run Until the Build Is Green** | **重新运行：让构建全绿** | 本节讲解 | — |
| 04:11 | Re-run all jobs | 重新运行全部任务 | 把全部构建步骤重跑一遍 / Runs all build steps again | 在运行详情页右上角点 Re-run all jobs / Click Re-run all jobs at the top right of the run page |
| 04:11 | Re-run failed jobs | 只重跑失败任务 | 只重跑失败的那部分，省时间 / Re-runs only the failed parts to save time | 点 Re-run 下拉里选 Re-run failed jobs / Open the Re-run menu and choose Re-run failed jobs |
| **04:51–05:31** | **Step 5: Draft a Release and Tag It** | **第五步：新建 Release 打标签** | 本节讲解 | — |
| 04:51 | Draft a new release | 新建发布草稿 | 打开新建 Release 的编辑页 / Opens the new release editor | 在 Releases 列表页点 Draft a new release / Click Draft a new release on the releases page |
| 04:51 | Choose a tag | 选择标签 | 为这次发布选定或新建版本号 / Picks or creates the version tag | 点下拉框输入 v0.3.2 新建标签 / Open the dropdown and type v0.3.2 to create the tag |
| 04:51 | Release title | 发布标题 | 写清软件名和版本号 / States the software name and version | 在标题框填夏种财务专业版 v0.3.2 / Fill in the title with the name and version |
| **05:31–06:11** | **Attach Binaries and Publish** | **传附件并正式发布** | 本节讲解 | — |
| 05:31 | Attach binaries | 添加附件 | 上传安装包等发布文件 / Uploads installers and release files | 把文件拖进 Attach binaries 区域 / Drag files into the Attach binaries area |
| 05:31 | Publish release | 发布 | 正式发布这一版供用户下载 / Officially publishes this version for download | 检查无误后点绿色 Publish release / Click the green Publish release button |
| 05:31 | Save draft | 保存草稿 | 先存草稿稍后再发布 / Saves a draft to publish later | 没准备好时点 Save draft / Click Save draft when not ready yet |
| **06:11–06:53** | **Step 6: Verify the Download Works** | **第六步：验证下载没问题** | 本节讲解 | — |
| 06:11 | Assets | 附件区 | 列出本版全部可下载文件 / Lists every downloadable file of this release | 在发布详情页展开 Assets 区域 / Expand the Assets section on the release page |
| 06:11 | Setup.exe | 安装包 | 用户双击安装的向导程序 / The setup wizard users double-click to install | 点 Assets 第一行的 Setup.exe 下载验证 / Click Setup.exe in the first Assets row to verify |
| **06:53–07:33** | **Steps 7-8: Share the Link and Update** | **第七八步：发链接与更新版本** | 本节讲解 | — |
| 06:53 | releases/download | 下载地址 | 直达安装包的下载链接格式 / Direct download link format for installers | 复制发布页 Assets 文件的链接发给用户 / Copy the Assets file link and send it to users |
| 06:53 | Commit | 提交记录 | 每次代码更新留下的记录 / A record left by every code update | 在提交列表查看每次更新内容 / Review each update in the commit list |
| 06:53 | Tag | 版本标签 | 给每次发布钉版本号 / Pins a version number to each release | 新版本时标签加一位如 v0.3.3 / Bump the tag for each version, e.g. v0.3.3 |
| **07:33–08:14** | **Full-Flow Checklist Review** | **全流程清单回顾** | 本节讲解 | — |
| 07:33 | Create repository | 创建仓库 | 全流程的起点 / The starting point of the whole flow | 新建仓库时点 Create repository / Click Create repository when creating the repo |
| 07:33 | Commit changes | 提交更改 | 把源码提交进仓库 / Commits the source into the repository | 上传文件后点 Commit changes / Click Commit changes after uploading |
| 07:33 | Publish release | 发布 | 把安装包正式发布出去 / Officially publishes the installer | 传好附件后点 Publish release / Click Publish release after attaching files |
| 07:33 | releases/download | 下载地址 | 发给用户的直达下载链接 / The direct download link for users | 复制链接连同版本号发给用户 / Send the link with the version number to users |

## 本集旁白全文（中英对照）Narration Transcript

### 00:14 实战导览：九步发布一款软件 · Overview: Releasing Software in Nine Steps

- 大家好，这一集是实战集，我们用韩晓寒的夏种财务专业版 v0.3.2 当例子，把一款软件从建仓库到发下载链接的完整流程走一遍。
  - Hello everyone. This is the hands-on episode: using Han Xiaohan's Xiazhong Finance Pro v0.3.2 as the example, we walk a piece of software from creating a repository all the way to sending the download link.
- 全流程一共九步：新建仓库、上传源码、看构建、修权限、发布 Release、验证下载、发链接、更新版本，最后再清单回顾一遍。
  - The full flow has nine steps: create the repository, upload the source, watch the build, fix permissions, publish the Release, verify the download, share the link, update the version, and review the checklist.
- 前面七集讲的按钮这一集全部串起来用，跟着屏幕一步一步点，你就能把自己的软件也发布到 GitHub 上供所有人下载。
  - Every button from the previous seven episodes gets used together here. Follow the screen step by step, and you can publish your own software on GitHub for others to download.
- 每一步我都会说清做什么、点哪里、填什么、看到什么算成功、出错了怎么办，红色框选和箭头指到哪一个位置，你就点到哪一个位置。
  - At each step I will spell out what to do, where to click, what to fill in, what success looks like, and what to do on errors. Wherever the red box and arrow point, that is where you click.

### 00:55 第一步：新建仓库 · Step 1: Create the Repository

- 第一步新建仓库：点右上角加号选 New repository，在 Repository name 里填 xiazhang-pro，这就是仓库名。
  - Step one, create the repository: click the plus icon at the top right, choose New repository, and type xiazhang-pro as the Repository name. That is the repo name for Xiazhong Finance Pro.
- 可见性选 Public 公开，这样用户才能顺利打开下载页；下面的初始化选项全部保持默认，看红色框选的 Create repository 按钮点下去。
  - Choose Public visibility so users can open the download page, leave the initialization options at their defaults, and click the Create repository button marked by the red box.
- 创建成功的标志是页面跳到仓库主页，顶部能看到仓库名和 Public 徽章，中间提示你上传文件或者用命令行推送第一份代码。
  - Success looks like this: the page jumps to the repository home, the repo name and Public badge show at the top, and the middle prompts you to upload files or push code from the command line.
- 如果提示仓库名已存在，说明这个名字被你自己或别人用过了，换一个新名字再创建，或者直接打开已有的同名仓库继续下一步操作。
  - If it says the name already exists, you or someone else has taken it. Pick a different name, or simply open the existing repository with that name and continue to the next step.

### 01:34 第二步：上传源码并提交 · Step 2: Upload the Source and Commit

- 第二步上传源码：在仓库主页点 Add file，再选 Upload files，把夏种财务的源码文件夹整个拖进上传区，或者点选择文件逐个添加进去。
  - Step two, upload the source: on the repo home page click Add file, choose Upload files, and drag the whole Xiazhong Finance source folder into the upload area, or pick files one by one.
- 文件选好后往下填提交说明，Commit changes 上面的输入框写清这次改了什么，比如写上发布 v0.3.2 安装包，方便以后查记录。
  - After choosing the files, scroll down and write a commit message in the box above Commit changes, for example noting the v0.3.2 installer release, so the history stays easy to trace later.
- 看箭头指的绿色 Commit changes 按钮点下去，页面跳回文件列表，能看到刚上传的文件和最新提交记录，这就说明上传成功了。
  - Follow the arrow to the green Commit changes button and click it. The page returns to the file list showing your uploaded files and the latest commit: the upload succeeded.
- 如果上传中途断了，不要重复点提交，先刷新页面看文件在不在列表里，在就说明已经传上去了，不在就重新拖一遍再提交。
  - If the upload breaks midway, do not click commit again blindly. Refresh the page and check the file list: if the files are there, the upload went through; if not, drag them in once more.

### 02:14 第三步：看构建列表 · Step 3: Watch the Build List

- 第三步看构建：代码一提交，Actions 就自动开始打包，点仓库顶部的 Actions 页签，列表里最新一行就是刚刚触发的这次构建运行。
  - Step three, watch the build: as soon as code is committed, Actions starts packaging automatically. Click the Actions tab at the top; the newest row in the list is the run you just triggered.
- 看红色框选这一行，左边绿色对勾说明构建成功，红色叉号说明失败，黄色圆圈说明还在跑，放大特写能看清每次的提交说明和触发时间。
  - Look at the row in the red box: a green check on the left means success, a red cross means failure, and a yellow circle means it is still running. The magnified inset shows each commit message clearly.
- 夏种财务的构建要在云端编译服务端和客户端，再打成 Setup.exe 安装包，一般几分钟就能跑完，耐心等它从黄色变成绿色。
  - The Xiazhong Finance build compiles the server and the client in the cloud, then packages them into the Setup.exe installer. It usually takes a few minutes; wait patiently for yellow to turn green.
- 如果 Actions 页签里什么都没有，先确认仓库里有 .github/workflows 构建配置文件，没有这个文件，GitHub 就不会自动构建。
  - If the Actions tab is empty, first confirm the repository contains a build configuration under .github/workflows. Without that file, GitHub will not build anything automatically.

### 02:56 构建详情：步骤全部变绿 · Run Details: Every Step Green

- 点开任意一次运行进入详情页，右边是步骤列表，看红色框选的整块区域，每一步前面都有状态图标，放大特写能逐行看清每一步。
  - Open any run to enter its detail page. The steps list sits on the right; the red box covers the whole block, and each step carries a status icon that the magnified inset shows line by line.
- 成功的标志是每一步都是绿色对勾：拉取代码、安装环境、编译服务端、编译客户端、打包安装包、生成产物，任何一步都不能红。
  - Success means every step shows a green check: checkout, environment setup, server build, client build, packaging the installer, and producing artifacts. Not a single step may be red.
- 哪一步变红就点开哪一步看日志，日志最后几行通常写着失败原因，先读懂报错的意思再动手，不要盲目地反复点重新运行。
  - Whichever step turns red, open it and read the log. The last few lines usually state the failure reason; understand the error before acting instead of blindly re-running again and again.
- 如果所有步骤全绿，说明安装包已经在云端打好了，接下来要么直接发布 Release，要么先去修权限问题再回来发布。
  - If every step is green, the installer has been built in the cloud. Next you either publish the Release directly, or fix a permission problem first and then publish.

### 03:36 第四步：构建失败先修权限 · Step 4: Fix Permissions When a Build Fails

- 第四步修权限：如果构建在最后一步报 Resource not accessible by integration，说明构建机器人没有写产物的权限。
  - Step four, fix permissions: if the build fails at the last step with Resource not accessible by integration, the build bot lacks permission to write artifacts back into the repository.
- 这时进 Actions 权限页，选中 Read and write permissions，看红色框选这一项就是它。
  - Now open the Actions page under Settings, find Workflow permissions, and select Read and write permissions. The red box marks exactly that option.
- 选好后点 Save 保存，页面停留在读写选项上就是保存成功，这一步上一集讲过，今天在实战里再完整走一遍加深印象和记忆。
  - Click Save after selecting it; the page staying on the read-and-write option means the save worked. We covered this last episode, and today we walk it once more inside the real flow.
- 注意保存后不要立刻发布，先回 Actions 把失败的运行重新跑一遍，确认构建能把产物写进仓库之后，再继续发布 Release。
  - Note: do not publish right after saving. Go back to Actions and re-run the failed build first, confirm it can write artifacts into the repo, and only then continue to the Release.

### 04:11 重新运行：让构建全绿 · Re-Run Until the Build Is Green

- 权限改好后回到失败的那次运行详情页，看箭头指的右上角 Re-run all jobs 按钮，点它就能把全部步骤从头重新跑一遍。
  - With permissions fixed, return to the failed run's detail page. Follow the arrow to the Re-run all jobs button at the top right; clicking it runs every step again from the start.
- 重新运行不用重新上传代码，它会用同样的代码再构建一次，跑的过程中步骤逐个变绿，全部绿完就说明权限问题彻底解决了。
  - Re-running needs no new upload; it builds the same code once more. As it runs, the steps turn green one by one, and when all are green the permission problem is fully solved.
- 如果重新运行还是在同一步失败，点开那一步的日志看新报错，可能是代码本身的问题，这时改好代码提交新版本再触发构建。
  - If the re-run fails at the same step again, open that step's log and read the new error. It may be a code problem this time; fix the code, commit, and let a fresh build trigger.
- 构建全绿之后记下这次运行对应的提交，发布 Release 时标签要打在这次成功的提交上，保证用户下载的正是能正常运行的版本。
  - Once the build is fully green, note which commit this run belongs to. The Release tag must point at this successful commit so users download exactly the version that works.

### 04:51 第五步：新建 Release 打标签 · Step 5: Draft a Release and Tag It

- 第五步发布 Release：回仓库主页点右侧 Releases，或进发布列表点 Draft a new release，打开新建发布的编辑页面填写。
  - Step five, publish the Release: back on the repo home page, click Releases on the right side, or open the releases list and click Draft a new release to reach the release editor.
- 看红色框选的 Choose a tag 下拉框，输入 v0.3.2 新建一个标签，标题写夏种财务专业版 v0.3.2，说明里写清这版更新了什么。
  - Look at the Choose a tag dropdown in the red box: type v0.3.2 to create the tag, title it Xiazhong Finance Pro v0.3.2, and describe clearly what changed in this version.
- 标签的作用是给这次发布钉一个版本号，以后用户报告问题时只要报出版本号，你就能立刻对上是哪一次构建、哪一份代码。
  - The tag pins a version number to this release. Later, when a user reports a problem with a version number, you can immediately match it to the exact build and code snapshot.
- 如果下拉框里已经有 v0.3.2，说明这个标签已经用过了，换一个新版本号，比如 v0.3.3，不要把新包挂到旧标签下面。
  - If v0.3.2 already exists in the dropdown, that tag has been used. Move to a new version number such as v0.3.3 instead of attaching a new package under an old tag.

### 05:31 传附件并正式发布 · Attach Binaries and Publish

- 标签和说明填好后，把构建产物拖进 Attach binaries 附件区，夏种财务要传 Setup.exe 安装包和绿色版压缩包一共两个文件。
  - With the tag and notes filled in, drag the build artifacts into the Attach binaries area. Xiazhong Finance ships two files: the Setup.exe installer and the portable zip package.
- 文件传完后先检查附件列表里两个文件都在、大小正常，再点箭头指的绿色 Publish release 按钮，正式把这一版发布出去。
  - After uploading, check that both files appear in the attachment list with sensible sizes, then click the green Publish release button the arrow points to, officially releasing this version.
- 发布成功的标志是页面跳到发布详情页，顶部显示版本号和发布时间，Assets 附件区列着你刚传上去的两个安装文件。
  - Success looks like this: the page jumps to the release detail, the version number and publish time show at the top, and the Assets section lists the two installer files you just uploaded.
- 如果点发布时提示附件还在上传，就耐心等进度条走完再点，不要重复点击发布，重复发布会让用户分不清到底该下载哪一个。
  - If publishing complains that attachments are still uploading, wait for the progress bar to finish before clicking. Do not publish twice; duplicates leave users unsure which one to download.

### 06:11 第六步：验证下载没问题 · Step 6: Verify the Download Works

- 第六步验证下载：发布后先别急着发链接，自己点开 Assets 附件区，看红色框选的整块区域，确认 Setup.exe 就在列表第一行。
  - Step six, verify the download: after publishing, do not rush to share the link. Open the Assets section yourself, look at the whole red-boxed area, and confirm Setup.exe sits in the first row.
- 点一下 Setup.exe 真的下载到自己电脑上，看文件大小对不对，夏种财务 v0.3.2 的安装包大约七十五兆，大小差太多就说明传错了。
  - Click Setup.exe and actually download it to your own computer. Check the file size: the Xiazhong Finance v0.3.2 installer is about seventy-five megabytes; a wildly different size means the wrong file was uploaded.
- 下载完双击安装包走一遍安装向导，能装上、能打开、版本号显示 v0.3.2，这才算验证通过，可以放心地发给用户了。
  - After downloading, double-click the installer and walk through the setup wizard. If it installs, opens, and shows version v0.3.2, verification passes and you can share it with confidence.
- 如果附件区是空的或者文件点不开，就回发布编辑页检查附件有没有传成功，补传之后再重新发布，不要把坏链接发给用户。
  - If the Assets area is empty or a file will not open, go back to the release editor and check whether the upload truly succeeded. Re-upload and publish again; never send out a broken link.

### 06:53 第七八步：发链接与更新版本 · Steps 7-8: Share the Link and Update

- 第七步发链接：下载地址是 github.com 加仓库名再加 releases/download/v0.3.2/文件名，复制下来发给用户就行。
  - Step seven, share the link: the download address looks like github.com plus the repo name plus releases/download/v0.3.2/ and the file name. Copy it and send it to your users.
- 发链接时把版本号和安装说明一起写上，用户点开就能直接下载 Setup.exe，不用注册 GitHub 账号，也不用懂仓库结构。
  - Include the version number and brief install notes with the link. Users click and download Setup.exe directly, with no GitHub account needed and no repository knowledge required.
- 第八步更新版本：以后改了代码就重复上传提交，看红色框选的提交记录列表，每次更新都会在这里留下一条新记录，方便以后回查。
  - Step eight, update the version: whenever the code changes, repeat the upload and commit. Look at the commit list in the red box; every update leaves a new record there.
- 新版本发布时标签往后加一位，比如 v0.3.3，重复构建、修权限、发布这三步，旧版本还留着，用户随时能下回旧版。
  - For the new release, bump the tag by one, for example v0.3.3, and repeat the build, permission check, and publish steps. Old versions stay available, so users can always go back.

### 07:33 全流程清单回顾 · Full-Flow Checklist Review

- 最后把全流程清单完整回顾一遍：建仓库、传源码、看构建全绿、权限报错改读写、打标签 v0.3.2、传附件、最后点发布。
  - Finally, review the full checklist: create the repository, upload the source, watch the build turn green, fix permission errors with read and write, tag v0.3.2, attach the files, and publish.
- 发布之后三件事一件都不能省：自己下载验证一遍、复制 releases/download 链接发给用户、把版本号写进更新说明里。
  - After publishing, never skip three things: download and verify it yourself, copy the releases/download link to your users, and write the version number into the update notes.
- 以后每次更新就重复这套动作：改代码、提交、看构建、新标签、发 Release，版本号一位一位往后加，整个发布流程永远一样。
  - Every future update repeats the same routine: change the code, commit, watch the build, add a new tag, publish the Release. The version number ticks up one step at a time; the flow never changes.
- 《GitHub 使用教程》八集到这里就全部讲完了，跟着这套流程一步一步走，你的软件也能像夏种财务一样发到 GitHub 上供人下载。
  - That completes all eight episodes of the GitHub tutorial series. Follow this flow, and your software can be published on GitHub for download just like Xiazhong Finance.

---
作者：韩晓寒 · QQ：710013903 · 更多各类软件使用教程，欢迎联系作者。