* [[ webmin formal method to add module ]]
* [[ webmin manual method to add module ]]

step0. module location:
<pre>
$ cd ~/fsl-release-bsp/sources/meta-advantech/recipes-webadmin/webmin/webmin/factorydefault
</pre>

step0. create folder `myTest` in `/usr/lib/webmin/webmin`. Edit and add `myTest` in [/etc/webmin/webmin.acl](https://github.com/ivan0124/my-study/blob/master/files/webmin.acl)
<pre>
$ vi /etc/webmin/webmin.acl
</pre>

step1. modify `module.info`
<pre>
desc=TEST TITLE 1
category=test
version=1.0 
</pre>

step2. write `step1` module.info's `category=test` to `/lang/en`. so add below in `/lang/en`
<pre>
category_test=Test
</pre>

step3. clear module.info cache
<pre>
$ rm /etc/webmin/module.infos.cache
</pre>

step4. web page
![link image](https://github.com/ivan0124/my-study/blob/master/image/webmin_20160912_1.png)