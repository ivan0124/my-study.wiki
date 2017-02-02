0. wise-3310 webmin 
<pre>
account/pass:admin/admin
</pre>

1. how to restart webmin
<pre>
$ /etc/init.d/webmin restart
</pre>

2. webmin config
<pre>
$ ps aux | grep miniserv.pl
$ /etc/webmin/miniserv.conf
</pre>

3. webmin config (wise-3310) edited in `setup.sh`, then `webmin_1.620.bbappend` will launch `setup.sh`.

   `setup.sh` is located in: 
   <pre>
   ~/fsl-release-bsp/sources/meta-advantech/recipes-webadmin/webmin/webmin/
   </pre>

   `webmin_1.620.bbappend` is located in:
   <pre>
   ~/fsl-release-bsp/sources/meta-advantech/recipes-webadmin/webmin/webmin/
   </pre>

4. wise-3310 webmin main program
<pre>
$ /usr/lib/webmin/webmin/miniserv.pl
</pre>

5. Ubuntu 14.04 webmin main program
<pre>
$ /usr/share/webmin/miniserv.pl
</pre>

6. Ubuntu 14.04 Config file path
Webmin module 的目錄放置此路徑下.
<pre>
$ cd /usr/share/webmin
</pre>

`module.infos.cache` 路徑
<pre>
$ /var/webmin/module.infos.cache
</pre>

set module ACL
<pre>
$ vi /etc/webmin/webmin.acl
</pre>

Restart webmin
<pre>
$ /etc/init.d/webmin restart
</pre>

Webmin main process
<pre>
$ vi /usr/share/webmin/miniserv.pl
</pre>

Webmin main process read below config
<pre>
$ vi /etc/webmin/miniserv.conf
</pre>
