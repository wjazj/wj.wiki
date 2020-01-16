
1.切换管理员权限：su root
2.yum 源准备,进行更新：yum sudo yum -y update 该 -y 标志用于提醒系统正在进行更改，免去终端提示我们要确认再继续
3.安装python3: 3.1安装EPEL：sudo yum -y install epel-release更新广库源
3.2安装python3.6：sudo yum -y install python36
	          3.3查看安装情况：python3.6 -V
	          3.4安装pip：sudo yum -y install python36-pip
