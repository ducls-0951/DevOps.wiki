### 1. Install Nginx
***
 * Install
```
sudo apt-get update
sudo apt-get install
```
 * Enable firewall Nginx
```
sudo ufw enable
```
 * Config firewall Nginx
```
sudo ufw app list
```
 * Allow HTTP Service
```
sudo ufw allow 'Nginx HTTP'
```
 * Check Web Server
```
systemctl status nginx
```
 * Get ip server:
```
ifcongig
```
 * Test Nginx Working
```
http://server_domain_or_IP
```

***
### 2. Install PHP
 * Install PHP 7.2
```
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
sudo apt-get install php7.2
```
 * Install PHP library
```
sudo apt-get install php-mysql
sudo apt-get install php-bcmath
sudo apt-get install php-fileinfo
sudo apt-get install php-mbstring
sudo apt-get install php-openssl
sudo apt-get install php-pdo
sudo apt-get install php-tokenizer
sudo apt-get install php-xml
```

***

### 3. Install PHP-FPM
 * What is CGI: `Common Gateway Interface` phụ trách việc nhận `form information` được truyền từ Web Server, xử lí information và truyền về cho Web Server, Web Server trả về cho browser.
 * What is PHP-FPM: Là chương trình phiên dịch PHP cho Web Server. PHP-FPM được hình thành và dựa trên CGI. [PHP-FPM](https://link.sun-asterisk.vn/4O8soT)
 * Install fpm php7.2:
```
sudo apt-get install php7.2-fpm
```
 * Config FPM:
```
sudo nano /etc/php/7.2/fpm/php.ini
```
 * Tìm dòng `cgi.fix_pathinfo=1` thay đổi giá trị `cgi.fix_pathinfo=0`. Với giá trị `1` cho phép thực thi file php gần nhất có thể tìm được khi file php request không tồn tại. Như vậy kém an toàn. Vì vậy để giá trị `0`.
 * Sau khi cấu hình xong:
```
sudo systemctl restart php7.2-fpm
```

***

### 4. Install MySQL

 * Install MySQL:
```
sudo apt-get install mysql-server
```

 * Check MySQL working:
```
sudo systemctl status mysql
```

