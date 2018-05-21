1、问题现象
vSphere client 部署OVF模板时出错，提示“设置5配置XXXX”；
vSphere client 部署OVF模板时出错，提示“设置7配置XXXX”

2、解决办法
在workstation下删除虚拟机中多余的硬件设备（声卡、USB），重新导出OVF模板