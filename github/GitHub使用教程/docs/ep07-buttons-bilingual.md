# 《GitHub》使用教程 · 第7集《仓库设置与权限》中英文对照解释文档

**Episode 7: Settings & Permissions** · 本集时长约 07:58（横屏/竖屏同旁白）

本集视频文件：
- 横屏版：`github-mg-ep07-横屏.mp4`（1280×720）
- 竖屏版：`github-mg-ep07-竖屏.mp4`（720×1280）

说明：下表与 MG 视频同步，时间点为该按钮在视频中开始讲解的位置（横竖双版时间一致）。
Note: This table is synced with the MG video; timestamps mark where each button is explained.

| 时间 Time | 按钮英文原文 Button | 中文名称 Chinese | 作用说明 What it does | 操作步骤 Steps |
|---|---|---|---|---|
| **00:14–00:54** | **Overview: What Settings Control** | **本集导览：设置页管什么** | 本节讲解 | — |
| 00:14 | Settings | 设置页签 | 仓库设置的总入口，改名、权限、删除都在这里 / The main entry to all repository settings | 打开仓库，点顶部最右侧的 Settings 页签 / Open the repo and click the Settings tab at the far right |
| 00:14 | General | 通用设置 | 管仓库名、默认分支和危险区 / Controls the repo name, default branch, and Danger Zone | 进入 Settings 后默认打开的就是 General 页 / The General page opens by default inside Settings |
| 00:14 | Danger Zone | 危险区 | 改可见性和删除仓库的高危操作区 / High-risk area for visibility changes and deletion | 在 General 页最底下找到红色边框区域 / Scroll to the red-bordered area at the bottom of General |
| 00:14 | Access | 访问管理 | 管谁能进仓库、进来能做什么 / Controls who can enter the repo and what they can do | 点 Settings 左侧边栏的 Access / Click Access in the Settings sidebar |
| **00:54–01:34** | **Finding the Settings Entry** | **找到 Settings 设置入口** | 本节讲解 | — |
| 00:54 | Settings | 设置 | 进入仓库设置页，管理改名、权限与危险区 / Opens repository settings for renaming, permissions, and the Danger Zone | 点仓库顶部最右侧的 Settings 页签 / Click the Settings tab at the far right of the repo header |
| 00:54 | Code | 代码页签 | 回到仓库文件列表的默认页签 / Returns to the repository file list | 点顶部最左边的 Code 页签 / Click the Code tab at the far left |
| 00:54 | Owner | 所有者 | 仓库主人，拥有全部管理权限 / The repository owner with full admin rights | 在 Access 页列表里确认自己的 Owner 标记 / Check your Owner badge in the Access list |
| **01:34–02:13** | **Sidebar Top: General to Tags** | **侧边栏上半：General 到 Tags** | 本节讲解 | — |
| 01:34 | General | 通用设置 | 管仓库名、默认分支和危险区 / Controls name, default branch, and Danger Zone | 点侧边栏第一项 General / Click General, the first sidebar item |
| 01:34 | Access | 访问管理 | 管协作者与权限档位 / Manages collaborators and permission levels | 点侧边栏第二项 Access / Click Access, the second sidebar item |
| 01:34 | Branches | 分支规则 | 给分支加保护与合并要求 / Adds branch protection and merge requirements | 点侧边栏第三项 Branches / Click Branches, the third sidebar item |
| 01:34 | Tags | 标签 | 查看和管理版本号标签 / Views and manages version tags | 点侧边栏第四项 Tags / Click Tags, the fourth sidebar item |
| **02:13–02:51** | **Sidebar Bottom: Actions to Security** | **侧边栏下半：Actions 到 Security** | 本节讲解 | — |
| 02:13 | Actions | 自动构建设置 | 管构建开关与工作流权限 / Controls build switches and workflow permissions | 点侧边栏第五项 Actions / Click Actions, the fifth sidebar item |
| 02:13 | Webhooks | 事件通知 | 仓库有新事件时自动通知服务器 / Notifies your server when repo events happen | 点侧边栏第六项 Webhooks / Click Webhooks, the sixth sidebar item |
| 02:13 | Pages | 网页托管 | 把仓库网页发布成在线网址 / Publishes repo web files as a live site | 点侧边栏第七项 Pages / Click Pages, the seventh sidebar item |
| 02:13 | Security | 安全检查 | 汇总漏洞与密钥泄露警告 / Collects vulnerability and secret-leak warnings | 点侧边栏第八项 Security / Click Security, the eighth sidebar item |
| **02:51–03:33** | **General: Renaming the Repository** | **General 页：给仓库改名** | 本节讲解 | — |
| 02:51 | Repository name | 仓库名输入框 | 填写新的仓库名字 / Where you type the new repository name | 在 General 页顶部输入框里改名字 / Edit the name in the field at the top of General |
| 02:51 | Rename | 重命名 | 确认改名并更新仓库网址 / Confirms the rename and updates the repo URL | 改好名字后点输入框右侧的 Rename / Click Rename to the right of the field |
| **03:33–04:11** | **General: The Default Branch** | **General 页：默认分支** | 本节讲解 | — |
| 03:33 | Default branch | 默认分支 | 决定仓库首页展示和构建盯住的分支 / Sets the branch shown first and watched by builds | 点开下拉框选择目标分支 / Open the dropdown and pick the target branch |
| 03:33 | main | 主分支 | 最常用的默认分支，发布与构建都围着它 / The usual default branch for releases and builds | 在下拉框里保持选中 main / Keep main selected in the dropdown |
| **04:11–04:52** | **Public or Private: Changing Visibility** | **公开还是私有：改可见性** | 本节讲解 | — |
| 04:11 | Change visibility | 更改可见性 | 在公开与私有之间切换仓库 / Switches the repository between public and private | 在 Danger Zone 点 Change visibility 并确认 / Click Change visibility in the Danger Zone and confirm |
| 04:11 | Public | 公开 | 所有人可见代码并可下载发布包 / Everyone can view the code and download releases | 在可见性选项里选 Public / Choose Public in the visibility options |
| 04:11 | Private | 私有 | 只有你和协作者可见 / Only you and collaborators can see it | 在可见性选项里选 Private / Choose Private in the visibility options |
| 04:11 | Danger Zone | 危险区 | 改可见性与删除仓库的高危区域 / High-risk area for visibility and deletion | 滚动到 General 页最底部 / Scroll to the very bottom of the General page |
| **04:52–05:31** | **Danger Zone: Deleting a Repository** | **危险区：删除仓库不可恢复** | 本节讲解 | — |
| 04:52 | Delete this repository | 删除仓库 | 永久删除仓库全部数据，不可恢复 / Permanently deletes all repository data | 点按钮后输入完整仓库名确认删除 / Click it, then type the full repo name to confirm |
| 04:52 | Change visibility | 更改可见性 | 不想删时先转私有，数据保留可转回 / Make it private instead of deleting; data stays | 在 Danger Zone 点 Change visibility 选 Private / Click Change visibility and choose Private |
| **05:31–06:06** | **Actions Permissions: Read or Read and Write** | **Actions 权限：只读还是读写** | 本节讲解 | — |
| 05:31 | Workflow permissions | 工作流权限 | 决定构建机器人能不能写仓库 / Decides whether build bots may write to the repo | 在 Settings 的 Actions 页往下找到这一节 / Scroll to this section on the Actions settings page |
| 05:31 | Read repository contents permission | 只读权限 | 构建只能读取仓库内容，不能写入 / Builds can only read repository contents | 在 Workflow permissions 里选第一项 / Select the first option under Workflow permissions |
| 05:31 | Read and write permissions | 读写权限 | 构建可以发布 Release、上传产物 / Builds can publish releases and upload artifacts | 在 Workflow permissions 里选第二项 / Select the second option under Workflow permissions |
| 05:31 | Save | 保存 | 保存权限设置，不点等于没改 / Saves the permission change | 选好选项后点 Save 按钮 / Click Save after choosing the option |
| **06:06–06:43** | **Fixing the Permission Error** | **报错修复：权限不足怎么办** | 本节讲解 | — |
| 06:06 | Resource not accessible by integration | 权限不足报错 | 构建机器人没有写仓库权限的报错 / Error meaning the build bot cannot write to the repo | 在失败构建的日志里找这句英文 / Find this line in the failed build log |
| 06:06 | Re-run all jobs | 重新运行全部任务 | 用同样代码把构建再跑一遍 / Runs the whole build again with the same code | 在运行详情页右上角点 Re-run all jobs / Click Re-run all jobs at the top right of the run page |
| 06:06 | Save | 保存 | 保存改好的工作流权限 / Saves the fixed workflow permission | 在 Actions 设置页选好读写后点 Save / Click Save after selecting read and write |
| **06:43–07:22** | **Collaborators: Invites and Three Levels** | **协作者：邀请与三档权限** | 本节讲解 | — |
| 06:43 | Add people | 添加成员 | 邀请协作者加入仓库 / Invites collaborators into the repository | 在 Access 页右上角点 Add people 输入用户名 / Click Add people at the top right of Access and enter a username |
| 06:43 | Read | 只读 | 只能看代码和下载，不能提交 / Can view and download only, cannot push | 邀请时在档位里选 Read / Choose Read when inviting |
| 06:43 | Write | 可写 | 可以提交代码参与开发 / Can push code and take part in development | 邀请时在档位里选 Write / Choose Write when inviting |
| 06:43 | Admin | 管理员 | 能改设置、加人、删仓库，慎给 / Can change settings, add people, delete the repo | 邀请时在档位里选 Admin / Choose Admin when inviting |
| 06:43 | Owner | 所有者 | 仓库主人，拥有全部权限 / The repository owner with full rights | 在 Access 列表查看 Owner 标记 / Check the Owner badge in the Access list |
| **07:22–07:57** | **Episode Summary** | **本集小结** | 本节讲解 | — |
| 07:22 | Settings | 设置 | 仓库设置总入口 / The main entry to repository settings | 点仓库顶部 Settings 页签 / Click the Settings tab on the repo header |
| 07:22 | Danger Zone | 危险区 | 改可见性与删除仓库区域 / Area for visibility changes and deletion | 在 General 页最底部 / At the bottom of the General page |
| 07:22 | Read and write permissions | 读写权限 | 构建发布产物必需的权限 / Permission builds need to publish artifacts | 在 Actions 设置页选中并保存 / Select it on the Actions settings page and save |
| 07:22 | Add people | 添加成员 | 邀请协作者并选档位 / Invites collaborators with a chosen level | 在 Access 页点 Add people / Click Add people on the Access page |

## 本集旁白全文（中英对照）Narration Transcript

### 00:14 本集导览：设置页管什么 · Overview: What Settings Control

- 大家好，这一集我们专门讲仓库设置与权限，也就是每个仓库顶部的 Settings 设置页，它管着仓库的名字、可见范围和谁能进来改代码。
  - Hello everyone. This episode is all about repository settings and permissions: the Settings page at the top of every repo controls its name, its visibility, and who may change the code.
- 很多新手建完仓库就再也不进设置页，结果构建报错、链接打不开、协作者加不进来，问题其实大半都出在设置没有配对好。
  - Many beginners never open Settings after creating a repo, so builds fail, links break, and collaborators cannot be added; most of these problems come from settings that were never configured.
- 这一集我们按顺序走完四件事：侧边栏每一项管什么、General 页怎么改名、危险区两个按钮多危险、权限报错怎么修好。
  - We will walk through four things in order: what each sidebar item controls, how to rename on the General page, how dangerous the two Danger Zone buttons are, and how to fix permission errors.
- 讲法还是老规矩：做什么、点哪里、填什么、看到什么算成功、出错怎么办，每一步都对着截图的红色框选和箭头一一讲清楚。
  - As always we cover what to do, where to click, what to fill in, what success looks like, and what to do when something goes wrong, following the red boxes and arrows on each screenshot.

### 00:54 找到 Settings 设置入口 · Finding the Settings Entry

- 先找入口：打开任意仓库，顶部有一排页签，Code、Issues、Actions 一路排过去，最右边的 Settings 就是仓库设置的总入口。
  - First, find the entry: open any repository and look at the row of tabs at the top. Past Code, Issues, and Actions, the rightmost one, Settings, is the main entry to repository settings.
- 看红色框选和箭头指的位置，放大特写里就是 Settings 这个词，点它之前先确认你登录的是仓库主人的账号，访客是看不到这一项的。
  - Look at the red box and the arrow: the magnified inset shows the word Settings. Before clicking, make sure you are signed in as the repo owner, because visitors never see this tab.
- 点进去之后左边会出现一列侧边栏，右边是当前页的内容，默认打开的是 General 通用页，也就是改名字和默认分支的地方。
  - After clicking, a sidebar appears on the left and the current page fills the right side. The General page opens by default; that is where you rename the repo and set the default branch.
- 如果你找不到 Settings 页签，多半是账号没有管理权限，这时先别慌，回到仓库首页确认自己是不是仓库的 Owner 所有者。
  - If you cannot find the Settings tab, your account probably lacks admin rights. Stay calm, go back to the repo home page, and check whether you are the Owner of this repository.

### 01:34 侧边栏上半：General 到 Tags · Sidebar Top: General to Tags

- 侧边栏第一项 General 是通用设置，管仓库名字、默认分支和最底下的危险区，平时改名、改可见性、删仓库都在这一页完成。
  - The first sidebar item, General, covers the repository name, the default branch, and the Danger Zone at the bottom. Renaming, visibility changes, and deletion all happen on this page.
- 第二项 Access 是访问管理，管谁能进这个仓库、进来能做什么，添加协作者、改权限档位、移除成员，全部都在这一页里操作。
  - The second item, Access, controls who can enter this repository and what they may do. Adding collaborators, changing permission levels, and removing members all happen on this page.
- 第三项 Branches 管分支规则，比如给 main 主分支加保护，要求合并前必须有人审核，防止有人直接把代码推坏主分支。
  - The third item, Branches, manages branch rules, such as protecting the main branch so merges require a review first, preventing anyone from pushing broken code straight to main.
- 第四项 Tags 管标签，就是 v0.3.2 这类版本号标记，发布 Release 时选的版本标签就是在这里统一查看和管理的。
  - The fourth item, Tags, manages version labels like v0.3.2. The version tag you pick when publishing a Release is listed and managed right here.

### 02:13 侧边栏下半：Actions 到 Security · Sidebar Bottom: Actions to Security

- 第五项 Actions 管自动构建的开关和权限，构建时能不能往仓库里写东西，就在这一页的 Workflow permissions 里设置。
  - The fifth item, Actions, controls the switches and permissions for automated builds. Whether a build may write back to the repository is set under Workflow permissions on this page.
- 第六项 Webhooks 管事件通知，仓库一有新提交就自动通知你的服务器，普通用户很少用到，知道它管通知就足够了。
  - The sixth item, Webhooks, handles event notifications: whenever a new commit lands, your server gets notified automatically. Most users rarely need it; just remember it is about notifications.
- 第七项 Pages 管网页托管，把仓库里的网页文件发布成一个能打开的网址，前面集数讲的静态网站就是在这里开启的。
  - The seventh item, Pages, handles web hosting: it publishes the web files in your repository as a live website address. The static sites from earlier episodes are switched on here.
- 第八项 Security 管安全检查，汇总漏洞提醒和密钥泄露警告，收到安全邮件时先来这一页看是哪一类问题，再决定怎么处理。
  - The eighth item, Security, collects security checks, vulnerability alerts, and leaked-secret warnings. When a security email arrives, check this page first to see what kind of problem it is.

### 02:51 General 页：给仓库改名 · General: Renaming the Repository

- 现在看 General 页第一件事：改仓库名，红色框选里是 Repository name 输入框，里面就是当前仓库名，放大特写能看清每个字母。
  - Now the first task on the General page: renaming the repository. The red box marks the Repository name field holding the current name; the magnified inset lets you read every letter.
- 操作很简单：在输入框里改成新名字，再点右侧的 Rename 重命名按钮，页面刷新后顶部仓库名变成新名字，就算改名成功了。
  - The steps are simple: type the new name into the field, then click the Rename button on the right. When the page refreshes and the header shows the new name, the rename succeeded.
- 改名之前想清楚：仓库网址会跟着变，旧链接会自动跳转一阵子，但发给别人的下载地址最好重新复制一遍，避免有人收藏了旧地址。
  - Think before renaming: the repository URL changes with the name. Old links redirect for a while, but you should re-copy any download addresses you shared so nobody keeps a stale link.
- 如果点完没反应，先检查新名字有没有空格或特殊符号，仓库名只允许字母、数字、连字符和下划线，改对了再点一次 Rename。
  - If nothing happens after clicking, check the new name for spaces or special symbols. Repository names only allow letters, digits, hyphens, and underscores; fix the name and click Rename again.

### 03:33 General 页：默认分支 · General: The Default Branch

- General 页第二件事是 Default branch 默认分支，它决定别人打开仓库时先看到哪条分支，自动构建默认也是盯着这条分支跑。
  - The second task on the General page is the Default branch. It decides which branch visitors see first when they open the repo, and automated builds watch this branch by default.
- 看红色框选的位置，点开下拉框选目标分支，比如从 main 换成 dev，选好后页面会提示默认分支已更新，这就是成功标志。
  - Look at the red box: open the dropdown and pick the target branch, for example switching from main to dev. When the page confirms the default branch was updated, you are done.
- 新手建议默认分支一直保持 main，不要随便改，因为 Release 发布和 Actions 构建的触发条件大多是按 main 分支配置的。
  - Beginners should keep the default branch on main and not change it casually, because Release publishing and Actions build triggers are usually configured around the main branch.
- 如果下拉框里找不到想要的分支，说明那条分支还没建出来，先去 Branches 页新建分支，再回这里重新选择即可。
  - If the branch you want is missing from the dropdown, it has not been created yet. Go to the Branches page, create it first, then come back here and select it.

### 04:11 公开还是私有：改可见性 · Public or Private: Changing Visibility

- 接着讲可见性：Public 公开仓库全世界都能看代码、能下载发布包，Private 私有仓库只有你和协作者能看，外人打开直接报找不到。
  - Next, visibility: a Public repository lets the whole world read the code and download releases, while a Private one is visible only to you and your collaborators; outsiders just get a not-found page.
- 切换入口在 General 页最底下的 Danger Zone 危险区，看箭头指的 Change visibility 按钮，点开后选公开或私有确认。
  - The switch lives in the Danger Zone at the bottom of the General page. Follow the arrow to the Change visibility button, open it, choose public or private, and confirm.
- 公开转私有要想清楚后果：别人收藏的下载链接会立刻失效，搜索引擎也搜不到，私有转公开则意味着全部代码马上对所有人可见。
  - Think through the consequences: going from public to private instantly breaks download links people saved and removes the repo from search engines, while going private to public exposes all code at once.
- 切换时系统会让你再输一次仓库名确认，看到仓库名旁边的徽章从 Public 变成 Private，或者反过来，才说明切换真正生效了。
  - During the switch the system asks you to type the repository name once more. Only when the badge beside the repo name flips between Public and Private has the change truly taken effect.

### 04:52 危险区：删除仓库不可恢复 · Danger Zone: Deleting a Repository

- 危险区第二个按钮是 Delete this repository 删除仓库，这是全设置页最危险的操作，删掉之后代码、提交记录和发布包全部消失。
  - The second Danger Zone button is Delete this repository, the most dangerous action on the whole settings page. Once deleted, the code, commit history, and releases all disappear.
- 点它之后系统会弹出确认框，要求你亲手输入完整的仓库名，比如 hanxiao2006a/xiazhang-pro，输对了删除按钮才会亮起来。
  - Clicking it opens a confirmation dialog that makes you type the full repository name by hand, for example hanxiao2006a/xiazhang-pro. The delete button only lights up when the name matches exactly.
- 强调一句：仓库删除不可恢复，没有回收站、没有撤销，删之前务必把代码在本地留一份备份，或者先转成私有放几天再决定。
  - One warning: deleting a repository cannot be undone. There is no recycle bin and no undo, so keep a local backup first, or switch it to private for a few days before deciding.
- 如果只是暂时不想让人看，不要删仓库，用上一节的 Change visibility 转成 Private 就够了，数据还在，随时能转回来。
  - If you only want to hide the repo for a while, do not delete it. Use Change visibility from the previous section to make it Private; the data stays and you can switch back anytime.

### 05:31 Actions 权限：只读还是读写 · Actions Permissions: Read or Read and Write

- 现在进侧边栏的 Actions 页，往下找到 Workflow permissions 工作流权限，这里决定自动构建运行时能不能往仓库里写东西。
  - Now open the Actions page from the sidebar and scroll down to Workflow permissions. This setting decides whether automated builds are allowed to write back into the repository.
- 它只有两个选项：只读，或者 Read and write permissions 读写，看红色框选里下面这一项就是读写。
  - There are only two options: Read repository contents permission, which is read-only, or Read and write permissions. The red box marks the second option below.
- 只要构建要发布 Release 或上传产物，就必须选 Read and write permissions，选好后别忘了点 Save 保存。
  - Whenever your build publishes a Release, uploads artifacts, or commits files automatically, you must choose Read and write permissions, and remember to click Save afterwards.
- 保存成功后页面会停留在当前选项上，重新打开这一页还是读写被选中，说明设置生效了，下一次构建就会带上写权限运行。
  - After saving, the page stays on your chosen option. Reopen the page and Read and write permissions is still selected, which means the setting is live and the next build will run with write access.

### 06:06 报错修复：权限不足怎么办 · Fixing the Permission Error

- 这一节讲最常见的报错：构建日志里出现 Resource not accessible by integration，意思就是构建机器人没有权限写仓库。
  - This section covers the most common error: Resource not accessible by integration in the build log, which means the build bot has no permission to write to the repository.
- 看到这句报错不要改代码，直接回 Actions 权限页，把选项改成 Read and write permissions 并保存。
  - When you see this error, do not touch the code. Go straight back to the Actions page in Settings, set Workflow permissions to Read and write permissions, and save.
- 改完权限回到 Actions 页，点开失败的那次运行，点右上角 Re-run all jobs 重新运行，步骤一路变绿就说明修好了。
  - After fixing the permission, return to Actions, open the failed run, and click Re-run all jobs at the top right. When every step turns green, the problem is fixed.
- 如果改完还是报同样的错，检查是不是选错了仓库，或者工作流文件里单独写死了只读权限，把那行权限声明改成读写再重试。
  - If the same error persists, check whether you edited the wrong repository, or whether the workflow file hard-codes read-only permissions; change that line to read and write and retry.

### 06:43 协作者：邀请与三档权限 · Collaborators: Invites and Three Levels

- 最后一件大事是协作者管理：进侧边栏 Access 页，看红色框选的 Add people 按钮，点它输入对方的 GitHub 用户名或邮箱邀请。
  - The last big topic is collaborator management. Open the Access page from the sidebar, find the Add people button in the red box, and enter the other person's GitHub username or email to invite them.
- 邀请时要选权限档位：Read 只读只能看和下载，Write 可写能提交代码，Admin 管理员能改设置、加人，甚至删除仓库。
  - When inviting, you choose a permission level: Read can only view and download, Write can push code, and Admin can change settings, add people, and even delete the repository.
- 仓库主人 Owner 拥有全部权限，给别人开 Admin 要非常谨慎，日常协作给 Write 就够了，只看代码的人给 Read 最安全。
  - The Owner holds every permission. Grant Admin to others very carefully; Write is enough for everyday collaboration, and Read is the safest choice for people who only view code.
- 对方收到邀请后要点接受才算加入，Access 页列表里出现他的头像和档位就是成功，没出现就检查用户名拼写或让他看邮箱邀请。
  - The invitee must accept before joining. When their avatar and level appear in the Access list, it worked; if not, check the username spelling or ask them to look for the email invitation.

### 07:22 本集小结 · Episode Summary

- 小结一下：Settings 侧边栏八项各管一摊，General 改名和默认分支，Access 管人，Actions 管构建权限，Pages 管网页。
  - To sum up: the eight Settings sidebar items each have their own job. General handles the name and default branch, Access manages people, Actions controls build permissions, and Pages runs the website.
- 危险区两个按钮记牢：Change visibility 改公开私有，Delete this repository 删仓库要输全名确认，删后不可恢复。
  - Memorize the two Danger Zone buttons: Change visibility switches public and private, while Delete this repository demands the full name and can never be undone.
- 构建报权限不足的错，就去 Actions 权限页改成 Read and write permissions，保存后重新运行。
  - When a build reports Resource not accessible by integration, go to the Actions permission page, switch to Read and write permissions, save, and run the build again.
- 下一集我们把前面所有本事全部串起来，用夏种财务专业版 v0.3.2 走一遍从建仓库到发下载链接的完整发布流程。
  - Next episode we put everything together, using Xiazhong Finance Pro v0.3.2 to walk the full release flow from creating a repository to sending out the download link.

---
作者：韩晓寒 · QQ：710013903 · 更多各类软件使用教程，欢迎联系作者。