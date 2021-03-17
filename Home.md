# 以下为相较默认配置修改项
## feeds  
### 添加：  
ssr-plus  

## make menuconfig  
### 添加：  
extra-packages  
+ ipv6helper  

luci > theme  
+ luci-theme-material  

luci > applications  
+ luci-app-ntpc - NTP配置  
+ luci-app-syncdial - 多拨  
  
### 删除：  
firmware-format  
+ 仅保留img  

extra-packages  
+ autosamba  

luci > applications  
+ samba - 网络共享存储  
+ vsftpd - 网络共享存储ftp服务器  
+ unblockmusic - 解锁网易云音乐  
+ xlnetacc - 迅雷快鸟  
+ adbyby-plus - 广告屏蔽大师  
+ uugamebooster - UU游戏加速  
+ zerotier - 内网穿透  