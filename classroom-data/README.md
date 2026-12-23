# ClassFlow 课堂过程数据（自动归档）

目录结构：`classroom-data/<日期>_<课堂号>/<推送时间 HHMMSS-mmm>/`，每次推送独立快照，不覆盖历史课堂与历史推送；git 提交历史可进一步回溯。

## 文件与字段口径

- `summary.csv`：registered 名单人数、present 实到人数、questions 随堂题数、answers 作答数、correct 答对数、calls 点名次数、comments 弹幕数、aiQuestions AI 提问数、warns 弹幕预警数、fastAnswers 答题耗时 <1.5s 的次数、confirmedCalls 点名已确认次数、suspectDevices 同设备多学号组数。
- `roster.csv`：student 假名（SHA-256 前 12 位）、number 学号掩码、major 专业、at 签到时间戳、status 考勤状态。
- `questions.csv`：uid 题目编号、ts 发布时间、ref 题库编号、optionCount 选项数、question 题干、options 选项、correct 正确答案（仅收题后）、source 来源（ai 表示 AI 生成经教师确认）、chapter 教材章节。
- `answers.csv`：student 假名、uid 题目编号、choice 所选选项序号、ts 提交时间、elapsedMs 作答耗时、fast 是否 <1.5s 秒答（1/0）。
- `rollcall.csv`：student 假名、ts 点名时间、seed 随机种子、algorithm 算法（Mulberry32）、pool 候选池假名、task 破冰任务、confirmed 是否确认在场（1/0）。
- `danmaku.csv`：student 假名、ts 时间、text 脱敏文本、warn 预警原因（敏感词/刷屏/重复字符）。
- `ai.csv`：student 假名、ts 时间、question 脱敏提问、answer 脱敏回答、model 模型名。

## 提交频率与冲突处理

- 自动推送每 3 分钟一次（数据无变化时跳过），结束课堂自动推送最后一次，教师可随时手动推送。
- 写入使用 GitHub `createCommitOnBranch` + `expectedHeadOid` 乐观锁；发生冲突时自动重新获取分支 head 并重试，最多 3 次。

## 隐私边界

- 学号不落原文：仅存假名与掩码；姓名替换为 `[姓名]`，6 位以上数字替换为 `[数字]`。
- 弹幕与 AI 问答只推送脱敏、截断后的文本；同设备多学号只以计数形式出现在 summary，不公开设备标识。
- 本地 `attendance.sqlite` 保留原始课堂数据，请自行妥善保管。
