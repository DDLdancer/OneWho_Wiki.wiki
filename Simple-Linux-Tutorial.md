# 1. 远程登陆
首先根据自己当前电脑的平台我们要选择打开对应终端, 省略...  
成功打开终端之后，我们就可以输入命令了.  
使用ssh 命令的基本语法为(在自己的笔记本上执行)  
`ssh username@server`  
其中username 是自己在目的主机的用户名，server 是IP 地址或域名.  
例如在我们自己的onewho内网, 要登陆ip地址为192.168.1.101的树莓派, 登录用户ubuntu, 可以使用命令:  
`ssh ubuntu@192.168.1.101`  
  
第一次登录系统会警告你是否将远程主机添加到known hosts 列表，输入yes 确认。  
之后就是输入密码的区域了，输入自己的密码，然后按Enter 键继续。注意：输入密码的时候屏幕上不会提示任何东西，好像卡住了一样。这实际是安全保护措施，即输入密码时看不到反馈。用户只需要正常输入即可。如果输入错误，建议长时间按住Backspace删掉再重新输入。  
  
如果是第一次登录，服务器会要求你改掉初始的密码，此时按照提示进行操作即可。注意输入密码的顺序为：当前密码-> 新密码-> 重复新密码。即第一个输入的密码是当前的旧密码。  
  
![login](https://github.com/DDLdancer/OneWho_Wiki/blob/main/image/Login.PNG)  
到这里就已经成功登录了  

# 2. 基础工具
directory command
```shell
ls
ls -a
ls -l
cd
pwd #present working directory
touch #创建文件
mkdir #创建目录
rm #remove删除
cp #copy
mv #move移动
```  
工具：
```shell
man #官方文档,适合查找
tldr #too long don't read
```

```shell
echo 
cat #打印文件内容
less #大堆输出看着干净
sudo #核武器
sudo su
``` 

```shell
ubuntu@ubuntu:~$ echo hello > hello.txt
ubuntu@ubuntu:~$ cat hello.txt
hello
ubuntu@ubuntu:~$ cat < hello.txt
hello
ubuntu@ubuntu:~$ cat < hello.txt > hello2.txt
ubuntu@ubuntu:~$ cat hello2.txt
hello

ls -al | grep rc
```

• TAB：命令补全，Shell 会根据可用的命令或文件路径自动将其补全。如果候选不唯一时，再按一下TAB 会显示所有的可能补全方式。  
• Ctrl+C：向当前正在程序发送中断信号，迫使程序停止  
• Ctrl+W：删除光标前一个单词。还在不停按Backspace 吗？试试Ctrl+W 吧。  
• Ctrl+D：向命令行输入终止符EOF，有时候我们也用^D 来表示终止符。  
• Ctrl+A：将光标移动到行首。  
• Ctrl+E：将光标移动到行尾。  
• Alt+F：将光标向右移动一个单词。  
• Alt+B：将光标向左移动一个单词。  
• 方向键的上和下/Ctrl-n & Ctrl-p：查看命令历史的前一个/后一个指令。  
• Ctrl+R：逆向查找历史执行过的命令。非常常用。  
  
# 3. 文件系统
根目录？
/usr?
/var?

# 4. 环境变量
shell中储存系统与当前运行信息的
env 查看变量  
重要变量:  
USER  
HOME  
PWD  
ROS相关  
系统是如何找到可执行文件的
PATH  

# 5. bashrc
`source`
export

# 6. 工具
```shell
tmux #多开窗口以及防断开
fzf #文件查找工具以及C-r最佳替代
top #CPU,内存查看与管理
```
scp #与本机传输文件

# 7. 编译运行 or apt-get
C：源码文件->二进制文件
python: 源码文件+python程序直接执行