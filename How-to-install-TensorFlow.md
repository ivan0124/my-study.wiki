1. Update system
<pre>
$sudo apt-get update
$sudo apt-get upgrade
</pre>
2. install latest pip, python 2.7
<pre>
$sudo apt-get install python-pip python-dev
$sudo pip install --upgrade pip
</pre>
3. install TensorFlow (For Python2.7)
<pre>
$sudo pip install --upgrade https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-1.1.0-cp27-none-linux_x86_64.whl
</pre>
4. install the Object Detection API library
<pre>
$sudo apt-get update
$sudo apt-get upgrade
$ sudo apt-get install protobuf-compiler python-pil python-lxml
$ sudo -H pip install jupyter
$ sudo -H pip install matplotlib
$ mkdir protoc_3.3
$ cd protoc_3.3/
$ wget wget https://github.com/google/protobuf/releases/download/v3.3.0/protoc-3.3.0-linux-x86_64.zip
$ chmod 775 protoc-3.3.0-linux-x86_64.zip
$ unzip protoc-3.3.0-linux-x86_64.zip
$ /home/humayun/tensorflow/protoc_3.3/bin/protoc object_detection/protos/*.proto --python_out=.
</pre>

AAAA
<pre>
$sudo apt-get install python-pip python-dev protobuf-compiler python-pil python-lxml python-tk git
$sudo -H pip install --upgrade pip
$sudo -H pip install jupyter
$sudo -H pip install matplotlib
#sudo -H pip install --upgrade https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-1.1.0-cp27-none-linux_x86_64.whl
$cd $HOME
$git clone https://github.com/tensorflow/models
$cd ~/models/research/
$protoc object_detection/protos/*.proto --python_out=.
$export PYTHONPATH=$PYTHONPATH:`pwd`:`pwd`/slim
$python object_detection/builders/model_builder_test.py

$cd ~/models/research/object_detection
$jupyter notebook
</pre>
