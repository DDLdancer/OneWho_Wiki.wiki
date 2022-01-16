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
touch
mkdir
rm
cp
mv
C-c
```  
工具：man tldr

```shell
echo
cat
less
sudo
sudo su
top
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

# 3. 文件系统
根目录？
/usr?
/var?

# 4. 环境变量
which命令

# 5. bashrc
`source`

# 6. 工具
```shell
tmux
fzf
top
```
scp