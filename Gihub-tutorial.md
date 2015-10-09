1.	msysgit是Git for Windows版，其Home Page为：http://msysgit.github.io/ 
2.	安装完成后, 启动Git Bash 设置名字和邮件
 git config --global user.name "your name"
 git config --global user.email "your email address" 

3、生成Public/Private RSA Key
        命令格式：    ssh-keygen -C "your email address" -t rsa

4、将Public Key告知Github
        请首先注册一个github账号，Home Page：https://github.com/ 。然后进入Account Settings页面，打开SSH Keys，点击“Add SSH Key”。打开id_rsa.pub，把里面的内容全部Copy到Key对应的输入框内，点击“Add Key”。

5. 添加id_rsa 文件
ssh-add id_rsa
出现 Could not open a connection to your authentication agent
执行 eval `ssh-agent`
测试 ssh –T git@github.com


常用命令
git init
git clone git@github.com:raintian/gitRepos.git 
git branch  //local branch
git branch –a  //all branch
git checkout origin/gh-pages                      //detached HEAD
git checkout -b gh-pages origin/gh-pages        //new local
