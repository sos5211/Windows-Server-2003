# Windows-Server-2003
Windows Server 2003
services:
  windows:
    image: dockurr/windows
    container_name: windows
    environment:
      VERSION: "2012"
      DISK_SIZE: "4096G"
      USERNAME: "Administrator"
      PASSWORD: "123456"
      LANGUAGE: "Chinese"
      RAM_SIZE: "3G"
      CPU_CORES: "3"
    volumes:
      - ./windows:/storage
    devices:
      - /dev/kvm
      - /dev/net/tun
    cap_add:
      - NET_ADMIN
    ports:
      - "3389:3389/tcp"
      - "3389:3389/udp"
	  - "22:22"
	  - "8006:8006"
    restart: always
    stop_grace_period: 999999h
	
	2408:8215:471b:47c1:e801:2def:ed02:2d63
	
项目地址：https://hub.docker.com/r/dockurr/windows

github：https://github.com/dashboard
	
sudo su 切换为超级管理员（root用户）
sudo apt update 刷新软件仓库的列表
clear 清空当前终端屏幕
sudo apt install docker.io docker-compose 安装Docker引擎和工具
docker 检查Docker是否安装成功 如果安装成功：显示Docker帮助菜单
mkdir dockercom 创建名为dockercom的文件夹
ls 列出当前目录下的文件和文件夹
cd dockercom 进入刚创建的dockercom目录
nano windows10.yml 创建并编辑文件
sudo docker-compose -f windows10.yml up 根据YAML文件启动容器
