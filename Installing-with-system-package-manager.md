1. Download latest scalix-autodiscover_xxxx package for your system. Please contact to support to get a copy of latest packages
2. Install downloaded package
   Debian/Ubuntu
   ```shell
    :~$ apt install ./scalix-autodiscover_xxxx.deb
   ```
   Rhel/Centos
   ```shell
      :~$ yum install ./scalix-autodiscover_xxxx.rpm
   ```
3. Edit /etc/opt/scalix-autodiscover/autodiscover.ini and set desired settings
4. Add to some  VirtualHost section (can be default) following line
   ```plain
    Include /opt/scalix-autodiscover/cgi/httpd_vhost.conf
   ```

Restart or reload apache2/httpd