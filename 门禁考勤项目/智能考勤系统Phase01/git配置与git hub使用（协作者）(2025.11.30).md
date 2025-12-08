#第一阶段：准备工作（只需做一次）
1.注册与接受邀请

1.1.注册一个[GitHub 账号](https://github.com/)（如果还没有的话）。
1.2.将你的 GitHub 用户名 或 注册邮箱 发给队长（项目创建者）。
1.3.队长会在仓库设置中邀请你为 Collaborator （协作者）。
1.4关键： 去你的邮箱查收邀请邮件，点击 “View invite” -> “Accept invitation”。只有接受了邀请，你才有权限上传代码

2.在 WSL2 中配置身份
打开你的 WSL2 终端，输入以下两行（替换为你自己的名字和邮箱）：
```
git config --global user.name "你的名字 (拼音)"
git config --global user.email "你的GitHub注册邮箱"
```

3.配置 SSH 密钥 （连接 GitHub 的钥匙）
为了不用每次输密码，你需要配置 SSH。

3.1.生成密钥（在终端输入，一路按回车直到结束）：
```
ssh-keygen -t ed25519 -C "你的GitHub注册邮箱"
```
3.2.查看密钥（复制显示出来的所有内容）：
```
cat ~/.ssh/id_ed25519.pub
```
3.3.添加到 GitHub：

3.3.1.登录 GitHub 网页 -> 右上角头像 -> Settings。
3.3.2.左侧菜单找 SSH 和 GPG keys -> 点击 New SSH key。
3.3.3.Title 随便填（如 ），Key 粘贴刚才复制的那一长串，点击 Add SSH key。`WSL2`

3.4.测试连接
在终端输入：
```
ssh -T git@github.com
```
3.4.1.输入`yes`并回车。
```
```
3.4.2.如果看到 _“Hi xxx！你已成功认证......“_，说明配置成功！
```
```

#第二阶段：下载项目代码（只需做一次）
我们要把项目从云端克隆（下载）到你的电脑上。

1.进入你的工作目录（例如 ）：`~/work`
```
mkdir -p ~/work
cd ~/work
```
2.克隆仓库（请确认队长已经把仓库地址发给你，通常是下面这个格式）：
```
# 注意：这里要用 SSH 地址 (git@github.com 开头)，不要用 HTTPS
git clone git@github.com:Drunk552/SmartAttendance.git
```
3.进入项目文件夹：
```
cd SmartAttendance
```

#第三阶段：日常开发流程（每天重复做）

==这是你以后每天写代码的标准动作，遵循 “拉取 -> 建立分支 -> 写代码 -> 提交 -> 推送” 的五步法。

第 1 步：拉取最新代码 （Pull）

==每次开始工作前，必须先同步队友的代码，防止冲突。
```
# 切换到开发主线
git checkout develop

# 拉取最新代码
git pull origin develop
```

第 2 步：创建你的功能分支 （Branch）

==千万不要直接在 或 分支上修改代码！你需要创建一个属于你的“任务分支”。`main``develop`

```
# 格式：git checkout -b feature/你的功能名称
# 例如：你要负责 UI 层的摄像头显示
git checkout -b feature/ui-camera-display
```

第 3 步：写代码 （Code）
现在你可以打开 VSCode 开始写代码了。
1.修改 文件。`.c / .cpp`
2.编译运行 -> 进行测试。`make``run`

第 4 步：保存修改 （Commit）
==代码写好并测试通过后，保存到本地仓库。
```
# 1. 查看改了哪些文件 (红色表示未添加)
git status

# 2. 添加所有修改
git add .

# 3. 提交并写备注 (备注要清晰，说明你干了什么)
git commit -m "UI: 完成了摄像头画面的实时显示功能"
```

第 5 步：上传到 GitHub （Push）
==将你的分支上传到云端。

```
# 推送当前分支
git push origin feature/ui-camera-display
```
==注意：如果是第一次推这个新分支，终端可能会提示你用 `--set-upstream`，直接复制它提示的那行命令执行即可）

#第四阶段：合并代码 （Pull Request）

==当你完成了某个功能，并且已经 上去后，你需要通知队长把你的代码合并进主线。`git push`

1.打开项目的 GitHub 网页。
2.你会看到一个显眼的绿色按钮 “Compare & pull request”（如果没有，去 “Pull requests” 栏目手动点 “New pull request”）。
3.Base （目标分支）选择 （注意不要直接合到 main）。`develop`
4.Compare （你的分支） 选择 。`feature/ui-camera-display`
5.点击 Create pull request。
6.通知队长：“我代码提交了，去 GitHub 上通过一下。”

#给协作者的特别提示

1.不要上传大文件：项目已经配置了自动忽略 等大文件。如果你引入了新的大型 或 (超过100MB)，请先告诉队长配置 ，否则会上传失败。`tools/ffmpeg``.exe``.lib``.gitignore`
2.遇到冲突怎么办：如果你 时提示 conflict，不要慌，直接找队长一起看，或者把自己的代码备份一下重新拉取。`git pull`
3.保持沟通：每次写代码前，先问一句“你有没有改这个文件？”，可以避免 90% 的冲突。



