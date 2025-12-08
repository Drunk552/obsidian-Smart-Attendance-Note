2025.12.1

# 一.核心概念解析：五大分支体系
在 Git Flow 中，分支被分为两类：长期分支 和 临时分支。

1.两条“长命百岁”的主干分支
这两个分支一旦建立，就会一直存在，不会被删除。
- `main`（主分支）
	- 职责：存放最稳定、随时可以发布的代码。
	- 状态：这里的代码必须是经过测试、没有任何已知严重 Bug 的版本。通常对应线上的正式环境。
	- 权限：普通开发人员通常不允许直接在这里修改代码（只读），只能通过合并进来。
- `develop`（开发分支）
	 - 职责：存放最新的开发成果。它是所有新功能的汇集地。
	 - 状态：包含最新的功能，可能稍微不稳定，但大体可运行。
	 - 关系：它从 分支切出来。当 里的功能攒够了一个版本（比如 v1.0），就会合并回 进行发布。`main``develop``main`
	 

2.三种“用完即焚”的临时分支
这些分支为了特定目的创建，任务完成后就会被删除。
- `feature/*` （功能分支） —— 您目前最常用的
	 - 来源：从 分支拉取。`develop`
	 - 去向：开发完成后，合并回 分支。`develop`
	 - 作用：开发某个具体功能（如：）。这样做的好处是，你在开发这个功能时，不会影响到正在 上工作的其他人。`feature/camera-display``develop`
- `release/*` （发布分支）
	 - 作用：当 差不多成熟了，要发版前，拉一个 分支做最后的测试和修 Bug。`develop``release`
- `Hotfix/*` （热修复分支）
	- 作用：当 （线上版本） 突然出现了紧急 Bug，直接从 拉分支修，修完立刻合回去。`main``main`

# 二.Git Flow 实战作流程
结合项目《智能考勤系统》，我们模拟一个完整的开发循环。

## 阶段 1：项目初始化 (您已经完成)
项目刚开始时，只有 。我们需要立刻创建一个 。`main``develop`
```
# 1. 确保在主分支
git checkout main

# 2. 创建并切换到 develop 分支
git checkout -b develop

# 3. 推送到远程
git push -u origin develop
```
解析：您现在有了两条平行线。停留在起点， 准备向前跑。`main``develop`

## 阶段 2：开始开发新功能 (日常工作)
==假设任务书要求您做“Epic 4：UI层实现”。千万不要直接在 `develop` 上写代码！==
```
# 1. 确保本地 develop 是最新的 (非常重要!)
git checkout develop
git pull origin develop

# 2. 创建功能分支 (命名规范：feature/功能名)
# 任务书要求：feature/phase01-xxx
git checkout -b feature/phase01-ui-impl
```
解析：现在您在 这个“独立沙盒”里工作。无论你怎么改、怎么乱，都不会影响 分支上的队友。`feature/phase01-ui-impl``develop`

## 阶段 3：提交与推送 (日常存档)
您写了一些代码，编译通过了。
```
git add .
git commit -m "UI: 完成了主界面布局"
git push -u origin feature/phase01-ui-impl
```
解析：您把这个“沙盒”备份到了 GitHub 上。

## 阶段 4：完成功能 (合并回主线)

功能开发完毕，测试没问题了，需要把代码“交”回去。

### 方式 A：通过 GitHub Pull Request （推荐团队使用）
1.在 GitHub 网页上发起 Pull Request （PR）。
2.- 源分支选 ，目标分支选 。`feature/phase01-ui-impl``develop`
3.队长（或您自己）审查代码后，点击 Merge。

### 方式 B：在本地命令行合并 (个人开发常用)
```
# 1. 切回 develop 分支
git checkout develop

# 2. 再次拉取最新代码 (防止别人刚交了代码)
git pull origin develop

# 3. 把功能分支的内容“吸”进来
git merge feature/phase01-ui-impl

# 4. 推送更新后的 develop 到远程
git push origin develop

# 5. 删除本地的功能分支 (已经没用了)
git branch -d feature/phase01-ui-impl
```
解析：此时， 分支拥有了新功能。您的功能分支完成了历史使命，光荣退役。`develop`

## 阶段 5：发布版本 (阶段性里程碑)

当 Phase 01 所有功能都做完了， 已经很完善了。`develop`
```
# 1. 切换到 main
git checkout main

# 2. 把 develop 的成果合并过来
git merge develop

# 3. 打上版本标签 (Tag)
git tag -a v1.0 -m "Phase 01 完成"

# 4. 推送
git push origin main
git push origin v1.0
```
解析： 分支向前迈进了一大步，变成了 v1.0 版本。`main`

# 三、 针对您项目的特别解析

根据任务书， Git Flow 策略总结如下：
1.`主要`分支：
- 状态：目前应该包含初始化的空框架。等 Phase 01 全部验收通过后，才会再次更新。
2.`develop` 分支：
- 状态：这是你们的主战场。您刚才推送的“Epic 1 框架代码”现在就应该在这个分支上。
- *下一步：您的协作者应该基于这个分支去拉取代码。
3.`feature/phase01-xxx` 分支：
- Epic 2 （数据层）：您的队友应该创建一个叫 的分支。`feature/phase01-database`
- Epic 3 （业务层）：您可能创建一个叫 的分支。`feature/phase01-business`
- 并行开发：你们两个在各自的 feature 分支上干活，互不干扰。谁先做完，谁就先把代码合并回 。`develop`

# 四、 常见问题（常见问题）

问：如果我和队友同时改了同一个文件怎么办？A： 这叫“代码冲突”。Git Flow 通过隔离分支减少了这种情况，但在合并回 时可能会发生。`develop`
- git 会提示你冲突。
- 你需要手动打开文件，保留需要的代码，删除 Git 自动生成的 标记。`<<<<``====``>>>>`
- 然后重新 和 。`add``commit`

问：我一定要删掉 feature 分支吗？
答：不强制，但建议删掉。因为代码已经进 了，留着旧分支容易混淆。GitHub 上合并后通常有个按钮 “Delete branch”，点一下就行。`develop`

# 五.常用命令

1.查看当前分支
```
git branch
```
2.切换分支
```
# 语法：git checkout 分支名
git checkout develop
```
3.放弃修改分支
放弃所有已跟踪文件的修改
```
git checkout -- .
```

注意：
- 切换前最好先执行 确认当前分支没有未提交的修改。 如果有修改（红色或绿色的文件），Git 可能会阻止你切换，或者把修改带到下一个分支去（这通常不是你想要的）。`git status`
- 切记先提交 （commit） 再切换！

# 六.获取队友代码并开发

第一步：同步远程仓库信息
因为队友刚建了这个新分支，你本地的 Git 可能还不知道它的存在。你需要先“刷新”一下。
```
# 获取远程仓库的最新分支列表（不会修改你当前的代码，只是更新列表）
git fetch origin
```

第二步：切换到该分支
现在 Git 已经知道远程有一个叫 的分支了。你可以直接切换过去，Git 会自动为你建立追踪关系。`feature/phase01-business-logic`
```
# 切换到队友的开发分支
git checkout feature/phase01-business-logic
```
成功提示：终端应该会显示类似的信息。 现在，你本地的代码已经变成了队友提交的最新版本。`Branch 'feature/...' set up to track remote branch ...`

第三步：继续开发与提交
现在你可以在这个分支上写代码了（比如完善业务逻辑、修复 Bug）。
写代码...(修改文件)
提交保存：
```
git add .
git commit -m "你的提交信息"
```

第四步：推送回 GitHub
当你写完并想上传时：
⚠️ 重要习惯：先拉后推 因为你和队友都在改这个分支，上传前必须先拉取他的最新修改，防止冲突。
```
# 1. 先把队友可能产生的新修改拉下来
git pull origin feature/phase01-business-logic

# 2. 如果没有冲突，再把你的修改推上去
git push origin feature/phase01-business-logic
```
 
# 七.在phase01-business-logic分支上写好了代码，需要测试运行一下，但是测试时需要调用队友在他的任务分支的代码

## 方法一：把队友的分支“吸”到你的分支里 (推荐)

这种方法相当于把队友写的代码合并进你的代码里，让你立刻拥有他的功能。
1.保存你当前的工作
在做任何合并操作前，必须先把你自己手头的工作提交保存，否则容易丢代码。
```
git add .
git commit -m "Save: 准备合并队友代码进行测试"
```
2.获取远程最新状态
你需要告诉本地 Git：“去 GitHub() 上看看队友有没有上传新分支”。
```
git fetch origin
```
3.找到队友的分支名
查看所有远程分支，找到你队友刚才上传的那个分支名字（假设他叫 ）。`feature/phase01-database`
```
git remote show origin
```
4.合并（合并）
假设队友的分支叫 ，执行以下命令把它合并过来：`feature/phase01-database`
```
# 语法：git merge origin/队友的分支名
git merge origin/feature/phase01-database
```
- 如果不冲突：终端会提示输入合并备注（或者直接合并成功），你现在本地就已经有他的代码了（比如 的完整实现）。`db_storage.cpp`
- 如果冲突：Git 会提示 CONFLICT。你需要打开冲突的文件，手动修改后再次 和 。`add``commit`
5.编译运行测试

## 方法二：在本地创建一个临时集成分支 (更干净)

如果你不想把队友的代码“污染”进你的功能分支（比如你只想临时测一下，测完就扔），可以用这个方法。
1.保存进度
```
git add .
git commit -m "Save: 暂存"
```
2.创建一个临时测试分支
基于你当前的分支，创建一个新分支专门用来测试集成。
```
# 创建并切换到 temp-test 分支
git checkout -b temp-test
```
3.拉取队友代码并合并
```
git fetch origin
git merge origin/feature/phase01-database
```
4.测试
```
make
run
```
5.测试完删掉 (可选)
测完后，你可以切回你的原分支继续干活，这个临时分支如果不想要了可以删掉。
```
git checkout feature/phase01-business-logic
# 如果刚才测试发现有问题，你可以继续修；如果没问题，就继续开发
```
### 总结

对于你现在的情况，方法一最直接。因为你们属于同一个 Phase 的紧密协作，他的数据层代码本来就是你业务层运行的基础，合并进来是迟早的事

# 八.修改我任务分支的名称

情况一：分支只在本地（还没 Push 过）
如果你刚创建分支，还没推送到 GitHub，只需要一条命令：
```
# 语法：git branch -m 旧名字 新名字
git branch -m feature/old-name feature/new-name
```
（如果你当前已经在这个分支上，直接输入 `git branch -m feature/new-name` 即可）

情况二：分支已经推送到 GitHub（最常见）
因为远程仓库已经有了旧名字的分支，所以不能直接改名，必须执行 、“本地改名 + 删除远程旧分支 + 推送新分支” 的三步走策略。

假设你要把 改为 ：`feature/old-name` `feature/new-name`

第 1 步：重命名本地分支
```
# 1. 先切换到该分支（如果不在的话）
git checkout feature/old-name

# 2. 重命名本地分支
git branch -m feature/new-name
```
第 2 步：删除远程的旧分支
这一步是告诉 GitHub：“把那个旧名字的分支删掉”。
```
git push origin --delete feature/old-name
```
第 3 步：上传新分支并关联
把改好名的新分支传上去，并重新建立关联
```
git push -u origin feature/new-name
```
 ⚠️ 重要提示：通知队友
如果你的队友（协作者）正在旧分支上干活，你改名后他会报错。你需要告诉他执行以下操作来同步：
```
# 队友需要执行的命令：
git fetch origin              # 获取最新变动
git checkout feature/new-name # 切换到新分支
git branch -d feature/old-name # 删除他本地的旧分支（可选）
```

# 九.如果今天开了一个新分支其中包含了队友的代码，但是今天没有写完这个分支，现在我准备关电脑明天在继续写应该这么做

方案一：提交“WIP”代码（推荐，最安全）

这是最稳妥的方法。你可以先把未写完的代码提交（Commit）到本地仓库，甚至推送到远程仓库（Push）。这样你的代码就绝对安全了。
做法：

1.添加到暂存区：
```
git add .
```
2.提交代码（备注注明是未完成）： 使用 `WIP` (Work In Progress) 作为前缀，提醒自己和队友这部分还没写完。
```
git commit -m "WIP: 今天的进度，还没写完，明天继续"
```
3.推送到远程（可选，建议执行）： 如果你的分支只有你一个人在用，推送到服务器是最安全的（防备电脑硬盘暴毙）。
```
git push origin <你的分支名>
```
明天怎么继续？
当你明天打开电脑，想继续写，但又不想在这个“半成品”的提交记录上继续堆砌时，你可以撤销昨天的那个提交，但保留代码修改。

1. 打开电脑，拉取最新代码（如果你换了电脑）。
    
2. 执行以下命令（软重置）：
```
git reset --soft HEAD^
```
解释：这个命令会撤销你昨天的 `commit`，把你昨天写的代码重新放回“暂存区”（绿色状态）。这样看起来就像你昨天根本没提交过一样，你可以继续写，写完后一次性提交一个完整的 commit。

方案二：使用 Git Stash（暂存/储藏）
如果你不想产生一条“垃圾”提交记录，只想把当前工作现场“冻结”起来，可以使用 `stash` 功能。这相当于把代码暂时藏在一个抽屉里。

做法：

1.储藏当前修改：
```
git stash save "下班暂存：未完成的功能X"
```
执行完后，你会发现你的代码回到了你今天修改之前的状态（变干净了），不要惊慌，代码在“抽屉”里。
明天怎么继续？

1. 打开电脑。
    
2. 把代码取出来：
```
git stash pop
```
解释：这个命令会把你昨天存进去的代码恢复到工作区，你就可以接着写了。
注意： Stash 是保存在本地的。如果你的电脑硬盘坏了，或者你不小心删除了 `.git` 文件夹，这些代码就丢了。

