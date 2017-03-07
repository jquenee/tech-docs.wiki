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
LoadModule php7_module /usr/local/Cellar/php70/7.0.15_8/libexec/apache2/libphp7.so

## Import Apache user must be the same as ownCloud user
User <userId>
Group daemon

# Secure (SSL/TLS) connections
Include /usr/local/etc/apache2/2.4/extra/httpd-ssl.conf
```
```bash
$ sudo vi /usr/local/etc/apache2/2.4/httpd-ssl.conf
```
```xml
<VirtualHost *:8443>

<FilesMatch \.php$>
    SetHandler application/x-httpd-php
</FilesMatch>

Header always set Strict-Transport-Security "max-age=15552000; includeSubDomains"

SSLEngine on
SSLCertificateFile "/usr/local/etc/apache2/2.4/certs/server.crt"
SSLCertificateKeyFile "/usr/local/etc/apache2/2.4/certs/server.key"

SSLVerifyClient None

ServerName owncloud.local
# DirectoryIndex index.php
DocumentRoot <path>/owncloud/
<Directory <path>/owncloud/>
	Options Indexes FollowSymLinks MultiViews
	AllowOverride all
	Require all granted
</Directory>

BrowserMatch "MSIE [2-5]" \
         nokeepalive ssl-unclean-shutdown \
         downgrade-1.0 force-response-1.0

  # Log files
  ErrorLog "/var/log/apache2/error.log"
  CustomLog "/var/log/apache2/access.log" common

</VirtualHost> 
```

### ownCloud installation
* download owncloud: https://download.owncloud.org/community/owncloud-9.1.4.zip
* extract zip file
```bash
$ 7z x owncloud-9.1.4.zip
```

### Start ownCloud
* Stop MacOS Apache version
```bash
$ sudo /usr/sbin/apachectl stop
```
* Start brew Apache version
```bash
$ sudo /usr/local/Cellar/httpd24/2.4.25/bin/apachectl start
```
* Login: https://127.0.0.1:8443/index.php