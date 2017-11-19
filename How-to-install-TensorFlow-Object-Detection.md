This for Ubuntu 16.04

0. reference site:

https://github.com/tensorflow/models/tree/master/research/object_detection

1. Install Package 
<pre>
$sudo apt-get update
$sudo apt-get upgrade
$sudo apt-get install python-pip python-dev protobuf-compiler python-pil python-lxml python-tk git
$sudo -H pip install --upgrade pip
$sudo -H pip install jupyter
$sudo -H pip install matplotlib
</pre>
2. Install TensorFlow
<pre>
#sudo -H pip install --upgrade https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-1.1.0-cp27-none-linux_x86_64.whl
</pre>
3. Download Object Detection Model
<pre>
$cd $HOME
$git clone https://github.com/tensorflow/models
</pre>
4. Build Object Detection Model
<pre>
$cd ~/models/research/
$protoc object_detection/protos/*.proto --python_out=.
$export PYTHONPATH=$PYTHONPATH:`pwd`:`pwd`/slim
</pre>
5. Verify installation
<pre>
$python object_detection/builders/model_builder_test.py
</pre>
6. Start to detect
<pre>
$cd ~/models/research/object_detection
$jupyter notebook
</pre>
7. Change below image to test
<pre>
$~/models/research/object_detection/test_images/image1.jpg
</pre>