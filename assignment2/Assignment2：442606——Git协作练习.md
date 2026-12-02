# Assignment2：Git分支、PR协作与合并冲突处理

- 个人标识：442606
- 练习仓库URL：https://github.com/Promising-Green/git-practice.git
- 默认分支：main
- 协作同学的GitHub用户名：c137visitor
- 完成日期：2026-12-02

## 1. 分支与提交

说明功能分支的用途，列出至少两次有效Commit的链接及修改内容。
给出个人功能分支PR链接，说明合并结果。

功能分支 feature/intro 的用途是把「介绍性内容」与默认分支隔离：默认分支 main 保持初始版本，所有新增说明都在这个分支上完成，经过 PR 检查后再合并回去。这样做的好处是每次改动都能单独review，出问题也容易回退。
- 第 1 次提交：Add feature/intro section to practice file
  - 链接：https://github.com/Promising-Green/git-practice/commit/e1cbd8a
  - 修改内容：在 practice.md 末尾新增「功能分支说明」一节，写明该分支用于练习从默认分支创建分支、修改文件并提交变更。
- 第 2 次提交：Document second commit on feature/intro
  - 链接：https://github.com/Promising-Green/git-practice/commit/45b92d7
  - 修改内容：继续追加「提交练习记录」一节，说明第二次提交用于演示用多次 Commit 管理逐步变更。两次提交都有实际文字改动，不是为了凑数。
个人 PR：https://github.com/Promising-Green/git-practice/pull/1
该 PR 的 base 是 main，compare 是 feature/intro。我在网页上检查了 Files changed，确认只有 practice.md 的预期改动后完成合并，GitHub 生成合并提交df27b5f。随后在本地执行 git checkout main 和 git pull origin main，git log --oneline -3 能看到该合并提交，说明本地默认分支已同步到最新状态。

## 2. 同学协作

分工：我负责创建练习仓库、维护默认分支、在默认分支上制作版本B、解决冲突并完成最终合并；c137visitor 负责从自己的账号 Fork 仓库、在协作分支上把练习行改为版本A并发起 PR。双方各自使用自己的 GitHub 账号，没有共享账号或密码。
同学 Fork 的仓库：https://github.com/c137visitor/git-practice-1
同学发起的协作 PR（原 PR）：https://github.com/Promising-Green/git-practice/pull/2
该 PR 的 base 是 Promising-Green/git-practice 的 main，head 是 c137visitor/git-practice-1 的 patch-1 分支，标题为「Assignment2 协作：将练习结论改为版本A」。同学提出后我先不合并，以便在默认分支上制作另一个版本。

## 3. 冲突产生与解决

- 共同基础版本及两侧修改的Commit链接：

共同基础版本 Add README and practice file as base version：https://github.com/Promising-Green/git-practice/commit/df27b5f
版本A（同学，协作分支）：https://github.com/c137visitor/git-practice/commit/e07e6cc
版本B（我，默认分支）：https://github.com/Promising-Green/git-practice/commit/1f6af46

- 冲突发生的文件、位置及原因：

冲突发生在 practice.md 的「共同基础行」段落，即 练习结论：版本0 - … 这一行。同学把这一行改成了版本A，我在默认分支上把同一行改成了版本B。两个分支都基于同一个基础版本，却对同一位置做了不同修改，Git 无法自动判断保留哪一个，因此合并时产生内容冲突。

- Git冲突提示或冲突内容：

PR 页面提示该分支存在必须解决的冲突（This branch has conflicts that must be resolved），文件中对应位置出现标准冲突标记：     <<<<<<< HEAD
练习结论：版本A - 这是一行用于冲突练习的共同基础文本。
=======
练习结论：版本B - 这是一行用于冲突练习的共同基础文本。
>>>>>>> main

- 解决步骤、最终内容及选择理由：

1. 获取同学的协作分支并切换到该分支，再把最新的 main 合并进来，触发上述冲突。
2. 在 GitHub 网页的 PR #2 页面使用冲突解决编辑器，删除 <<<<<<<、=======、>>>>>>> 三行标记，将两版内容合并为一行，提交解决结果。
3. 解决冲突产生的提交是 cac07a1 — Merge branch 'main' into patch-1（https://github.com/Promising-Green/git-practice/commit/cac07a1）。它有两个父提交，正好是同学的版本A e07e6cc 与我的版本B 所在 main 的 a59aa27；该提交落在同学 PR 的 head 分支 c137visitor/git-practice-1:patch-1 上，因此原 PR #2 随之更新，无需另建 PR。
4. 检查 PR 变更无误后合并，合并提交为 d1999be（https://github.com/Promising-Green/git-practice/commit/d1999be），合并时间为 2026-12-02 06:39 UTC。
5. 随后提交 efbb9c7（Update practice.md）把组合行里的占位称呼替换为真实用户名，并再次查看 main 上的 practice.md，确认最终内容正确（https://github.com/Promising-Green/git-practice/blob/main/practice.md）。
最终内容：
练习结论：版本A+B - 协作分支提出版本A（c137visitor），默认分支提出版本B（Promising-Green）；协商后保留双方信息：本仓库用于 Git 分支与 PR 协作练习，冲突源于对同一行的不同修改。
选择理由：版本A 和版本B 各自只描述单方改动，组合版同时保留了双方贡献和冲突成因，信息最完整，也没有丢弃任何一侧的修改；作为练习文件，这样最能说明这次冲突是怎么来的、又是怎么解决的。

- 解决冲突的Commit链接：
 https://github.com/Promising-Green/git-practice/commit/cac07a1
- 最终合并的PR链接：
 https://github.com/Promising-Green/git-practice/pull/2

## 4. Git命令记录

按操作顺序分步骤记录：实际执行的命令、用途和关键结果。
在GitHub网页上完成的操作另行注明。

1	git config --global user.name "Promising-Green" / git config --global user.email "…"	配置提交身份	git config --global --list 能看到配置
2	git clone https://github.com/Promising-Green/git-practice.git	克隆远程仓库	本地生成 git-practice 目录
3	cd git-practice / git status	查看工作区状态	提示位于 main 分支，工作区干净
4	git add README.md practice.md	暂存两个初始文件	git status 显示两个新文件已暂存
5	git commit -m "Add README and practice file as base version"	创建共同基础提交	生成ce8194f
6	git push -u origin main	推送到远程并建立跟踪	网页上出现两个文件
7	git checkout -b feature/intro	创建并切换到功能分支	提示 Switched to a new branch
8	git add practice.md / git commit -m "Add feature/intro section to practice file"	第一次有效提交	生成e1cbd8a
9	git add practice.md / git commit -m "Document second commit on feature/intro"	第二次有效提交	生成45b92d7
10	git diff main..feature/intro --stat	查看分支差异	显示 practice.md 的改动行数
11	git push -u origin feature/intro	推送功能分支	远程出现该分支
12	git checkout main / git pull origin main	合并后同步默认分支	git log 显示合并提交
网页操作：同学修改并发起PR，暂不合并；我修改并发起PR，显示冲突，点进冲突页面，修改冲突行，最终合并。

## 5. 工具使用

使用 AI 助手辅助整理 Git 操作步骤、报告结构与中文表达。所有命令都由我在本地终端实际执行；命令结果通过 git status、git log --oneline、git diff --stat 和 git merge 的终端输出逐条核查。所有链接来自我自己仓库、提交页和 PR 页面的真实地址，未编造提交记录或协作过程。