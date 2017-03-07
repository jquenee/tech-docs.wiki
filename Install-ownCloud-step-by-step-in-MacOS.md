Based on: Apache 2.4, brew, ownCloud 9.1.4, PHP 7.0

### Apache installation
* Brew installation itself
```bash
$ ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
```
* Apache 2.4 installation
```bash
$ brew install pcre libtool
$ brew install homebrew/apache/httpd24
$ httpd -v
Server version: Apache/2.4.9 (Unix)
Server built:   Jun  3 2014 16:11:3
```
### PHP installation
```bash
$ brew install homebrew/php/php70 --with-httpd24
```

### Apache settings
* Create SSL certificate
```bash
$ openssl genrsa -des3 -out server.key 1024
$ openssl req -new -key server.key -out server.csr
$ cp server.key server.key.org
$ openssl rsa -in server.key.org -out server.key
$ openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt
```
* Apache setting
```bash
$ sudo vi /usr/local/etc/apache2/2.4/httpd.conf
```
```text
## php70 module
LoadModule php7_module        /usr/local/Cellar/php70/7.0.15_8/libexec/apache2/libphp7.so

## Import Apache user must be the same as ownCloud user
User <userId>
Group daemon

# Secure (SSL/TLS) connections
Include /usr/local/etc/apache2/2.4/extra/httpd-ssl.conf
```
```bash
$ sudo vi /usr/local/etc/apache2/2.4/httpd-ssl.conf
```
```text
```

### ownCloud installation

