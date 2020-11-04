* 禁用 selinux
* nginx 即使 root 启动，还是用　 worker user: nginx. 所以需要设置 /home/deploy 的chmod a+rx权限
* yum 自带 certbot 安装包