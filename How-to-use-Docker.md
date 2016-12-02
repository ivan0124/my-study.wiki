- use `Docker Hub` to build images
![result link](https://github.com/ivan0124/my-study/blob/master/image/docker_20161202_5.png)

- List all docker images
<pre>
$ sudo docker images
</pre>

- Delete all docker images
<pre>
$ sudo docker rmi -f $(sudo docker images -q)
</pre>

- Pull docker image with tag. (ex: image name: `ivan0124tw/docker_mqtt`, tag: `test1` )
<pre>
$ sudo docker pull ivan0124tw/docker_mqtt:test1
</pre>

- Run docker image `eis/restapi_dev`. (specify name as `eis_api_dev`)
<pre>
$ sudo docker run -it --name eis_api_dev -v $PWD:/home/adv:rw -p 3000:3000 eis/restapi_dev
</pre>

- Run docker image with tag (ex: image name: `ivan0124tw/docker_mqtt`, tag: `test1` )
<pre>
$ sudo docker run -it --name mqtt ivan0124tw/docker_mqtt:test1
</pre>

- Re-enter docker image which specify name as `eis_api_dev`
<pre>
$ docker start -ai eis_api_dev
</pre>

- Remove docker name
<pre>
$ docker rm  eis_api_dev
</pre>
