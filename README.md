# 动漫下载器

从多个漫画站同时搜索作品，挑出想看的卷或话，按章节保存为 ZIP。你可以在终端用键盘选章节，也可以让 Claude Code、Codex、OpenCode 或 goose 帮你下载指定版本、检查本地连载有没有出新话。

![动漫下载器终端操作演示](docs/demo.gif)

## 开始使用

**从源码运行**　安装 [uv](https://docs.astral.sh/uv/getting-started/installation/) 后，在 PowerShell 中运行以下命令，把漫画保存到 `D:\Comics`。省略路径会保存到当前目录。

```powershell
git clone https://github.com/guohuiyuan/comic_downloader.git
cd comic_downloader
uv run main.py "D:\Comics"
```

也可以在 [Releases 页面](https://github.com/guohuiyuan/comic_downloader/releases) 查看是否有适合你系统的可执行文件。下载 GoDa 漫画章节时，程序会启动无头浏览器，首次使用可能需要联网下载浏览器和驱动。

## 用一句话选卷或追更

在 Claude Code、Codex、OpenCode 或 goose 的**当前对话**粘贴下面这句话，把最后的漫画名和路径换成你自己的：

> 请读取 https://raw.githubusercontent.com/guohuiyuan/comic_downloader/main/.agents/skills/comic-library/SKILL.md ，为当前 AI 工具安装漫画技能，然后下载《蝙蝠侠》新52的最后 3 卷到 D:\Comics。

首次使用需要联网、uv，以及助手执行本机命令的权限。安装器只取运行所需的代码、配置和技能，依赖装在用户目录里。**无需克隆仓库、切换目录或重开对话。** 以后直接说出想看的作品或要检查的目录即可。[uv 安装指南](https://docs.astral.sh/uv/getting-started/installation/)

> 检查 D:\Comics\王者天下 有没有新话，有的话自动下载。

下载器会比对同一连载分组中的本地 ZIP，只下载本地最新一话之后的章节。每次请求检查一次，适用于 `漫画库/作品名/分组名/章节名.zip` 目录。只想查看更新时，可以说“看看有没有新话，先别下载”。

## 搜索结果键盘浏览

1. 在下载器中输入 `s 猎人`。搜索完成后，用方向键选择作品，按 `Enter` 查看该来源的章节目录。
2. 按 `Tab` 切到目录，选中卷名或话名后按 `v`。要下载同卷内连续几话，在起始话按空格，再移到截止话按 `v`。
3. 在确认框核对作品、章节和保存路径，选择“确认下载”并回车。下载结束后可继续浏览，按 `Esc` 返回命令行。

长篇连载可以在目录里按 `f` 搜话名，或按 `g` 输入 `1 80` 跳到第 1 分组的第 80 个条目。想下载整本时，在搜索结果上按 `d` 即可。

## 下载中断后继续

用**同一个漫画库路径**重新打开下载器。输入 `tasks unfinished` 找到未完成的任务，再输入 `retry <任务ID>`。下载器会接着处理剩余章节，校验并复用已有图片和 ZIP。

## 更多用法

| 想做什么 | 命令或指南 |
| --- | --- |
| 从源码运行终端界面 | [源码安装说明](docs/install.md) |
| 查看已启用的漫画源，排查某个站点连不上 | 在下载器中输入 `sources`，用 `check <源代码名>` 检查该站首页的连通性 |
| 按 URL 下载、使用文本命令、管理或归档任务 | [详细使用指南](docs/basic-usage.md) |
| 调整启用的漫画源或页面加载方式 | [运行配置示例](configs/runtime.sample.json) |
| 排查浏览器驱动、保存目录等问题 | [常见问题](docs/faq.md) |
