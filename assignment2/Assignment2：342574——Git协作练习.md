# Assignment2：Git分支、PR协作与合并冲突处理

- 个人标识：342574
- 练习仓库 URL：[https://github.com/callingbooch/git-practice](https://github.com/callingbooch/git-practice)
- 默认分支：`main`
- 协作同学的 GitHub 用户名：[Zfl2004](https://github.com/Zfl2004)
- 完成日期：2026-12-23

## 1. 分支与提交

我在 GitHub 上创建了公开仓库 `git-practice`，用 [README.md](https://github.com/callingbooch/git-practice/blob/main/README.md) 说明仓库用途。克隆仓库后，我先在本地 `main` 上新建并提交了 `practice.md`，写入一句英文自我介绍。接着，我从这个提交创建并切换到 `feature/intro`，分两次修改句子中“人”和“智能体”的关系。

2026-12-22，我在推送功能分支前完成了以下三次提交。

| 提交时所在分支 | 提交 | 提交说明 | 修改内容 |
| --- | --- | --- | --- |
| `main` | [26beae1](https://github.com/callingbooch/git-practice/commit/26beae124362c946b1e46e49b2e14cf5a1f6bae4) | `add practice.md` | 新建 `practice.md`，写入 `I am a human , not an agent.`，明确否定后一种身份。 |
| `feature/intro` | [72ed273](https://github.com/callingbooch/git-practice/commit/72ed273d8f09a814343dd5d17f7d7254ac0048d2) | `the first change` | 将句子改为 `I am a human and an agent.`，用 `and` 表示两种身份同时成立。 |
| `feature/intro` | [ddd963e](https://github.com/callingbooch/git-practice/commit/ddd963eb796af280d8803d7102cb55a3da3732b5) | `the second change` | 将 `and` 改为 `or`，得到 `I am a human or an agent.`，让句子表达两种可能。 |

由于创建分支前没有单独推送本地 `main`，远程 `main` 当时仍停留在初始提交。因此，虽然我在功能分支上只新增了两次提交，向 `main` 发起的 [PR #1 · Feature/intro](https://github.com/callingbooch/git-practice/pull/1) 仍包含上表的三次提交。检查差异后，我合并了这个 PR，并同步本地默认分支。合并提交为 [de4dd6d](https://github.com/callingbooch/git-practice/commit/de4dd6d468f5a23f53af7d00588f0f4636d1eace)。后续协作以含有 `or` 的句子为起点。

## 2. 同学协作

这次协作采用 Fork 方式。Zfl2004 于 2026-12-22 在自己的 `main` 分支上提交了对练习文件的修改，随后向我的仓库发起 [PR #2 · Update content in practice.md](https://github.com/callingbooch/git-practice/pull/2)。

2026-12-23，我负责检查同学的改动、在自己的 `main` 上补充内容、解决冲突并合并 PR。两个分支都叫 `main`，但分别属于 `Zfl2004` 和 `callingbooch`。解决冲突的提交直接进入了同学发起的 PR，最终合并的也是原来的 PR #2。

## 3. 冲突产生与解决

### 3.1 共同基础与双方修改

[同学的提交](https://github.com/callingbooch/git-practice/commit/8c9156caea5470bebce7cc55451d5fc03d88368d)和[我的提交](https://github.com/callingbooch/git-practice/commit/5acdc89c48c7fb534503b08ee38cfa6588fd278c)都以 `de4dd6d` 为父提交。两边对 `practice.md` 的修改如下。

| 版本 | 第 1 行 | 第 2 行 |
| --- | --- | --- |
| 共同基础 [de4dd6d](https://github.com/callingbooch/git-practice/commit/de4dd6d468f5a23f53af7d00588f0f4636d1eace) | `I am a human or an agent.` | 无 |
| 同学的版本 A [8c9156c](https://github.com/callingbooch/git-practice/commit/8c9156caea5470bebce7cc55451d5fc03d88368d) | `软Q肥肥子` | 无 |
| 我的版本 B [5acdc89](https://github.com/callingbooch/git-practice/commit/5acdc89c48c7fb534503b08ee38cfa6588fd278c) | `I am a human or an agent.` | `Yes ,it is right.` |

冲突发生在 `practice.md` 开头。共同版本只有一行，同学把这一行换成了中文。我保留了英文原句，并在后面补了一句回应。虽然英文原句看起来没变，但我的提交差异显示原来的一行被替换成了两行。两边的修改范围因此重叠，Git 无法自动合并这两处改动。

### 3.2 冲突内容

为核对冲突原因，整理报告时按上述三个版本的文本在临时仓库中复现了合并。复现时，在代表同学版本的 `peer` 分支上执行 `git merge --no-edit owner`，用 `git status --short` 看到 `UU practice.md`，再用 `git diff -- practice.md` 检查冲突。下方是复现时的 Git 提示及文件内容，其中 `HEAD` 代表版本 A，`owner` 代表版本 B。原练习中的冲突由我在 GitHub 网页上处理。

```text
Auto-merging practice.md
CONFLICT (content): Merge conflict in practice.md
Automatic merge failed; fix conflicts and then commit the result.
```

```text
<<<<<<< HEAD
软Q肥肥子
=======
I am a human or an agent.
Yes ,it is right.
>>>>>>> owner
```

### 3.3 解决过程与合并结果

1. 我在 GitHub 上打开 PR #2，点击 **Resolve conflicts**，对照 `practice.md` 中的两个版本。同学写的中文可以独立成行，而我新增的 `Yes ,it is right.` 是对上一句英文的回应。只保留中文会丢掉这组英文对话，只保留英文则会丢掉同学的修改。
2. 我将中文放在第一行，保留英文原句和回应的先后顺序，移除冲突标记。最终文件共三行，保留了双方提交中的原文和标点。
3. 我在网页上将冲突标记为已解决，提交到 `Zfl2004:main`。[解决冲突的提交 f175287](https://github.com/callingbooch/git-practice/commit/f17528712afd35b56599ff692e37099f488bb9f5) 的两个父提交依次为 `8c9156c` 和 `5acdc89`，对应上表中的 A、B 两个版本。
4. 我在 GitHub 网页上合并了更新后的 [PR #2](https://github.com/callingbooch/git-practice/pull/2)，在 `callingbooch:main` 上生成[合并提交 6b6749f](https://github.com/callingbooch/git-practice/commit/6b6749f1a9ce05885776cb13ea123e25b1690364)。该提交中的 [practice.md](https://github.com/callingbooch/git-practice/blob/6b6749f1a9ce05885776cb13ea123e25b1690364/practice.md) 内容如下。

```text
软Q肥肥子
I am a human or an agent.
Yes ,it is right.
```

## 4. Git命令记录

以下根据终端 `history` 截图按执行先后整理，省略了其他作业、系统更新和清屏等无关命令。PR 的创建、冲突处理和合并在 GitHub 网页上完成。

### 4.1 克隆仓库并创建练习文件

我先在 GitHub 上创建了包含 `README.md` 的仓库，对应[初始提交 e56a55b](https://github.com/callingbooch/git-practice/commit/e56a55b8c8003990cadbecb66021287641abc526)，随后在本地执行以下命令。

```bash
cd OSSDT/
git https://github.com/callingbooch/git-practice.git
git clone https://github.com/callingbooch/git-practice.git
cd git-practice/
code .
```

第一次输入仓库地址时漏写了 `clone`，补上后成功克隆仓库。我进入仓库目录，用 VS Code 新建 `practice.md`，随后暂存并提交该文件。

```bash
git add
git add practice.md
git commit -m "add practice.md"
```

第一次执行 `git add` 时没有指定文件，未暂存新文件。补上文件名后，我在本地 `main` 上完成了提交 `26beae1`。

### 4.2 在功能分支上修改并推送

```bash
git switch -c feature/intro
git commit -am "the first change"
git commit -am "the second change"
git push --set-upstream origin feature/intro
```

我用 `git switch -c` 从当前提交创建并切换到功能分支，在两次编辑后分别提交了 `72ed273` 和 `ddd963e`。这时 `practice.md` 已受 Git 跟踪，`-a` 可以将已跟踪文件的修改一并暂存，`-m` 用于指定提交说明。最后一条命令将分支推送到 GitHub，并设置其上游分支为 `origin/feature/intro`。

**网页操作**　我在 GitHub 上创建 PR #1，查看文件差异，确认最终句子使用 `or` 后将分支合并到 `main`。

### 4.3 同步默认分支并提交协作修改

```bash
code OSSDT/git-practice/
ls
git switch main
git pull
git log
```

我重新打开项目并查看目录内容，切回 `main`，用 `git pull` 同步远程的合并结果，再用 `git log` 查看提交历史。此时主分支包含 PR #1 的合并提交 `de4dd6d`。

在同学的 PR #2 尚未合并时，我在 `practice.md` 中保留原句，另起一行写下 `Yes ,it is right.`，然后执行以下命令。

```bash
git commit -am "practicesChangeTest"
git push
```

这次提交生成了 `5acdc89`。推送后，我的主分支和同学的协作分支对同一区域有了不同修改。

### 4.4 在 GitHub 网页上解决冲突并合并

我点击 **Resolve conflicts**，按第 3 节所述编辑文件，选择 **Mark as resolved** 和 **Commit merge**，生成提交 `f175287`。随后我合并 PR #2，得到 `6b6749f`。

## 5. 工具使用

我使用 Git 管理版本，用 VS Code 编辑练习文件，在 GitHub 上完成 PR 协作。撰写报告时使用 ChatGPT 整理命令、对照提交差异，并在临时仓库中复现冲突。

