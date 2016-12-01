- List all docker images
<pre>
$ sudo docker images
</pre>

- Delete all docker images
<pre>
$ sudo docker rmi -f $(sudo docker images -q)
</pre>

- pull docker image with tag. (ex: image name: ivan0124tw/docker_mqtt, tag: test1 )
<pre>
$ sudo docker pull ivan0124tw/docker_mqtt:test1
</pre>

- run docker image `eis/restapi_dev`. (specify name as `eis_api_dev`)
<pre>
$ sudo docker run -it --name eis_api_dev -v $PWD:/home/adv:rw -p 3000:3000 eis/restapi_dev
</pre>

- re-enter docker image which specify name as `eis_api_dev`
<pre>
$ docker start -ai eis_api_dev
</pre>

- remove docker name
<pre>
$ docker rm  eis_api_dev
</pre>
