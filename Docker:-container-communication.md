#Create user-defined network
* create `my-net` network in host
<pre>
$ sudo docker network create -d bridge my-net
</pre>

# Containers join to user-defined network
* Using `--network=my-net` to join `my-net` network. Containers name: `hdd_failure_predict_service`, `mqtt`
<pre>
$sudo docker run --network=my-net -it --name hdd_failure_predict_service eis/hdd_failure_predict_service
$sudo docker run --network=my-net -it --name mqtt eis/mqtt
</pre>
