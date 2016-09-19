1. wise module `config` file located in:
<pre>
$ cat ~/fsl-release-bsp/sources/meta-advantech/recipes-webadmin/webmin/webmin/wise/config
</pre> 

2. `config` file in step1 will be copied to `/etc/webmin/wise/config` when build package.

3. $config{`wsn_conf`} is content in `/etc/webmin/wise/config`, `config` content is as below
<pre>
wsn_conf=/etc/wsn.conf
</pre>
    $config{`wsn_conf`} value is `/etc/wsn.conf`