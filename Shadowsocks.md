Shadowsocks搭建，转自秋水前辈，一共三条命令：

# Root登录三条命令：

- 地址：[阿里云【海外节点】ECS云服务器优惠](https://promotion.aliyun.com/ntms/yunparter/invite.html?userCode=r3yteowb)

## 第一条命令
`# wget --no-check-certificate -O shadowsocks-all.sh https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks-all.sh`

## 第二条命令
`# chmod +x shadowsocks-all.sh`

## 第三条命令
`# ./shadowsocks-all.sh 2>&1 | tee shadowsocks-all.log`

执行命令后，会提示输入源码语言，密码、端口、及加密方式等（本文端口8989；源码选择的是go语言；加密方式我这里选择aes-256-cfb；）。

出现下图代码块，证明安装成功：
![Shadowsocks安装成功](https://s2.ax1x.com/2019/06/16/VTFhwV.png)
