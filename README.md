# 小说写作工具箱

用手机或电脑逐段对照两版原文，边读边选，随手改稿。把自己反复改过的句子交给 AI，找出你在对白、节奏和用词上的偏好，留给下一章参考。

[![下载最新版 ZIP](https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD%E6%9C%80%E6%96%B0%E7%89%88-ZIP-196A58?style=for-the-badge&logo=github&logoColor=white)](https://github.com/brjs0027-coder/novel-writing-toolkit/releases/latest/download/novel-writing-toolkit.zip) [![工具箱下载次数](https://img.shields.io/github/downloads/brjs0027-coder/novel-writing-toolkit/novel-writing-toolkit.zip?displayAssetName=false&style=for-the-badge&label=%E5%B7%A5%E5%85%B7%E7%AE%B1%E4%B8%8B%E8%BD%BD%E6%AC%A1%E6%95%B0&color=315B87)](https://github.com/brjs0027-coder/novel-writing-toolkit/releases)

**[直接下载完整工具箱](https://github.com/brjs0027-coder/novel-writing-toolkit/releases/latest/download/novel-writing-toolkit.zip)**　·　[查看发行说明](https://github.com/brjs0027-coder/novel-writing-toolkit/releases/latest)

## 从哪里开始

解压后有一个审稿工具和三份写作 Skill。Skill 是写给 AI 的工作说明，打开 Markdown 文件就能读。只想用写作规则的话，选一份发给 AI 即可，无需安装审稿工具。

| 我想做什么 | 选哪个文件 | 怎么用 |
| --- | --- | --- |
| 在手机上审稿 | `小说审批工具.zip` | 对照两版原稿，选段、划词批注、改写或删除整段。 |
| 规划长篇连载 | [01 · 大框架](./01_大框架Skill_novel-layered-architecture-framework.md) | 分开管理大纲、人物设定和章节进度，检查前后矛盾。 |
| 找出自己的写作习惯 | [02 · 逆向内容提炼](./02_逆向内容提炼Skill_author-style-skill-extractor.md) | 给出自己的样章或改稿前后版本，从具体句子里归纳偏好。 |
| 检查一章的文风 | [03 · 通用文风](./03_通用文风Skill_novel-three-layer-architect.md) | 检查对白是否符合人物身份、叙述是否重复、场景衔接是否自然。 |

### 第一次试用 Skill

挑一段你亲手改过的对白，把原文、改稿和 **02** 一起发给 AI。可以试试下面这段话。

> 对照两版对白，指出我删了什么、保留了什么。每个判断都引用一组原句和改句。只有一个例子的，先当作这场戏的选择。最后列出值得在下一章试用的写作建议，先别改正文。

## 在手机上改第一章

**1. 电脑启动。** 先解压下载的工具箱，再解压里面的 `小说审批工具.zip`。打开 `manuscript-review` 文件夹，在能看到 `server.py` 的位置打开终端。电脑需安装 Python 3.11 或更高版本，无需安装第三方 Python 库。

```sh
python server.py --inbox "./antigravity-inbox"
```

Windows 上如果找不到 `python`，可把命令开头换成 `py`。macOS 和 Linux 通常使用 `python3`。审稿时请保持终端运行。

**2. 导入稿件。** 打开终端显示的「电脑直连」链接，点「导入稿件」。单篇放入 A 稿，两版对照时再填 B 稿。TXT 或 Markdown 合订本可以按章标题拆分。

**3. 手机扫码。** 手机和电脑连上同一个可信 Wi-Fi，在电脑网页上点「手机躺改」，用手机扫码。长按选中一句话就能写批注，也可以点「动手改写」直接修改。

**4. 整理改动。** 要修一章就点「传本章改稿」，想总结多章的修改习惯就点「上传提炼 Skill」。按上面的命令启动时，结果先写入电脑上的 `antigravity-inbox` 文件夹。需要让 Antigravity 继续处理时，在能访问该文件夹的工作区中使用页面提供的指令。

> [!TIP]
> 只在电脑上用时，启动命令末尾加 `--local-only`。请保管好直连链接和二维码，它们包含访问凭据。结束时在终端按 `Ctrl+C`。

---

下载徽章汇总各个正式发行版中 `novel-writing-toolkit.zip` 附件的下载次数。同一个人多次下载可能重复计数。仓库里的单个文件和 GitHub 自动打包的源代码 ZIP 不计入。
