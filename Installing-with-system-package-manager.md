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
3. Create config for host
   ```shell
   :~$ cp /etc/opt/scalix-autodiscover/autodiscover.ini /etc/opt/scalix-autodiscover/DOMAIN.TLD.autodiscover.ini
   ```
   Please replace ``DOMAIN.TLD`` with your domain. Scalix AutoDiscovery tool will try to use ``DOMAIN.TLD.autodiscover.ini`` file if its exists otherwise it will use ``autodiscover.ini``
4. Edit ``/etc/opt/scalix-autodiscover/DOMAIN.TLD.autodiscover.ini`` to set desired settings

4. Add to some  VirtualHost section (can be default) following line
   ```plain
    Include /opt/scalix-autodiscover/cgi/httpd_vhost.conf
   ```

Restart or reload apache2/httpd