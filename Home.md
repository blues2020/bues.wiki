零基础新手节点搭建教程、S‐UI面板自建上网节点、包含多协议应有尽有、一次学会
前言
零基础部署V2Ray（Vmess+Vless）、Xray、SS、Trojan、reality、Hysteria(1+2)、Naive、TUIC、XTLS等协议的节点，并且有后台面板方便查看和设置节点信息，对小白非常友好，请结合以下步骤进行操作。
SSH连接工具
任选其中一个即可
FinalShell(推荐):[FinalShell下载](http://www.hostbuf.com/t/988.html)
MobaXterm:[MobaXterm官网](https://mobaxterm.mobatek.net/)

S-UI面板+节点部署
1、必要更新操作(Debian/Ubuntu)
apt update -y && apt install -y curl socat wget
**注意：**如果是centos系统，则运行yum update -y && yum install -y curl socat wget

2、安装S-UI
感谢alireza0大佬开发如此好用的安装脚本

VERSION=1.3.6 && bash <(curl -Ls https://raw.githubusercontent.com/alireza0/s-ui/$VERSION/install.sh) $VERSION
3、挑选SNI伪装域名（任选一个）

如发现节点不能使用，或延迟显示-1，以下域名请随机挑选用于SNI，直到正常使用即可，或者直接照抄视频中一模一样的域名填写，确保可用
aws.com
bing.com
snap.licdn.com
devblogs.microsoft.com
cdn.bizibly.com
www.apple.com
ts1.tc.mm.bing.net
fpinit.itunes.apple.com
go.microsoft.com
catalog.gamepass.com
gray-config-prod.api.arc-cdn.net
apps.mzstatic.com
tag.demandbase.com
r.bing.com
tag-logger.demandbase.com
cdn-dynmedia-1.microsoft.com
services.digitaleast.mobi
gray.video-player.arcpublishing.com
azure.microsoft.com
beacon.gtv-pub.com
amd.com
面板管理、BBR加速
安装完成后，输入 s-ui 就能看到管理面板，如下图片所示，可以重新查看面板信息
image

重新获取SUI后台访问地址，可输入s-ui运行，再次输入10运行，查看面板参数来确定面板后台地址、管理员登录信息：
image

BBR加速
输入s-ui运行，输入18运行，输入1运行，开启BBR加速，显著提升速度 image