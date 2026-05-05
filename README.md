本仓库备份了在 docker 18.03.0 环境下，让容器访问 GPU 的驱动插件 nvidia-docker2.zip

使用时先安装 docker ，再解压 zip 包，执行 yum localinstall *.rpm 即可

NVIDIA-Linux-x86_64-575.57.08.run 是 NVIDIA A10 AUDA 12.9 版本下的 Linux x86_64 位 英伟达显卡驱动文件

<hr>

nvidia-container-toolkit.repo  是国内(CN)可访问到的，较新版软件系统环境下让容器访问 GPU 的二代显卡插件驱动

另外四个 rpm 包是截止2026年5月的 nvidia-container-toolkit.repo 可下载到的包，做一个备份