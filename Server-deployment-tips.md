
* 禁用 selinux
* nginx 即使 root 启动，还是用　 worker user: nginx. 所以需要设置 /home/deploy 的chmod a+rx权限
* yum 自带 certbot 安装包

* 别升级 os， postgresql 官方的 repo 安装很方便
* yum 的 那个 epel -release 和 https://www.postgresql.org/download/linux/redhat/ 能安装 所有我们需要的
* pg gem 需要。libpq-5-devel