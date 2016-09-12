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