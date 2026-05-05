本仓库备份了用于让 docker 容器访问 英伟达GPU 的两个大版本驱动

<hr>

当你使用 CentOS 7 部署 docker 时，需要安装 docker 18.03.0 这个固定版本

随后解压 nvidia-docker2.zip 得到旧版驱动(第一代驱动)

将 zip包 内的 rpm 包放到一个路径下，执行 yum localinstall *.rpm 即可

<hr>

nvidia-container-toolkit.repo 是国内(CN)可访问到的，让容器访问 GPU 的二代显卡驱动yum仓库

nvidia-container-toolkit-geekery下是截止2026年5月 nvidia-container-toolkit.repo 仓库中可下载到的所有包，做一个备份

如果未来 nvidia-container-toolkit.repo  不再可用，则可以用来做 yum 本地源安装

<hr>

NVIDIA-Linux-x86_64-575.57.08.run 是 Linux x86_64 位 NVIDIA A10 AUDA 12.9 版本下的英伟达显卡驱动文件
