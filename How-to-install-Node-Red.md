# Install Node.js (Ubuntu14.04)
Refs: http://www.hostingadvice.com/how-to/install-nodejs-ubuntu-14-04/
<pre>
$sudo apt-get install nodejs
$sudo apt-get install npm
$sudo ln -s /usr/bin/nodejs /usr/bin/node
</pre>

# Install Node.js (Windows 10)
Step1. download nodejs: https://nodejs.org/en/download/

Step2. restart windows


# Check Node.js is working
<pre>
$ node -v
v0.10.25
$ npm -v
1.3.10
</pre>

# How to install Node-Red (Ubuntu)
Refs: http://nodered.org/docs/getting-started/installation.html
<pre>
$sudo npm install -g --unsafe-perm node-red
</pre>

# How to install Node-Red (Windows)
<pre>
C:\User\ivan> npm -g install node-red
</pre>

# Check Node-Red is working
<pre>
$ node-red
then use browser to navigate
http://127.0.0.1:1880/
</pre>