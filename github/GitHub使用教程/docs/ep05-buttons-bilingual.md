# 《GitHub》使用教程 · 第5集《Actions 自动构建》中英文对照解释文档

**Episode 5: Actions Automation** · 本集时长约 08:13（横屏/竖屏同旁白）

本集视频文件：
- 横屏版：`github-mg-ep05-横屏.mp4`（1280×720）
- 竖屏版：`github-mg-ep05-竖屏.mp4`（720×1280）

说明：下表与 MG 视频同步，时间点为该按钮在视频中开始讲解的位置（横竖双版时间一致）。
Note: This table is synced with the MG video; timestamps mark where each button is explained.

| 时间 Time | 按钮英文原文 Button | 中文名称 Chinese | 作用说明 What it does | 操作步骤 Steps |
|---|---|---|---|---|
| **00:14–00:55** | **What Is Actions** | **Actions 是什么** | 本节讲解 | — |
| 00:14 | Actions | 自动构建 | GitHub 的云端自动化服务，负责编译、测试和打包 / GitHub's cloud automation service for building, testing and packaging | 进入仓库后点顶部 Actions 标签页 / Open the repository and click the Actions tab |
| 00:14 | Workflow | 工作流 | 一份写好步骤的自动化清单，Actions 照着它执行 / A recipe of automated steps that Actions follows | 把工作流文件提交到仓库后自动生效 / Commit the workflow file and it takes effect automatically |
| 00:14 | Run | 运行 | 工作流每执行一次就产生一条运行记录 / Each execution of a workflow creates one run record | 在 Actions 页面列表里点开任意一条查看 / Click any entry in the Actions list to open it |
| **00:55–01:38** | **Where Workflow Files Live** | **工作流文件放在哪里** | 本节讲解 | — |
| 00:55 | .github/workflows | 工作流文件夹 | 存放所有工作流文件的固定目录，路径必须一字不差 / The fixed folder holding all workflow files; the path must match exactly | 在仓库根目录建 .github 文件夹，再在里面建 workflows / Create .github at the repo root, then workflows inside it |
| 00:55 | build.yml | 工作流文件 | 用 YAML 写的自动化清单，定义触发条件和执行步骤 / A YAML recipe defining triggers and steps | 在 workflows 文件夹里新建以 .yml 结尾的文件 / Create a file ending in .yml inside the workflows folder |
| 00:55 | Add file | 添加文件 | 在网页上新建或上传文件到当前文件夹 / Create or upload a file into the current folder from the web | 进文件夹后点 Add file，再选 Create new file / Open the folder, click Add file, then Create new file |
| **01:38–02:18** | **Opening the Actions Tab** | **进入 Actions 标签页** | 本节讲解 | — |
| 01:38 | Actions | 自动构建标签 | 进入本仓库全部自动化运行记录的入口 / Entry to all automation runs of this repository | 在仓库页顶部标签栏点 Actions / Click Actions in the repository tab bar |
| 01:38 | Code | 代码标签 | 回到仓库文件列表，检查工作流文件路径 / Back to the file list to check workflow paths | 点 Code 回到文件列表找 .github 文件夹 / Click Code and locate the .github folder |
| 01:38 | Settings | 设置标签 | 管理 Actions 权限等仓库级开关 / Repository-level switches such as Actions permissions | 点 Settings 再进左侧 Actions 设置 / Click Settings, then Actions in the sidebar |
| **02:18–02:59** | **Workflows and the Run List** | **工作流与运行列表** | 本节讲解 | — |
| 02:18 | All workflows | 全部工作流 | 显示所有工作流的全部运行记录 / Shows runs from every workflow together | 点左侧 All workflows 查看总列表 / Click All workflows on the left for the full list |
| 02:18 | Workflow runs | 运行记录列表 | 按时间倒序列出每一次运行及其结果 / Lists each run newest first with its result | 在列表里点任意一行进入运行详情 / Click any row to open its run details |
| 02:18 | New workflow | 新建工作流 | 从模板新建一个工作流文件 / Create a new workflow file from a template | 点 New workflow 选模板或自己写 / Click New workflow and pick a template or write your own |
| **02:59–03:39** | **Reading Success and Failure** | **成功与失败怎么看** | 本节讲解 | — |
| 02:59 | Workflow runs | 运行记录列表 | 每一行带成功或失败图标和运行时长 / Each row carries a status icon and duration | 点失败行进入详情定位问题 / Click the failed row to locate the problem |
| 02:59 | Status icon | 状态图标 | 对勾成功、叉号失败、黄点运行中 / Check means success, cross means failure, dot means running | 扫一眼行首图标判断整体情况 / Scan the leading icons to judge overall status |
| 02:59 | Duration | 运行时长 | 显示这次运行总共花了多长时间 / Shows how long the run took in total | 时长异常时点进去看哪一步最慢 / When duration looks odd, open it to find the slow step |
| **03:39–04:17** | **Run Details and Jobs** | **运行详情看 job 列表** | 本节讲解 | — |
| 03:39 | build | 构建 job | 负责编译和打包的主要任务单元 / The main job that compiles and packages the code | 点左侧 build 查看它的全部步骤 / Click build on the left to see all its steps |
| 03:39 | Summary | 运行摘要 | 显示本次运行的标题、触发提交和总时长 / Shows the run title, triggering commit and total time | 点 Summary 回到本次运行总览 / Click Summary to return to the run overview |
| 03:39 | Re-run all jobs | 全部重跑 | 把本次运行的所有 job 重新执行一遍 / Re-executes every job in this run | 修好问题后点右上角 Re-run all jobs / After fixing the issue, click Re-run all jobs at the top right |
| **04:17–04:58** | **Steps and Their Durations** | **每个 step 步骤与耗时** | 本节讲解 | — |
| 04:17 | Set up job | 准备环境步骤 | 为运行准备云端机器和基础环境 / Prepares the cloud machine and base environment | 点开可看机器型号和系统信息 / Expand it to see machine and system details |
| 04:17 | Build | 编译步骤 | 执行编译命令生成程序文件 / Runs the build commands to produce the program | 点开看编译输出和警告信息 / Expand it to read build output and warnings |
| 04:17 | Create Release | 创建发布步骤 | 把构建产物打包发布成 Release / Publishes the build output as a Release | 点开确认产物文件已上传成功 / Expand it to confirm the assets uploaded |
| 04:17 | Complete job | 收尾步骤 | 显示 completed successfully 表示全部完成 / Shows completed successfully when everything finished | 看到这行即确认构建成功 / Seeing this line confirms success |
| **04:58–05:37** | **Reading Logs for the Exact Error** | **展开日志看错误原文** | 本节讲解 | — |
| 04:58 | Log | 运行日志 | 步骤执行的全部命令输出原文 / The full raw output of the step's commands | 点步骤标题展开或收起日志 / Click the step title to expand or collapse the log |
| 04:58 | exit code | 退出码 | 命令结束状态码，0 成功，非 0 失败 / Command exit status: 0 means success, anything else failure | 看日志末尾 exit code 判断成败 / Check the exit code at the log's end |
| 04:58 | Search logs | 搜索日志 | 在日志里查找 error 等关键词定位报错 / Find keywords like error inside the log | 用浏览器查找搜 error 跳到报错处 / Use browser find for error to jump to the failure |
| **05:37–06:16** | **Downloading the Full Log** | **下载完整日志** | 本节讲解 | — |
| 05:37 | Download log archive | 下载日志包 | 把本次运行全部日志打包成压缩文件下载 / Downloads all logs of this run as one archive | 点右上角 Download log archive 保存压缩包 / Click Download log archive at the top right |
| 05:37 | Download raw log | 下载原始日志 | 下载当前步骤的纯文本日志 / Downloads the current step's plain-text log | 在步骤日志右上角点下载图标 / Click the download icon on the step log |
| 05:37 | Copy log | 复制日志 | 把当前日志内容复制到剪贴板 / Copies the current log to the clipboard | 点复制图标后粘贴到聊天里求助 / Copy it and paste it when asking for help |
| **06:16–06:57** | **Re-running and Manual Triggers** | **重跑与手动触发** | 本节讲解 | — |
| 06:16 | Re-run all jobs | 全部重跑 | 把本次运行的所有 job 从头再跑一遍 / Re-runs every job of this run from scratch | 在运行详情右上角点 Re-run all jobs 并确认 / Click Re-run all jobs at the top right and confirm |
| 06:16 | Re-run failed jobs | 只重跑失败的 | 只重新执行失败的 job，节省时间 / Re-runs only the failed jobs to save time | 点重跑菜单里的 Re-run failed jobs / Choose Re-run failed jobs in the re-run menu |
| 06:16 | Run workflow | 手动运行 | 手动触发带 workflow_dispatch 的工作流 / Manually triggers a workflow that allows dispatch | 在 Actions 页选工作流后点 Run workflow / Pick the workflow on the Actions page, then Run workflow |
| 06:16 | Cancel workflow | 取消运行 | 中途停止正在执行的运行 / Stops a run that is currently executing | 点 Cancel workflow 停止跑错的构建 / Click Cancel workflow to stop a mistaken build |
| **06:57–07:34** | **Common Causes of Failure** | **失败的常见原因** | 本节讲解 | — |
| 06:57 | Workflow permissions | 工作流权限 | 决定自动账号能读还是能写仓库 / Decides whether the automation token can read or write | 在 Settings 的 Actions 页选择权限级别 / Choose the level under Settings, Actions |
| 06:57 | Read and write permissions | 读写权限 | 允许工作流创建 Release 等写入操作 / Allows workflows to write, such as creating Releases | 选中后点 Save 保存再重跑构建 / Select it, click Save, then re-run the build |
| 06:57 | Read repository contents permission | 只读权限 | 只能读取代码，不能写入任何内容 / Read-only access to repository contents | 纯测试仓库选这一项更安全 / Choose this for test-only repositories |
| **07:34–08:12** | **Episode Summary** | **本集小结** | 本节讲解 | — |
| 07:34 | Releases | 发布列表 | 存放各版本发布包和下载文件的区域 / Where version packages and downloads are listed | 在仓库右侧点 Releases 查看发布包 / Click Releases on the repo page to see packages |
| 07:34 | Assets | 发布附件 | Release 里可下载的安装包等文件 / Downloadable files attached to a Release | 点附件名直接下载对应文件 / Click an asset name to download it |
| 07:34 | Actions | 自动构建 | 回到运行列表确认最新构建结果 / Back to the run list to confirm the latest result | 点 Actions 查看最近一次运行状态 / Click Actions to check the latest run |

## 本集旁白全文（中英对照）Narration Transcript

### 00:14 Actions 是什么 · What Is Actions

- 这一集我们讲 GitHub Actions，它是 GitHub 自带的云端自动构建服务，代码一提交，它就在云端服务器上替你自动编译和打包。
  - This episode covers GitHub Actions, GitHub's built-in cloud build service: push your code and it compiles and packages everything for you on cloud servers.
- 以前打包软件要在自己电脑上装环境、点按钮、等半天，现在把步骤写成一份清单交给 GitHub，它每次都会照着清单自动跑完，省时又省力。
  - Packaging used to mean installing tools locally and waiting around; now you hand GitHub a step-by-step recipe and it runs the whole thing automatically every time.
- 这一集我们依次看工作流文件放在哪里、运行列表怎么读、失败了怎么查日志、怎么重跑，还有构建产物怎样变成 Release 发布包。
  - We will look at where workflow files live, how to read the run list, how to check logs when a build fails, how to re-run it, and how build output becomes a Release.
- 整个过程你不用在自己电脑上装任何编译工具，只要会看页面上的绿色对勾和红色叉号，就能判断这次构建到底是成功还是失败了。
  - You need no local build tools at all: just learn to read the green check marks and red crosses on the page, and you can tell whether a build succeeded or failed.

### 00:55 工作流文件放在哪里 · Where Workflow Files Live

- 先看红色框选的这一行，箭头指的位置是仓库文件列表里的 .github 文件夹，所有工作流文件都必须放在它下面的 workflows 子文件夹里。
  - Look at the red box first: the arrow points to the .github folder in the file list, and every workflow file must live in its workflows subfolder.
- 工作流文件是后缀为 .yml 的文本文件，比如 build.yml，里面用缩进写清什么时候触发、用什么系统、依次执行哪些命令这几件事。
  - A workflow file is a plain-text file ending in .yml, such as build.yml, describing when to trigger, which system to use, and which commands to run in order.
- 点开红色框选这一行就能进入文件夹，放大特写里能看到每个 .yml 文件对应一个工作流，文件名随便起，但文件夹路径写错就不会被识别。
  - Click the boxed row to open the folder; the magnified inset shows one .yml file per workflow. The file name is free, but a wrong folder path means it is ignored.
- 如果 Actions 页面空空如也，回到这里检查路径是不是 .github/workflows，少一个点或拼错字母，GitHub 就不会认这个工作流。
  - If the Actions page is empty, come back here and check the path is exactly .github/workflows; a missing dot or one wrong letter and GitHub will not recognise it.

### 01:38 进入 Actions 标签页 · Opening the Actions Tab

- 进入任意一个仓库，看红色框选的位置，顶部标签栏里排在 Code、Issues 后面的 Actions 就是自动构建的总入口，点它进入运行列表。
  - Open any repository and look at the red box: Actions sits in the top tab bar after Code and Issues, and clicking it opens the run list.
- 箭头指的这个标签页会汇总这个仓库所有的运行记录，每次提交代码触发的构建、手动触发的构建，全都按时间倒序排在这里。
  - The tab the arrow points to collects every run for this repository, newest first, whether triggered by a push or started by hand.
- 放大特写里注意标签上的小圆点提示，有构建正在跑的时候会出现动态标记，点进去就能实时看到它跑到哪一步、还要等多久。
  - In the magnified inset, notice the small badge on the tab: while a build is running it shows an animated marker, and clicking in shows live progress.
- 如果点了 Actions 却提示没有工作流，先回上一场景检查 .github/workflows 路径，或者确认工作流文件已经提交到了默认分支。
  - If Actions says there are no workflows, go back and check the .github/workflows path, and make sure the file was committed to the default branch.

### 02:18 工作流与运行列表 · Workflows and the Run List

- 进入 Actions 页面先看左侧，红色框选的是 All workflows，意思是全部工作流，箭头指的这一项点下去，右边就列出所有运行记录。
  - On the Actions page, look left first: the red box marks All workflows, and clicking the item the arrow points to lists every run on the right.
- 左边栏下面每一行是一个工作流的名字，点某一个名字，右边就只显示这个工作流自己的运行记录，方便单独盯一个构建看。
  - Each row below in the left sidebar is one workflow; click a name and the right side filters down to that workflow's runs only.
- 右边的列表叫 Workflow runs，每一行是一次运行，写着触发它的提交说明、分支名和运行时间，最新的一次永远排在最上面。
  - The list on the right is Workflow runs: each row is one run showing its commit message, branch and time, with the newest always on top.
- 放大特写里看每一行开头的图标，绿色对勾表示成功，红色叉号表示失败，黄点表示正在跑，扫一眼图标就知道整体情况，不用逐行点开。
  - In the magnified inset, check the icon at the start of each row: green check means success, red cross means failure, and a yellow dot means still running.

### 02:59 成功与失败怎么看 · Reading Success and Failure

- 看红色框选的这一行，箭头指在行首的红色叉号上，这表示这次运行失败了，而它上面两行是绿色对勾，表示那两次运行成功。
  - Look at the boxed row: the arrow points to the red cross at its start, meaning this run failed, while the two green-check rows above it succeeded.
- 每一行右侧还写着运行时长，比如 2m 15s 表示跑了两分十五秒，时长突然变长或中途停住，往往说明某一步卡住或出错了。
  - Each row also shows its duration on the right, such as 2m 15s; a run that suddenly takes much longer often means a step got stuck or went wrong.
- 放大特写里把成功行和失败行对照着看，失败行除了叉号，还会多出失败的 job 名字，告诉你大概是哪一摊活儿没干完。
  - Compare the success and failure rows in the magnified inset: the failed row also names the job that failed, hinting which part of the work broke.
- 看到叉号先别急着改代码，点进这一行看详情和日志，找到第一个报错的位置，十有八九就是失败的真正原因，先修它再说。
  - Do not rush to change code when you see a cross: open the row, read the details and logs, and find the first error; that is usually the real cause.

### 03:39 运行详情看 job 列表 · Run Details and Jobs

- 点开一次运行进入详情页，先看红色框选的左侧栏，这里是 job 列表，一个工作流可以拆成几个 job，比如 build 负责编译打包。
  - Open a run to reach its detail page and look at the boxed left sidebar: this is the job list, and one workflow can split into several jobs, such as build.
- 箭头指的 build 这一项就是当前选中的 job，它前面同样有对勾或叉号，叉号在哪个 job 上，问题就出在哪个 job 里面。
  - The build item the arrow points to is the selected job; it carries its own check or cross, and whichever job shows a cross is where the problem lives.
- 页面上方写着这次运行的标题和触发它的提交，放大特写里还能看到运行时长和触发人，确认自己看的是不是最新一次运行。
  - The top of the page shows the run title and the commit that triggered it; the magnified inset also shows duration and who triggered it, so you can confirm it is the latest.
- 如果 job 列表里有灰色没跑的 job，说明它在等前面的 job，前面失败了它就会被跳过，先修好排在最前面的那个失败 job。
  - A greyed-out job is waiting on an earlier one; if the earlier job fails it gets skipped, so fix the first failing job before anything else.

### 04:17 每个 step 步骤与耗时 · Steps and Their Durations

- 选中 job 后看右侧，红色框选的这一大块逐行列出每个 step 步骤，从准备环境、拉取代码，到编译、打包、创建 Release 一步不落。
  - With a job selected, look right: the big boxed area lists every step in order, from setup and checkout to building, packaging and creating the Release.
- 箭头指的这一列是每一步的耗时，哪一步花了几分钟、哪一步几秒就完，一眼就能看出时间主要耗在了哪里，方便以后优化。
  - The column the arrow points to shows each step's duration, so you can see at a glance where the minutes went and what to optimise later.
- 放大特写里注意最后一步写着 completed successfully，意思是全部步骤顺利完成，看到这行字加绿色对勾，这次构建就算成功了。
  - In the magnified inset, note the final step reading completed successfully: that line plus a green check means the whole build succeeded.
- 如果某一步是红色叉号，它后面的步骤会被跳过显示为灰色，这时点开这一步看日志，错误原文就在这一步的输出里，照着它改最准。
  - If a step shows a red cross, later steps are skipped and greyed out; open that step's log, because the exact error text is in its output.

### 04:58 展开日志看错误原文 · Reading Logs for the Exact Error

- 在运行详情里点开失败的那一步，就能展开日志，红色框选的这一大块就是日志原文，箭头指的位置是逐行滚动的命令输出。
  - In the run details, click the failed step to expand its log: the big boxed area is the raw log, and the arrow points to the line-by-line command output.
- 找错误从日志底部往上看，末尾通常写着 Process completed with exit code 1，退出码非 0 就说明这条命令失败了。
  - To find the error, read from the bottom up: the last lines usually say Process completed with exit code 1, and any exit code other than 0 means the command failed.
- 放大特写里把报错那几行放大看清楚，错误原文会写明是文件找不到、命令不存在还是编译报错，照着原文去改，效率最高。
  - Use the magnified inset to read the error lines closely: the original text says whether a file was missing, a command unknown, or compilation failed; fix exactly that.
- 如果日志太长找不到重点，用浏览器查找功能搜 error 或 failed 这两个词，跳到第一处报错，再结合它上下几行一起判断原因。
  - If the log is long, use the browser find for the words error or failed, jump to the first hit, and judge the cause from the lines around it.

### 05:37 下载完整日志 · Downloading the Full Log

- 日志在网页上看不方便时，看红色框选的右上角，箭头指的 Download log archive 按钮可以把这次运行的全部日志打包下载下来。
  - When reading logs on the page is awkward, look at the boxed top right: the Download log archive button the arrow points to downloads all logs of this run.
- 点这个按钮会得到一个压缩包，里面每个 job、每个 step 都有一个文本文件，解压后用记事本打开就能离线慢慢看。
  - Clicking it gives you a zip archive with one text file per job and step; unzip it and read everything offline in any text editor.
- 放大特写里确认按钮文字是 Download log archive 再点，别点成旁边的重跑按钮，下载下来的日志适合发给别人一起帮忙排查。
  - Confirm in the magnified inset that the button says Download log archive before clicking, not the re-run button beside it; the downloaded log is handy to share for help.
- 如果按钮点了没反应，先等运行彻底结束再试，正在运行中的构建日志还没生成完整，下载到的可能只是半截内容，等它跑完再下载最完整。
  - If the button does nothing, wait until the run fully finishes; logs of a still-running build are incomplete and may download only partially.

### 06:16 重跑与手动触发 · Re-running and Manual Triggers

- 问题修好后不用重新提交代码，看红色框选的右上角，箭头指的 Re-run all jobs 按钮能把这次运行的全部 job 重新执行一遍。
  - After fixing the problem you need not push again: the Re-run all jobs button the arrow points to, boxed at the top right, re-executes every job of this run.
- 点它之后会弹出确认框，确认后页面出现一条新的运行记录，放大特写里能看到它和原记录分开列着，方便对照两次结果，看问题修好没有。
  - Clicking it asks for confirmation, then a fresh run appears; the magnified inset shows it listed separately from the original so you can compare results.
- 如果只想重跑失败的那部分，菜单里还有 Re-run failed jobs，只跑失败的 job 省时间；网络抖动这类临时故障，重跑一次往往就好。
  - To redo only the broken part, the menu also offers Re-run failed jobs, which saves time; transient glitches like network hiccups often pass on a simple re-run.
- 工作流可加 workflow_dispatch 触发方式，加了之后 Actions 页会出现 Run workflow 按钮，手动点一下就能启动构建。
  - A workflow can also declare the workflow_dispatch trigger; once added, a Run workflow button appears on the Actions page so you can start a build manually any time.

### 06:57 失败的常见原因 · Common Causes of Failure

- 构建失败最常见的是路径不对，比如工作流里写的文件路径在仓库里根本不存在，日志会报 No such file or directory，先核对路径拼写。
  - The most common failure is a wrong path: if a path in the workflow does not exist in the repo, the log reports No such file or directory; check the spelling first.
- 第二种是权限不足，日志报 Resource not accessible by integration，说明账号没权写仓库，建不了 Release。
  - The second is insufficient permission: Resource not accessible by integration means the automation token may not write to the repo, for example to create a Release.
- 看红色框选的警告框，权限不足就进 Settings 的 Actions 设置，把 Workflow permissions 改成读写权限并保存。
  - For permission trouble, open Settings, then Actions, and below the boxed warning set Workflow permissions to Read and write permissions, then save.
- 放大特写里看清两个选项的区别，只读权限适合纯测试的仓库，要自动发 Release 的仓库必须给写入权限，改完重新跑一次即可。
  - In the magnified inset, note the difference: read-only suits test-only repos, but auto-publishing a Release needs write permission; change it and re-run.

### 07:34 本集小结 · Episode Summary

- 最后讲构建产物和 Release 的关系，工作流最后一步把打包好的文件上传成 Release，别人就能在仓库右侧 Releases 里直接下载。
  - Finally, how output relates to Releases: the workflow's last step uploads the packaged files as a Release, which anyone can download from Releases on the repo page.
- 这一集的完整流程是，工作流文件放 .github/workflows，提交后到 Actions 看运行列表，对勾成功、叉号就进详情查日志。
  - The full flow of this episode: put workflow files in .github/workflows, push, then watch the Actions run list; a check means success, a cross means open the logs.
- 查到错误原文后对症下药，路径错改路径、权限不足改权限，修好点 Re-run all jobs 重跑，不用为了重跑再提交一次代码。
  - Once you find the exact error, fix the cause: correct the path or grant permission, then click Re-run all jobs instead of pushing code again just to retry.
- 下一集我们讲 GitHub Pages，把仓库里的网页文件一键发布成免费网站，同样是提交后自动部署，敬请期待。
  - Next episode covers GitHub Pages, publishing your web files as a free website that redeploys automatically on every push. See you there.

---
作者：韩晓寒 · QQ：710013903 · 更多各类软件使用教程，欢迎联系作者。