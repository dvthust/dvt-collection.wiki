* [How to setup or use cookie-free domains](https://www.rankwp.in/4-ways-to-use-cookie-free-domains/)
* [Redirect non-www to www or www to non-www](https://geekflare.com/redirect-non-www-to-www-non-www/)

*------------------ Create New VPS Centos --------------------------*
- Khởi tạo VPS Centos 7 từ các nhà cung cấp dịch vụ Digital Ocean, Vultr ...
- Đổi mật khẩu cho tài khoản root : passwd 
- Cài đặt EPEL Repository : yum -y install epel-release
- Cài đặt trình nano editor file trên shell : yum -y install nano
- Cài đặt LAMP (Linux, Apache, MySQL, PHP) : 
1. Apache: yum -y install httpd
-- Khởi động Apache auto start at system boot:
* systemctl start httpd.service 
* systemctl enable httpd.service
-- Cài đặt firewalld để quản lý tường lửa : 
* yum install firewalld
* systemctl start firewalld
* systemctl enable firewalld 
-- Mở các cổng HTTP (80) và HTTPS (443) trong tường lửa:
* firewall-cmd --permanent --zone=public --add-service=http 
* firewall-cmd --permanent --zone=public --add-service=https
* firewall-cmd --reload




