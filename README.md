# Git 学习实践报告
一、学习资料来源及链接
本次实践主要参考以下学习资料：
1.  菜鸟教程 Git 基础教程**：https://www.runoob.com/git/git-tutorial.html
2.  廖雪峰 Git 教程**：https://www.liaoxuefeng.com/wiki/896043488029600
3.  GitHub 官方中文文档**：https://docs.github.com/zh/get-started
二、实践流程
1. Git 环境安装与配置
- 下载并安装 `Git for Windows`（版本 2.54.0），安装过程保持默认选项。
- 打开 Git Bash，配置身份信息（与 GitHub 账号绑定的邮箱一致）：
  ```bash
  git config --global user.name "Mycountmxc"
  git config --global user.email "862024685@qq.com"
  2. 本地仓库创建
 
- 在电脑中创建项目文件夹  my-first-project 。
- 进入文件夹并初始化 Git 仓库：bash
cd ~/my-first-project
git init
初始化后生成  .git  隐藏文件夹，本地仓库创建成功。
3. 远程仓库关联与代码推送
- 注册 GitHub 账号，创建公开仓库  test-upload 。
- 关联本地仓库与远程仓库：bash
git remote set-url origin https://github.com/Mycountmxc/test-upload.git
- 完成本地提交后，执行  git push -u origin main ，将代码推送到远程仓库。
三、提交记录说明
提交次数 提交信息 主要内容 
1 第一次提交：创建基础文件 创建  readme.txt ，写入仓库基础说明 
2 第二次提交：添加示例代码 新增  hello.py  示例文件，补充 Git 常用命令说明 
3 第三次提交：补充实践问题记录 在  readme.txt  中添加实践过程中遇到的问题及解决方法 
4 第四次提交：添加README.md 创建本文件，整理完整实践报告 
四、遇到的问题及解决方法
问题1：Git 身份配置命令执行后， git config --list  看不到  user.name  和  user.email 
- 问题描述：输入  git config --global user.name"Mycountmxc"  后，配置未生效，查看列表无对应信息。
- 原因分析：命令中  user.name  和  "Mycountmxc"  之间缺少空格，Git 无法识别配置项。
- 解决方法：修正命令格式，添加空格重新配置：bash
git config --global user.name "Mycountmxc"
git config --global user.email "862024685@qq.com"
配置后再次查看列表，信息成功显示。
问题2：执行  git remote add origin  时提示  error: remote origin already exists 
- 问题描述：多次尝试关联远程仓库，均提示远程仓库别名  origin  已存在。
- 原因分析：之前的操作已经关联过一次远程仓库，重复执行添加命令导致报错。
- 解决方法：使用  set-url  命令更新远程仓库地址，无需删除旧关联：bash
git remote set-url origin https://github.com/Mycountmxc/test-upload.git
更新后通过  git remote -v  验证，关联成功。
五、Git 学习心得
通过本次实践，我完整掌握了 Git 从安装配置到本地仓库管理、再到与 GitHub 远程仓库交互的全流程，对版本控制的核心思想有了清晰的理解。
我学会了使用  init / add / commit / push  等基础命令管理代码版本，理解了提交记录的作用，也体会到了规范提交信息的重要性。同时，在排查命令格式错误、远程仓库关联失败等问题的过程中，我也学会了如何阅读 Git 报错信息并定位问题，这些经验对后续的开发协作非常有帮助。



