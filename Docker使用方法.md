> 目前对Anne稳定分支和测试分支做了2个dockerhub镜像
# 前言
为了降低Linux使用门槛，特地做了这两个镜像方便有兴趣开服的玩家开自己的服，而且方便一次创建多个房间，而且这个镜像也可以在windows电脑上使用，就很方便的可以实现本地100tick插件，自己客户端也不用安装插件，可以很方便进带VAC的服务器。
## 拉取镜像
ssh进入Linux服务器后，用root用户输入拉取镜像命令
拉取**无数据分支**镜像命令为：
`docker pull morzlee/anne:latest`

## 启动命令
下载完镜像后就可以用启动命令启动容器了。
`docker run --net=host -m 512m  -e TZ=Asia/Shanghai -e password="123456" -e steamgroup="25622692,1895850,26419628,883,2100201" -e PORT=2333 -e MAP="c2m1_highway" -e REGION=255 -e plugin="anne" -e steamid="STEAM_1:1:121430603" -v "/keep/map":"/map"  --name anne --restart=always morzlee/anneserver:stable &`
如果想开多个服务器。只需要更改PORT和--name的值就可以了
其中:
--net=host代表和服务器使用同一ip，不过桥接网络
-m为限制服务器内存使用，可以去掉
TZ为服务器时区
password为你的rcon密码
steamgroup为你想绑定的组
PORT为你想用的服务器端口
MAP为服务器启动的初始地图
REGION为服务器所在区域，255代表世界
plugin为插件类型，本docker只有anne插件，写不写无所谓
steamid为管理员id，方便管理员使用管理员命令
-v 的是服务器文件夹映射到docker内文件夹，方便加入三方图，:号前面的代表linux路径，后面的代表容器内路径，后面的不要改，前面的可以改为你方便操作的文件夹
--name 表示容器名字，随便你改
--restart=always 表示启动docker后会自动启动容器
morzlee/anneserver:stable 镜像名字，如果是测试分支要改成morzlee/anneserver:test
& 代表后台运行
输入完成后关闭这个ssh连接再次重新连接到服务器。
创建三方图文件夹
`mkdir /keep/map`

## 服务器名字进行更改
首先你得进入到容器内，才能对容器内内容进行修改。
进入容器命令：
`docker exec -ti -u root anne bash`
其中anne为你想操作的容器名字
然后修改服务器名字
`nano l4d2/left4dead2/addons/sourcemod/configs/hostname/hostname.txt`
改你想启动的端口，然后再改你想要的服务器名字

## 防火墙放行
目前各大云厂商基本有2层防火墙，第一层在云服务器操控页面进行放行，请自行搜索。
其次是Linux操作系统的防火墙，大部分用的都是iptables
例如要放行8888端口
iptables -I INPUT -p tcp --dport 2333 -j ACCEPT
iptables -I INPUT -p udp --dport 2333 -j ACCEPT
也可以用分号来放行多个连续端口
iptables -I INPUT -p tcp --dport 2330:2350 -j ACCEPT
iptables -I INPUT -p udp --dport 2330:2350 -j ACCEPT
这个只能不重启使用，想要重启后依然放行端口，安装iptables-persistent

apt-get install iptables-persistent
保存规则持续生效

netfilter-persistent save
netfilter-persistent reload

你本地使用也需要2个放行，还需要你有公网ip地址。
1、在路由器打开端口转发，把wan的端口转发到你电脑的端口。
2、在windows防火墙中，自己加入防火墙规则，放行tcpudp对应端口
