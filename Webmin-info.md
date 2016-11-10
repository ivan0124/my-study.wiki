1. how to restart webmin
<pre>
$ /etc/init.d/webmin restart
</pre>

2. webmin config
<pre>
$ ps aux | grep miniserv.pl
$ /etc/webmin/miniserv.conf
</pre>

3. webmin config (wise-3310) edited in 'setup.sh' located in `~/fsl-release-bsp/sources/meta-advantech/recipes-webadmin/webmin/webmin/`

4. wise-3310 webmin main program
<pre>
$ /usr/lib/webmin/webmin/miniserv.pl
</pre>

5. Ubuntu 14.04 webmin main program
<pre>
$ /usr/share/webmin/miniserv.pl
</pre>