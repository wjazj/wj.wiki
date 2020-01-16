1. 登录ssh远程连接（hostname:192.168.31.16;username:root;password:admin）
1. mkdir filename 新建一个目录
1. 在当前目录下输入 git clone url(仓库地址)
1. 查看当前目录，仓库文件是否克隆成功 命令：ls
1. 开放端口:
> * vim run.py 打开文件;按i进行编辑，括号中输入 ("0.0.0.0",5000)
> * 保存文件 输入“:”符号，输入“wq!”wq!为保存文件并退出
6. python3运行程序，命令:a.python3 run.py；b.nohup python3 run.py &
7. 浏览器中输入地址，显示运行页面
8. 结束进程：使用a命令时，ctrl+c结束进程；使用b命令时，结束时要用pkill python3 命令结束进程