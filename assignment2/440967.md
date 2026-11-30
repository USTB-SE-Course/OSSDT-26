# Assignment2：Git分支、PR协作与合并冲突处理

- 个人标识：440967
- 练习仓库URL：https://github.com/lz21651028-pixel/ossdt-git-practice
- 默认分支：main
- 协作同学的GitHub用户名：steve20031112-dotcom
- 完成日期：2026-11-30

## 1. 分支与提交

练习仓库包含README.md和practice.md，与教师课程仓库和个人课程项目分开。

功能分支为`feature/intro`，用于完善练习文档，完成两次有实际内容的提交：

1. [df97961：补充分支工作流程](https://github.com/lz21651028-pixel/ossdt-git-practice/commit/df979611a5f9dc8f6ec0553d0a060ce07e099d0a)：在README中说明创建分支、检查差异、提交和推送的流程。
2. [f4e98ec：添加合并前检查和工具使用说明](https://github.com/lz21651028-pixel/ossdt-git-practice/commit/f4e98ece976d6e5468ee31cb260c1474f6949494)：在practice.md补充检查范围、提交说明和合并结果的要求。

[个人功能分支PR #1](https://github.com/lz21651028-pixel/ossdt-git-practice/pull/1)已合并，[合并提交为6c34793](https://github.com/lz21651028-pixel/ossdt-git-practice/commit/6c34793158362aabb856a96aa3b912ca7f626b9e)。合并后使用`git pull --ff-only`同步本地main。

## 2. 同学协作

同学账号steve20031112-dotcom将练习仓库Fork至[自己的仓库](https://github.com/steve20031112-dotcom/ossdt-git-practice)，在`hw2-peer-edit`分支修改practice.md的一行，再向我的main发起[协作PR #2](https://github.com/lz21651028-pixel/ossdt-git-practice/pull/2)。

双方分工如下：

- 同学账号一侧：将基准说明改为“协作者先检查修改内容，并保留操作记录”，对应[提交7bc3aac](https://github.com/steve20031112-dotcom/ossdt-git-practice/commit/7bc3aac3981e9899e5fe23851f95b2bd74ecbf1a)，PR发起后暂不合并。
- 我的仓库一侧：在main的同一行加入仓库所有者检查合并结果的职责；在冲突页面决定最终保留内容，随后完成提交、合并及结果核对。

协作PR使用同学账号提交，来源分支和修改内容可以通过上述链接核查。工具参与方式见第五节。

## 3. 冲突产生与解决

### 共同基础与两侧修改

- [共同基础1bea89d](https://github.com/lz21651028-pixel/ossdt-git-practice/commit/1bea89dff371ce97babab96e750a3fbb52bbb565)。
- [协作分支修改7bc3aac](https://github.com/steve20031112-dotcom/ossdt-git-practice/commit/7bc3aac3981e9899e5fe23851f95b2bd74ecbf1a)。
- [main修改6602a01](https://github.com/lz21651028-pixel/ossdt-git-practice/commit/6602a01e6813ec678eb4772482deeceedabc6935)。

冲突发生在practice.md原第5行。两侧均基于同一版本，将同一行修改为不同内容，因此Git无法自动决定最终文本。

### 真实冲突证据

在本地获取协作分支，创建`hw2-peer-resolution`分支，再执行`git merge origin/main`，Git实际输出：

```text
Auto-merging practice.md
CONFLICT (content): Merge conflict in practice.md
Automatic merge failed; fix conflicts and then commit the result.
```

`git status --short`显示`UU practice.md`。Git生成的冲突块为：

    <<<<<<< HEAD
    冲突练习基准：协作者先检查修改内容，并保留操作记录。
    =======
    冲突练习基准：仓库所有者检查合并后的内容，并记录最终结果。
    >>>>>>> origin/main

这些标记由实际Git合并产生，没有手动写入。保存本地冲突证据后，执行`git merge --abort`撤回尚未完成的本地合并，转到GitHub网页处理同一个PR的冲突。

### 解决步骤与保留理由

我在GitHub的Resolve conflicts页面阅读两侧修改，并亲自选择`Accept both changes`，保留以下两行：

```text
冲突练习基准：协作者先检查修改内容，并保留操作记录。
冲突练习基准：仓库所有者检查合并后的内容，并记录最终结果。
```

两项要求分别对应提交前检查与合并后核对，职责互补，因此最终同时保留，避免丢失任一侧的有效说明。

随后标记文件已解决并提交合并结果。冲突解决产生[合并提交22ee21d](https://github.com/steve20031112-dotcom/ossdt-git-practice/commit/22ee21d7f888c9477edcce98cd6a1eb63bd69ea4)，其两个父提交分别是协作分支的7bc3aac和main的6602a01。网页操作与自动化操作的分工见第五节。

最后获取已解决的协作分支，在本地main进行`--no-ff`合并并推送，GitHub将原[协作PR #2](https://github.com/lz21651028-pixel/ossdt-git-practice/pull/2)标记为已合并。[最终合并提交为a9964e6](https://github.com/lz21651028-pixel/ossdt-git-practice/commit/a9964e61472dccb6ec74c9c379c7ea534d247138)，没有使用替代PR。

合并后再次同步main并核对practice.md：两行说明都保留，冲突标记已清除。练习文件中早期的未完成状态说明在完成练习后移除。

## 4. Git命令记录

以下按实际操作阶段列出命令。网页中完成的建仓、Fork、创建PR和冲突选择在相应段落另行说明。

### 初始化与个人分支

先在GitHub网页创建公开练习仓库，然后在本地初始化并关联远程：

```sh
git init -b main
git add README.md practice.md
git diff --cached --stat
git commit -m "建立Git练习说明和冲突基准文件"
git remote add origin https://github.com/lz21651028-pixel/ossdt-git-practice.git
git push -u origin main
git status --short
git switch -c feature/intro
git diff -- README.md
git add README.md
git diff --cached --stat
git commit -m "补充分支工作流程"
git diff -- practice.md
git add practice.md
git diff --cached --stat
git commit -m "添加合并前检查和工具使用说明"
git push -u origin feature/intro
git diff main...HEAD --stat
git log --oneline -3
git ls-remote --heads origin
```

`switch`创建功能分支；`status/diff`检查工作区与差异；`add/commit`保存两次实际修改；`push`发布分支，`log/ls-remote`核对提交与远程分支。在GitHub网页创建个人PR后，执行：

```sh
git switch main
git merge --no-ff feature/intro -m "合并个人练习PR #1：分支流程与合并检查"
git push origin main
git pull --ff-only
git status --short
```

合并保留了两个功能分支提交。`pull`输出Already up to date，状态检查没有未提交文件。个人PR合并后还提交了操作记录，形成后续协作的共同基础1bea89d。

### 协作与冲突

同学账号的Fork、分支创建、单行修改和PR通过网页完成。我的main一侧执行：

```sh
git pull --ff-only
git diff -- practice.md
git add practice.md
git diff --cached --stat
git commit -m "在main补充仓库所有者的合并检查职责"
git push origin main
git fetch https://github.com/steve20031112-dotcom/ossdt-git-practice.git hw2-peer-edit
git switch -c hw2-peer-resolution FETCH_HEAD
git merge origin/main
git status --short
git merge-base HEAD origin/main
git merge --abort
git switch main
```

`fetch`取得协作分支，`merge`触发第三节所示真实冲突；`merge-base`确认共同基础。保存证据后撤回本地未完成合并，改用GitHub网页解决冲突。网页保存解决结果后执行：

```sh
git fetch https://github.com/steve20031112-dotcom/ossdt-git-practice.git hw2-peer-edit
git show --format=fuller --stat FETCH_HEAD
git diff HEAD FETCH_HEAD -- practice.md
git show FETCH_HEAD:practice.md
git merge --no-ff FETCH_HEAD -m "合并协作PR #2并保留双方检查职责"
git push origin main
git pull --ff-only
git status --short
```

`show/diff`核对解决提交及最终文本；最后的合并、推送使协作PR #2完成合并。

### 从远程克隆核对

文档整理并推送后，另行将公开练习仓库克隆到本地，核对main和最终文件：

```sh
git clone https://github.com/lz21651028-pixel/ossdt-git-practice.git git-practice-clone
git -C git-practice-clone status --short
git -C git-practice-clone branch --show-current
```

网络命令实际使用命令级代理选项`-c http.proxy=http://127.0.0.1:7890`，上面的命令展示省略了本机代理参数；没有修改全局Git配置。

## 5. 工具使用

使用AI辅助执行Git命令、编辑文档、操作GitHub页面和核对提交证据。同学账号的Fork、单行修改及PR也通过辅助操作完成，相关提交和PR已说明工具参与。

我亲自在冲突页面选择`Accept both changes`，决定保留双方检查职责；标记已解决、提交、最终合并和材料整理由工具继续完成。核查包括对照两侧Commit及最终文本、检查冲突标记、确认PR的merged状态，并从公开仓库重新克隆核对文件。
