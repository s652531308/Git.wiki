# 在windows上安装Git  
在Windows上安装Git，可以从Git官网直接下载[安装程序](https://git-scm.com/downloads)，（网速慢的同学请移步国内镜像），然后按默认选项安装即可。  
  
安装完成后，在开始菜单里找到“Git”->“Git Bash”，蹦出一个类似命令行窗口的东西，就说明Git安装成功！  
  
安装完成后，还需要最后一步设置，在命令行输入： (用了`git config`命令的`--global`参数,表示你这台机器上所有的Git仓库都会使用这个配置，当然也可以对某个仓库指定不同的用户名和Email地址。)   
  
`$ git config --global user.name "Your Name"`   
//  _“$”不用输入，Your Name处填写自己想要指定的用户名_  
  
`$ git config --global user.email "Your email"`    
//  _Your email处填写自己想要指定的账号_

  

