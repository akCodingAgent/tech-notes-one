\# 1. 创建项目目录并进入

mkdir my-project

cd my-project



\# 2. 初始化 Git 仓库

git init



\# 3. 创建初始文件（例如 README）

echo "# My Project" > README.md



\# 4. 添加文件到暂存区并提交

git add README.md

git commit -m "Initial commit"



\# 5. 将本地 main 分支重命名为 main (Git 新版本默认即为 main，旧版本可能是 master)

git branch -M main



\# 6. 关联远程仓库

git remote add origin https://github.com/user/my-project.git



\# 7. 推送主分支到远程

git push -u origin main











\# 1. 确保本地 main 分支是最新的（防止基于旧代码开发）

git pull origin main



\# 2. 基于当前 main 分支创建并切换到新分支 feature/login

git checkout -b feature/login



\# 3. 模拟开发：修改文件或新增文件

echo "Login Module" > login.js

git add login.js

git commit -m "feat: add login module skeleton"



\# 4. 推送新分支到远程

\# -u 参数设置上游跟踪，方便后续直接 git push/pull

git push -u origin feature/login









\# 1. 使用 git worktree 创建一个新的工作目录

\# -b hotfix/typo: 创建名为 hotfix/typo 的新分支

\# ../my-project-hotfix: 新工作区的物理路径（在主项目父目录下）

\# main: 指定新分支基于远程 main 分支的最新状态

git worktree add -b hotfix/typo ../my-project-hotfix origin/main











\# 2. 进入新的工作区目录

cd ../my-project-hotfix



\# 3. 确认当前分支

git branch

\# 输出应显示: \* hotfix/typo



\# 4. 模拟修复 Bug

echo "Fixed typo" >> README.md

git add README.md

git commit -m "fix: correct typo in README"



\# 5. 推送这个小分支到远程

git push -u origin hotfix/typo











\# 1. 回到主工作区（或者任意其他工作区）

cd ../my-project



\# 2. 切换到 main 分支并拉取最新代码（包含刚才推送的 hotfix/typo 的提交记录，如果已合并的话）

git checkout main

git pull origin main



\# 3. 合并 hotfix/typo 分支（如果在 GitHub/GitLab 上通过 PR/MR 合并，则跳过此步，直接拉取）

git merge hotfix/typo



\# 4. 删除远程分支（如果不再需要）

git push origin --delete hotfix/typo



\# 5. 删除本地分支

git branch -d hotfix/typo



\# 6. 移除 worktree 工作区（这会删除 ../my-project-hotfix 目录及其 Git 链接）

git worktree remove ../my-project-hotfix





















