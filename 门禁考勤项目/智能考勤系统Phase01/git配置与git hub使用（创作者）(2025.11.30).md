#第一阶段：准备工作

在 WSL2 终端中执行以下步骤。

1.配置你的身份
Git 需要知道是谁在提交代码。请将下面的内容替换为你自己的 GitHub 用户名和邮箱：
```
git config --global user.name "git hub账号名称"         # 例如: "Zhang San"
git config --global user.email "你的邮箱"   # 例如: "zhangsan@example.com"
```

2.配置 SSH Key （连接 GitHub 的钥匙）
为了避免每次上传代码都要输入密码，我们需要配置 SSH 密钥。

2.1生成密钥：在终端输入以下命令，然后一路按回车（不需要设密码）：
```
ssh-keygen -t ed25519 -C "你的邮箱"
```
2.2查看密钥：输入以下命令，然后复制显示出来的所有内容（以 开头的那一长串）：`ssh-ed25519`
```
cat ~/.ssh/id_ed25519.pub
```
2.3添加到 GitHub：

2.3.1登录 GitHub 网页。
2.3.2点击右上角头像 -> 设置 -> SSH 和 GPG 键。
2.3.3点击 New SSH key。
2.3.4Title 随便填（例如 ），Key 粘贴刚才复制的内容，点击 Add SSH key。

#第二阶段：初始化工程 & 忽略垃圾文件

这一步非常关键，我们要防止 Git 把编译生成的垃圾文件（如 文件夹）也上传上去。（build）

1.初始化 Git 仓库
```
cd ~/work/SmartAttendance  # 进入工程根目录
git init                   # 初始化，让 Git 开始管理这个文件夹
```
2.创建 文件 (关键！).(gitignore)

2.1.我们要创建一个黑名单文件，告诉 Git 忽略哪些文件。在终端执行：
```
touch .gitignore
nano .gitignore
```
2.2.在编辑器中粘贴以下内容（这是 C++/CMake 项目的标准配置）：
```
# 忽略编译生成目录
build/
bin/
lib/

# 忽略系统文件
.DS_Store

# 忽略 VSCode 配置 (可选，如果你想保留个人配置就删掉这行)
.vscode/

# 忽略 CMake 临时文件
CMakeCache.txt
CMakeFiles/
cmake_install.cmake
Makefile
```
![](assets/git配置与git%20hub使用（创作者）(2025.11.30)/file-20251201164420461.png)
==^ 表示键盘的ctrl键，比如^ Exit就表示按下键盘的ctrl键加x键表示Exit==

#第三阶段：执行 Git Flow 分支模型

任务书要求遵循 Git Flow，我们手动创建这些分支结构。
1.建立主分支 （main） 并提交第一次代码
目前处于默认分支（通常叫 master 或 main）。我们将现有代码作为初始版本提交。
```
# 将当前分支重命名为 main (符合现代规范)
git branch -M main

# 添加所有文件到暂存区 (除了 .gitignore 里忽略的)
git add .

# 提交代码到本地仓库
git commit -m "Initial commit: 项目框架搭建完成 (Epic 1)"
```
2.建立开发分支 （develop）
develop是日常开发的主干分支。
```
git branch develop
```
3.建立功能分支（feature/phase01-framework）
任务书要求我们在功能分支上开发。虽然我们已经写完了框架代码，但为了符合流程，我们还是补全这个动作。
```
# 创建并切换到功能分支
git checkout -b feature/phase01-framework

# (假装我们在开发...) 
# 由于代码已经写好了，我们可以再次确认提交
git add .
git commit --allow-empty -m "Finish: 完成 Epic 1 框架集成与编译通过"
```

#第四阶段：上传到 GitHub

1.在 GitHub 上创建新仓库

1.1.登录 GitHub，点击右上角的 **+** 号 -> New repository。
1.2.Repository name 填写 。`SmartAttendance`
1.3.Description 选填（例如：智能考勤系统 WSL2+LVGL+OpenCV）
1.4.Public/Private 根据需要选择。
1.5.不要勾选“Add a README file” 或 “.gitignore”（因为我们在本地已经做好了）。
1.6.点击 Create repository。

2.关联并推送代码

在 GitHub 页面创建成功后，你会看到一堆代码提示。找到 SSH 选项卡（不是 HTTPS），复制 那一行。git remote add origin...
回到你的 WSL2 终端执行：
```
# 1. 关联远程仓库 (请替换为你自己的仓库地址)
git remote add origin git@github.com:你的用户名/SmartAttendance.git

# 2. 推送 main 分支
git push -u origin main

# 3. 推送 develop 分支
git push origin develop

# 4. 推送当前的功能分支
git push origin feature/phase01-framework
```

#常用命令速查表 (日常开发用)
以后你每天开发时，只需要重复以下流程：
1.开始工作前：
```
git pull origin develop   # 拉取最新代码
git checkout -b feature/你的新功能名称  # 创建新功能分支
```
2.开发过程中（保存进度）:
```
git status                # 查看修改了哪些文件
git add .                 # 添加所有修改
git commit -m "描述你改了什么"  # 提交
```
3.完成工作后：
```
git push origin feature/你的新功能名称  # 推送到 GitHub
```

#验证连接
```
ssh -T git@github.com
```

#注意事项

 GitHub 的单文件上传 不能超过100MB 限制。
 这些大型二进制文件（`.exe`）通常不应该直接放入 Git 版本控制中，尤其是像 ffmpeg 这样的通用工具。
 
 解决方法
我们需要把这些大文件从 Git 的提交记录中彻底移除，然后重新提交。

==方案一

1.从暂存区和历史中移除大文件

在终端中执行以下命令（注意：这会删除最近一次提交中的这些文件记录，但不会删除你本地的物理文件，为了保险起见，你可以先把 `tools/ffmpeg` 文件夹备份到别的地方，比如桌面上）：
```
# 1. 撤销最近一次的 commit（软撤销，保留代码修改）
git reset --soft HEAD~1

# 2. 从暂存区移除 ffmpeg 文件夹（不再追踪它）
git rm -r --cached tools/ffmpeg

# 3. 检查一下状态，确认 ffmpeg 相关文件变成了 "Untracked"（红色）
git status
```
2.配置 .gitignore 忽略这些文件

既然这些文件太大了传不上去，我们就告诉 Git 以后直接无视它们。
打开 `.gitignore` 文件：
```
nano .gitignore
```
在文件末尾添加一行：
```
# 忽略 ffmpeg 工具包（太大了）
tools/ffmpeg/
```
保存并退出 (`Ctrl+O` -> `Enter` -> `Ctrl+X`)。
3.重新提交并推送
现在，我们重新打包剩下的代码（不含大文件）并上传。

```
# 1. 重新添加所有文件（这时 Git 会自动忽略 tools/ffmpeg）
git add .

# 2. 重新提交
git commit -m "Initial commit: 项目框架搭建完成 (Epic 1) - 移除大文件"

# 3. 再次尝试推送到 GitHub
git push -u origin main
```

==方案二

当你在最近的操作中删除了大文件，但这些大文件依然存在于你之前的历史提交记录（History Commit）中。当你执行 时，Git 会尝试把从项目开始到现在的所有历史记录都传上去，GitHub 检测到历史记录里包含大文件，所以依然会全盘拒绝。

针对项目刚起步的情况，最快、最彻底的解决办法是 “重生大法”：重建本地 Git 仓库**。这会清除所有的历史包袱，只保留当前干净的代码。
请按照以下步骤作（放心，这不会删除你的代码文件，只会删除 Git 的记录）：

1.删除旧的 Git 仓库记录
在终端中执行：
```
# 删除 .git 文件夹（这是 Git 的大脑，删了它就相当于重置了）
rm -rf .git
```
2.重新初始化
```
# 1. 重新初始化 Git
git init

# 2. 确保主分支名为 main
git branch -M main
```
3.检查忽略规则（关键！）
在重新提交前，必须确保 里真的有那个大文件夹。`.gitignore`
```
# 查看文件内容
cat .gitignore
```
4.重新提交干净的代码
```
# 1. 添加所有文件
# 因为有 .gitignore，Git 这次会自动无视 tools/ffmpeg 文件夹
git add .

# 2. 提交
git commit -m "Initial commit: 项目框架搭建完成 (Epic 1)"
```
5.强制推送到 GitHub
```
# 1. 重新关联远程仓库
git remote add origin git@github.com:Drunk552/SmartAttendance.git

# 2. 强制推送（加上 --force 覆盖远程可能存在的任何混乱记录）
git push -u origin main --force
```


