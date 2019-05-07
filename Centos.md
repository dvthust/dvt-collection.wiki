### Useful
* [COMPLETE NEWBIE GUIDE TO BUILD CENTOS SERVER TO HOST WEBSITES](http://www.servermom.org/complete-newbie-guide-to-build-centos-server-to-host-websites/)
* [20 TOP MOST USED & COMMON SSH COMMANDS](http://www.servermom.org/top-most-used-common-ssh-commands/56/)
* [USING PUTTY TO SSH TO YOUR SERVER FROM WINDOWS](http://www.servermom.org/using-putty-to-ssh-to-your-server-from-windows/46/)
* [Connecting to Your Linux Instance from Windows Using PuTTY](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html)
* [Zipping and Unzipping Files under Linux](https://www.cyberciti.biz/tips/how-can-i-zipping-and-unzipping-files-under-linux.html)
* [Howto use multiple SSH keys for password less login](https://www.cyberciti.biz/tips/linux-multiple-ssh-key-based-authentication.html)
* [Chống download file video trên web cơ bản bằng HLS, kết hợp với Laravel](https://kipalog.com/posts/Chong-download-file-video-tren-web-co-ban-bang-HLS--ket-hop-voi-Laravel)
* [Ghi chép về Live stream sử dụng Open sources](https://github.com/hoangdh/ghichep-StreamingVideo)
* [Hướng Dẫn Sử Dụng VPS Và VPSSIM (A => Z)](https://vpssim.vn/bat-dau-su-dung-vpssim)
* [CWP – CONTROL PANEL QUẢN TRỊ MÁY CHỦ CHO NEWBIE](https://thachpham.com/tools/cwp-control-panel-quan-tri-may-chu-cho-newbie.html)
* [Rsync – Công cụ đồng bộ dữ liệu hiệu quả](https://hocvps.com/rsync/)
* [Apache Vs NGINX – Which Is The Best Web Server for You?](https://serverguy.com/comparison/apache-vs-nginx/)

### Command
* uname -a : command will display your Linux system’s OS type. This is the universal command and it will work on almost all Linux/Unix operating systems.
* cat /etc/centos-release : Command to check centOS version

### Tutorial
* [How to open a port in the firewall on CentOS or RHEL](http://ask.xmodulo.com/open-port-firewall-centos-rhel.html)
* [SSH Passwordless Login Using SSH Keygen in 5 Easy Steps](https://www.tecmint.com/ssh-passwordless-login-using-ssh-keygen-in-5-easy-steps/)
* [Hướng dẫn sử dụng Iptables](https://hocvps.com/iptables/)
* [How to Setup an Email Server on CentOS 7](ssllabs.com/ssltest/analyze.html?d=kshowhd.net&latest)
* [Setup Mail Server using Postfix, Dovecot and SquirrelMail in CentOS](https://www.ostechnix.com/setup-mail-server-using-postfixdovecotsquirrelmail-in-centosrhelscientific-linux-6-3-step-by-step/)
* [Sử dụng file .htaccess để block Bots và ban địa chỉ IP](https://www.haonguyen.com/chia-se/kien-thuc/su-dung-htaccess-de-block-bots-va-ip.html)
* [Block IP Address](https://htaccessbook.com/block-ip-address/)
* [Iptables Essentials: Common Firewall Rules and Commands](https://www.digitalocean.com/community/tutorials/iptables-essentials-common-firewall-rules-and-commands)

### Issue
* [Home How To GuideHow to Resolve Another app is currently holding the yum lock; waiting for it to exit… How to Resolve Another app is currently holding the yum lock; waiting for it to exit… ](http://www.ehowstuff.com/how-to-resolve-another-app-is-currently-holding-the-yum-lock-waiting-for-it-to-exit/)
* [How To Enable Or Disable SELinux In CentOS/RHEL 7](https://www.rootusers.com/how-to-enable-or-disable-selinux-in-centos-rhel-7/)

### Config var/lib/pgsql/9.4/data/pg_hba.conf: 
* IPv4 local connections:
* host    all             all             127.0.0.1/32            ident
* host all all 192.168.1.0/24 md5
* host all all 222.254.34.0/24 md5
* Mở port để không bị chặn bởi firewall server: nano /etc/sysconfig/iptables -> After that : service iptables restart
* Centos warning: setlocale: LC_CTYPE: cannot change locale (UTF-8): No such file or directory : [Solved](https://gist.github.com/ibrahimlawal/bfec7092cb64d46d8f9d1fd2c0c3d9c8)
* [PermitRootLogin is without effect if the AllowUsers directive is used. ](https://superuser.com/questions/424257/sshd-config-allowusers-should-root-be-allowed/424259)
* [laravel the requested url was not found on this server](https://stackoverflow.com/questions/28242495/laravel-the-requested-url-was-not-found-on-this-server)
* [How To Enable Or Disable SELinux In CentOS/RHEL 7](https://www.rootusers.com/how-to-enable-or-disable-selinux-in-centos-rhel-7/) - (laravel.log Permission denied)


# Centos 7
* [How to Enable IPv6 on Droplets](https://www.digitalocean.com/docs/networking/ipv6/how-to/enable/)
* [How To Install and Use Docker on CentOS 7](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-centos-7)
* [How To Add Swap on CentOS 7](https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-centos-7)

### pgsql
* [How to Install PostgreSQL 9.4 on CentOS/RHEL 7/6/5 and Fedora 21/20/19](https://tecadmin.net/install-postgresql-on-centos-rhel-and-fedora/)
* [How to upgrade postgresql 8.4 to 9.4](http://dba.stackexchange.com/questions/98144/how-to-upgrade-postgresql-8-4-to-9-4)[How To Install and Use PostgreSQL on CentOS 6](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-centos-6)
* 

### Create my own new VPS Centos 7 Step 
* Tạo mới VPS Centos 7 Vultr -> Đổi pass user root -> Tạo thêm user mới -> Set quyền cho user mới (/usr/sbin/visudo) -> Change SSH default port and disable root login, setup login via ssh public key without password (nano /etc/ssh/sshd_config
)
* Install Apache web server on CentOS : yum install httpd
-> [How to install Apache, PHP 7.2 and MySQL on CentOS 7.4 (LAMP)](https://www.howtoforge.com/tutorial/centos-lamp-server-apache-mysql-php/)
* [HOW TO INSTALL AND SETTING UP VSFTPD ON CENTOS SERVER](http://www.servermom.org/how-to-install-and-setting-up-vsftpd-on-centos-server/535/)
$ yum install vsftpd
$ systemctl start vsftpd
$ systemctl enable vsftpd
- Open port 21 : 
$ firewall-cmd --zone=public --permanent --add-port=21/tcp
$ firewall-cmd --zone=public --permanent --add-service=ftp
$ firewall-cmd --reload

* Pem file chính là public key ssh : [Convert id_rsa to pem file](https://gist.github.com/mingfang/4aba327add0807fa5e7f)
* [Install Redis Cache](https://linode.com/docs/databases/redis/install-and-configure-redis-on-centos-7/)
* Setup new website : [Host multiple websites on Apache in CentOS](https://www.mysysadmintips.com/linux/servers/586-host-multiple-websites-on-apache-in-centos)
- change the ownership of these directories to the Apache user : $ sudo chown -R apache:apache /var/www/example.com
* [How to Secure Apache with Let's Encrypt on CentOS 7](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-centos-7)
* [ How To Set Up Automatic Deployment with Git with a VPS](https://www.digitalocean.com/community/tutorials/how-to-set-up-automatic-deployment-with-git-with-a-vps)
* [How to Enable SSL and Remote Connections for MySQL on CentOS 7](https://www.howtoforge.com/tutorial/how-to-enable-ssl-and-remote-connections-for-mysql-on-centos-7/) (Open port 3306, Different hostname)
***
* [How To Redirect www to Non-www with Apache on CentOS 7](https://www.digitalocean.com/community/tutorials/how-to-redirect-www-to-non-www-with-apache-on-centos-7)
* [How to install Node.js and npm on CentOS 7](https://www.rosehosting.com/blog/how-to-install-node-js-and-npm-on-centos-7/)
* [Hướng dẫn kích hoạt Remote Access MySQL](https://hocvps.com/kich-hoat-remote-access-mysql/)

### VPS 
* [Hướng dẫn quản lý VPS ở Vultr](https://hocvps.com/huong-dan-quan-ly-vps-o-vultr/)
[CÁCH TẠO VPS Ở VULTR VÀ HƯỚNG DẪN QUẢN LÝ VPS CHI TIẾT](https://www.thuysys.com/providers/vultr/cach-tao-vps-o-vultr-va-huong-dan-quan-ly-vps-chi-tiet.html)