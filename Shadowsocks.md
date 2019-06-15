Shadowsocks搭建，转自秋水前辈：

# Root登录三条命令：
## 第一条命令
`# wget --no-check-certificate -O shadowsocks-all.sh https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks-all.sh`

## 第二条命令
`# chmod +x shadowsocks-all.sh`

## 第三条命令
`# ./shadowsocks-all.sh 2>&1 | tee shadowsocks-all.log`

执行命令后，会提示输入源码语言，密码、端口、及加密方式等（本文端口8989；源码选择的是go语言；加密方式我这里选择aes-256-cfb；）。出现以下表示成功：
`"/etc/sysconfig/iptables" [New] 1L, 67C written
Starting shadowsocks-go (via systemctl):  [  OK  ]
 
Congratulations, Shadowsocks-Go server install completed!
Your Server IP        :  47.74.*.*
Your Server Port      :  8989
Your Password         :  aliyunbaike
Your Encryption Method:  aes-256-cfb
 
Your QR Code: (For Shadowsocks Windows, OSX, Android and iOS clients)
 ss://YWVzLTI1Ni1jZmI6amlheW91MjAxOEA0Ny43NC4xNTEuNzo4OTg5
Your QR Code has been saved as a PNG file path:
 //shadowsocks_go_qr.png
 
Welcome to visit: https://www.xinshouzhanzhang.com/
Enjoy it!`