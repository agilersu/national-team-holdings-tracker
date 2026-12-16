# 国家队持仓追踪分析系统 (V2.6)

追踪六大国家队主体持仓与宽基 ETF 动向：中央汇金、证金、社保基金、养老金、外管局（梧桐树/凤山/坤藤）、国家大基金。

## 组成
- `dashboard.html` — 单页看板（ECharts 本地渲染）
- `collect_data.py` — 持仓数据采集（腾讯 API + 季报）
- `collect_sector_flow.py` / `update_fund_flow.py` — 板块资金流更新
- `tdx_*.blk` — 通达信板块文件
- `data.json` — 数据（2026-09-06 快照）

## 运行
虽然不能像本地那样“一键双击”，但 GitHub 自身及其生态提供了成熟的云端运行方案，完全可以满足你“在浏览器里直接运行”的需求。

关键在于区分项目的两个部分：静态看板和Python数据脚本，它们的运行方式不同。

🖥️ 静态看板 dashboard.html：用 GitHub Pages 托管
这是最接近“直接运行”的方式。GitHub Pages 可以将你仓库中的静态 HTML 文件变成一个真正的网站，在任何设备上通过链接访问。

操作步骤：

进入你的 GitHub 仓库页面，点击顶部的 Settings。

在左侧菜单中找到 Pages 选项。

在 Build and deployment 下，将 Source 选择为 Deploy from a branch。

在 Branch 部分，选择你的主分支（通常是 main）和根目录 / (root)，然后点击 Save。

保存后，GitHub 会开始部署。稍等一两分钟，页面上方会显示你的看板访问链接，格式通常是 https://你的用户名.github.io/仓库名/dashboard.html。

注意：通过 GitHub Pages 展示的是你仓库里 data.json 的静态快照，除非你手动更新并推送了该文件，否则看板上的数据不会自动变化。

⚙️ Python 数据脚本 collect_data.py：用云端环境执行
这类需要运行命令的脚本，无法通过 GitHub Pages 直接运行，但可以利用 GitHub 自家的 Codespaces 或第三方 Binder 服务在浏览器中执行。

### 方案一：GitHub Codespaces（最原生，推荐）
Codespaces 是 GitHub 提供的云端开发环境，本质上是运行在 GitHub 服务器上的 VS Code，你可以在浏览器里直接编辑和运行代码。

操作步骤：

在你的仓库页面，点击绿色的 Code 按钮。

切换到 Codespaces 标签页，点击 Create codespace on main。

等待一两分钟，GitHub 会自动构建一个包含 Python 环境的容器。

环境就绪后，浏览器中会打开一个完整的 VS Code 界面。在左侧文件树中打开 collect_data.py，右键选择 Run Python File，或在终端中运行 python collect_data.py 即可。

注意：Codespaces 对个人账户有免费额度（每月一定核时），对于运行一次数据采集脚本来说完全足够。

#### 操作方式

在 Codespaces 里运行完 collect_data.py 后，要查看更新后的信息，核心逻辑是：脚本会更新 data.json 文件，而看板 dashboard.html 正是读取这个文件来渲染图表的。所以，你只需要在 Codespaces 里用正确的方式“重新打开” dashboard.html 即可。

🖥️ 在 Codespaces 中预览看板的几种方法
Codespaces 本质上是云端 VS Code，它提供了多种预览静态 HTML 的方式，你可以任选一种：

##### 方法一：使用内置的 “Live Preview” 扩展（最推荐）
这是最顺畅的方式，预览窗口会直接内嵌在编辑器里，并且支持实时刷新。

在 Codespaces 左侧的活动栏点击 Extensions（扩展）图标（四个小方块）。

搜索 Live Preview（由 Microsoft 提供），点击安装。

在左侧文件树中，右键点击 dashboard.html，选择 Show Preview（或点击编辑器右上角出现的预览图标）。
预览窗口会立刻加载更新后的 data.json，你应该能看到最新的图表。如果没变化，在预览窗口里刷新一下即可。


##### 方法二：使用 “Live Server” 扩展（适合在完整浏览器标签页中查看）
如果你更喜欢在完整的浏览器标签页里调试，这个方法很合适。

同样在 Extensions 中搜索并安装 Live Server（由 Ritwick Dey 提供）。

右键点击 dashboard.html，选择 Open with Live Server。
Codespaces 会自动检测到服务（通常在 5500 端口），并弹窗提示 “Open in Browser”，点击后就会在一个新的标签页中打开看板。


##### 方法三：使用终端启动一个简易服务器（无需安装扩展）
这是最轻量的方法，直接在终端里操作。
在 Codespaces 的终端（Terminal）中，输入以下命令启动一个 Python 内置的 HTTP 服务器：

bash
- ` python3 -m http.server 8000 `
- 
然后，Codespaces 会自动转发 8000 端口，并在右下角弹出提示，提供一个可点击的链接。点击该链接，然后在打开的页面地址后加上 /dashboard.html 即可访问。

💾 一个重要的提醒：如何保存更新后的数据
你在 Codespaces 里运行脚本所更新的 data.json，默认只存在于这个临时的云端环境中。一旦 Codespaces 会话结束或超时，这些更改就会丢失。

如果你希望更新后的数据能永久保存下来（比如让 GitHub Pages 也能显示最新数据），你需要在 Codespaces 的终端里执行 Git 提交和推送：

bash
git add data.json
git commit -m "更新国家队持仓数据"
git push
这样，更新后的 data.json 就会被推送到你的 GitHub 仓库，从而持久化保存。

### 💎 总结
只想看图表：用 GitHub Pages，配置一次即可获得一个永久的看板链接。

想运行脚本更新数据：用 GitHub Codespaces，在浏览器里的 VS Code 终端中执行 python collect_data.py，这是最贴近你“在 GitHub 里运行”想法的方案。


### 方案二：Binder（第三方，无需 GitHub 账户设置）
Binder 是一个开源服务，可以将任何 GitHub 仓库转换为一个可交互的计算环境，点击一个按钮即可在浏览器中运行代码。

使用方式：你可以在浏览器中访问 https://mybinder.org/v2/gh/agilersu/national-team-holdings-tracker/main，Binder 会自动拉取你的仓库并构建环境。启动后，你会进入一个 Jupyter 界面，可以打开终端或新建 Notebook 来运行 collect_data.py。


也可以将你的 Binder 链接中的 mybinder.org 替换为 gesis.mybinder.org，然后重新访问：


https://gesis.mybinder.org/v2/gh/agilersu/national-team-holdings-tracker/main

这是 mybinder.org 官方推荐的备用节点之一，如果主站有问题，镜像站通常能正常构建和连接。
提示：Binder 要求仓库中存在 requirements.txt 来声明 Python 依赖，否则环境可能缺少必要的库。


## 每日自动运行并刷新数据
已经通过github/workflows/ update-data.yml 文件每日自动下载刷新数据
一个补充检查点：确认 Pages 已正确配置
如果你刷新看板后数据一直没变，除了等待，还可以检查一下 GitHub Pages 的设置：进入仓库 Settings → Pages，确认 Source 选择的是 Deploy from a branch，分支是你的主分支（如 main），文件夹是 / (root)。保存后，GitHub 会自动重新部署，部署完成后再刷新看板即可。

✅ 正确的查看方法：使用 GitHub Pages 链接
要看到渲染后的看板，你需要使用 GitHub Pages 为仓库生成的专属网址。这个网址的格式通常是：

text
https://<你的GitHub用户名>.github.io/<仓库名>/dashboard.html
根据你之前的信息，你的看板地址应该是：

text

https://agilersu.github.io/national-team-holdings-tracker/dashboard.html
