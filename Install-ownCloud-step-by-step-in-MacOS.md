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
Server built:   Jun  3 2014 16:11:3`
```
### PHP installation
```bash
$ brew install homebrew/php/php70 --with-httpd24
```

* Apache setting
```bash
$ sudo vi /usr/local/etc/apache2/2.4/httpd.conf
```
