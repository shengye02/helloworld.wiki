# Aria2 简单配置
	控制命令如下
	启动：service aria2 start
	停止：service aria2 stop
	重启：service aria2 restart
	查看状态：service aria2 status
	配置文件：/root/.aria2/aria2.conf 

	vi /root/.aria2/aria2.conf

	Aria2 无法下载磁力链接、BT种子和速度慢的解决方案
	https://p3terx.com/archives/solved-aria2-cant-download-magnetic-link-bt-seed-and-slow-speed.html

	Telegram Bot 控制 Aria2 下载并自动上传到 Google Drive、OneDrive
	含有一键安装Aria2 
	https://p3terx.com/archives/aria2-telegram-bot-automatically-uploads-to-google-drive-onedrive.html

###	centos 一键安装 Aria2 &管理脚本
	https://blog.csdn.net/shaozuo133/article/details/79060541
	
###	一个Aria2新的更好用的Web前端：AriaNg安装教程
	https://www.moerats.com/amp/255/

###	2分钟教程Aria2+AriaNg：搭建一个下载速度超过迅雷的下载器
	https://haokan.baidu.com/v?pd=wisenatural&vid=10925182370876880186

###	Ubuntu18.10下搭建Aria2+Aria-Ng下载
	https://www.jianshu.com/p/3bb3b025aa28

###	使用Aria2+Aria2Ng+OneIndex+OneDrive建立不限流量/离线BT下载/在线观看网盘
	https://www.moerats.com/archives/700/

###	一个Aria2新的更好用的Web前端：AriaNg安装教程
	https://www.moerats.com/amp/255/

###	centos 一键安装 Aria2 &管理脚本
	https://www.cnblogs.com/kjcy8/p/11572804.html

###	centos 一键安装 Aria2 &管理脚本
	https://www.icode9.com/content-3-464768.html

###	自建BT下载一键搭建Aria2+Aria2Ng+OneIndex
	爱游博客 2019年4月1日11:09:00 5 12,549 1527字阅读5分5秒
	https://www.vipiu.net/archives/2019/04/01/1377.html
	
		#===============================================
	
	Centos7下安装Aria2教程 之 Aria2 一键安装管理脚本
	shaozuo133 2018-01-15 02:38:51  14081  收藏 2
	Centos7下安装Aria2教程 之 Aria2 一键安装管理脚本
	转载文章 秋季雨纷纷 来源：BT/种子/磁力链接下载工具 —— Aria2 一键安装管理脚本 3个月前 (10-05) 1449次浏览 0个评论
	系统要求
	CentOS 7+ / Debian 6+ / Ubuntu 14.04 +

	推荐 Debian 7 x64，这个是我一直使用的系统，我的脚本在这个系统上面出错率最低。

	注意：本脚本只是安装Aria2后端，安装后默认会启动，但是还需要前端面板配合使用，如 Aria2 Web UI 或 AriaNG，教程看这里：https://doub.bid/all-one/#BT、磁力链接下载 相关教程

	注意：CentOS6 因为源没有 Aria2包，所以不支持安装Aria2，请更换 CentOS7 或其他系统（推荐Debian 7 x64）！

	脚本版本
	Ver: 1.0.4

	安装步骤
	执行下面的代码下载并运行脚本。


	wget -N --no-check-certificate https://softs.fun/Bash/aria2.sh && chmod +x aria2.sh && bash aria2.sh

	# 如果上面这个脚本无法下载，尝试使用备用下载：
	wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubi/doubi/master/aria2.sh && chmod +x aria2.sh && bash aria2.sh
	运行脚本后会出现脚本操作菜单，选择并输入 1 就会开始安装。

	使用说明
	进入下载脚本的目录并运行脚本：


	./aria2.sh
	然后选择你要执行的选项即可。


	Aria2 一键安装管理脚本 [vx.x.x]
	-- Toyo | doub.bid/shell-jc4 --

	0. 升级脚本
	————————————
	1. 安装 Aria2
	2. 卸载 Aria2
	————————————
	3. 启动 Aria2
	4. 停止 Aria2
	5. 重启 Aria2
	————————————
	6. 修改 配置文件
	7. 查看 日志信息
	————————————

	当前状态: 已安装 并 已启动

	请输入数字 [0-7]:
	其他操作
	启动：service aria2 start

	停止：service aria2 stop

	重启：service aria2 restart

	查看状态：service aria2 status

	配置文件：/root/.aria2/aria2.conf （配置文件包含中文注释，但是一些系统可能不支持显示中文）

	默认密匙：doub.bid

	下载目录：/usr/local/caddy/www/aria2/Download

	其他说明
	注意：本脚本只是安装Aria2后端，安装后默认会启动，但是还需要前端面板配合使用，如 Aria2 Web UI 或 AriaNG，教程看这里：https://doub.bid/all-one/#BT、磁力链接下载 相关教程

	提示wget: unknown host “softs.fun” 之类的错误
	这是无法解析我的域名，多半是DNS的问题，请更换DNS为谷歌DNS(以下两行一起复制 一起执行)。


	echo -e "nameserver 8.8.8.8
	nameserver 8.8.4.4" > /etc/resolv.conf
	提示 wget: command not found 的错误
	这是你的系统精简的太干净了，wget都没有安装，所以需要安装wget。


	### CentOS系统:
	yum install -y wget

	### Debian/Ubuntu系统:
	apt-get install -y wget
	升级脚本
	升级脚本只需要运行脚本，然后选择并输入 0 回车即可，会自动检测最新版本并下载，当然重新下载脚本文件也可以，会自动覆盖原文件。



	----------------------------------------------------------------------
#   Proxyer：一款简单且带Web面板的内网穿透工具
	https://www.moerats.com/archives/1026/

	export PROXYER_PUBLIC_HOST=195.123.212.102  docker-compose up -d
	服务器
	http://195.123.212.102:6789/static/set_password.html
	Asb12plus

	客户端
	./proxyer
	/home/shen/proxyer/proxyer
	Device: 982-145-250
	Open the url in browser: http://127.0.0.1:9876/

	docker-compose up -d
##  docker-compose stop可以停止服务

	https://aisoa.cn/post-2914.html

	khvysofq/proxyer
	https://github.com/khvysofq/proxyer
	Proxyer安装使用教程
	https://gitee.com/guangleihe/proxyer/wikis/%E6%9C%8D%E5%8A%A1%E5%AE%89%E8%A3%85%E6%95%99%E7%A8%8B
