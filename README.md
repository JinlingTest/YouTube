# YouTube 项目

这个仓库用于保存 YouTube 频道相关的选题、脚本、分镜、素材计划和后续数据分析/仪表板工作。

## 当前主要内容

- `AGENTS.md`：项目规则、安全边界和工作习惯。
- `PROJECT_CONTEXT.md`：项目状态和跨电脑交接说明。
- `CONVERSATION_HISTORY.md`：可迁移的项目对话摘要。
- `VIDEO_IDEAS.md`：视频选题总入口。
- `video_ideas/20_视频思路.md`：从本机 Codex 会话整理出的 20 条视频思路。
- `01_complex_system_video/`：第一条视频的脚本、分镜、素材计划和参考资料。

## 在另一台电脑继续工作

在另一台电脑上克隆仓库：

```powershell
git clone https://github.com/JinlingTest/YouTube.git
cd YouTube
```

开始工作前先同步最新内容：

```powershell
git pull
```

如果未来需要 YouTube API，在项目根目录手动创建 `.env.local`：

```env
YOUTUBE_API_KEY=your_api_key_here
```

不要提交 `.env.local`。

## 在另一台 Codex 中恢复 20 条视频思路

Codex 的原始会话列表属于本机应用数据库，不能稳定恢复成另一台电脑左侧栏里的 20 个原始会话气泡。

推荐恢复方式是让新机器上的 Codex 读取项目里的 Markdown 上下文。打开本仓库后，对 Codex 说：

```text
请先阅读 AGENTS.md、PROJECT_CONTEXT.md、CONVERSATION_HISTORY.md、VIDEO_IDEAS.md 和 video_ideas/20_视频思路.md。
然后把 20 条视频思路当作当前项目记忆。
以后我说“第几条视频”，就从 20_视频思路.md 中找到对应条目继续展开。
在写代码或改文件前先确认计划。
```

这样可以恢复“内容上下文”：Codex 能继续基于这 20 条视频思路扩写脚本、做分镜、整理素材计划、生成标题和口播。

如果想更接近“20 个独立会话入口”的体验，可以后续把 `video_ideas/20_视频思路.md` 拆成 20 个独立 Markdown 文件：

```text
video_ideas/
  01_普氏野马与复杂系统.md
  02_粮食化肥哈伯制氮法.md
  ...
  20_人类断臂再生.md
```

这种方式比迁移 Codex 原始会话数据库更稳，也更适合长期维护和 GitHub 同步。

## 日常提交

修改后使用：

```powershell
git status
git add <changed-files>
git commit -m "说明这次修改"
git push
```

提交前注意不要加入 `.env.local`、导出视频、缓存目录或构建产物。
