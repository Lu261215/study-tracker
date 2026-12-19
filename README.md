# study-tracker（学习追踪）

长期学习档案与一对一辅导技能：记「知识点 + 卡点 + 状态码」，管薄弱点、每日任务、周结、考前、分数、错题本、规划与学习观察。适用初中（目前按江西南昌中考体系）。

## 版本：v2.4.2（两个版本，按需选一个）

- **核对原卷版**：豆包或抓取来的错题清单/答案文本只当线索；入账前必须对照原卷/原图/红笔逐题核对，冲突以原卷为准，识别错误不记成学生薄弱点。
- **不核对原卷版**：直接使用抓取/豆包给的错题清单和文字答案，不回原卷逐题核对（省 token）。

## 下载（都在仓库根目录）

| 版本 | 标准 zip | 扁平 zip |
|---|---|---|
| 核对原卷版 | `study-tracker-v2.4.2-verify-original.zip` | `study-tracker-v2.4.2-verify-original-flat.zip` |
| 不核对原卷版 | `study-tracker-v2.4.2-skip-verify-original.zip` | `study-tracker-v2.4.2-skip-verify-original-flat.zip` |

两版只差「入账前是否回原卷逐题核对」，数据格式相同；按需选一个安装即可。

## 安装

- 标准 zip：解压后得到 `study-tracker/` 文件夹，放进技能目录（DeepSeek Harness: `%USERPROFILE%\.dsh\skills\study-tracker`）。
- 扁平 zip：解压后直接是 SKILL.md 等文件，放到同样的 `study-tracker` 目录。
- 首次使用说「学习技能@<zip路径>」或「更新技能@<zip路径>」；升级不会动你工作区里的学习数据（`学习追踪/`）。

## 适用与边界

- 知识网络：数学、物理、化学；语文、英语、历史、道德与法治仅做笔记记录；英语单词走单词本（`tracker.py memo`）。
- 不替代老师；不主动收集隐私；默认数据在工作区 `学习追踪/`。
- 发布包已脱敏，不含任何个人信息。

完整说明见各版本内的 `README.md`、`使用说明-先看这里.html` 与 `CHANGELOG.md`。
