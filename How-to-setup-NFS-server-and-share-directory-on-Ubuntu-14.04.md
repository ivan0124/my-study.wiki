# Environment : 
  PC IP: `192.168.0.11`, board IP: `192.168.0.1`

  want to share PC(`192.168.0.11`) directory `/var/nfsshare` to board(`192.168.0.1`)

# How to install NFS server and share directory
1. install NFS
<pre>
$ sudo apt-get install nfs-kernel-server nfs-common
</pre>

2. creat shared directory `/var/nfsshare`
<pre>
$ mkdir /var/nfsshare
$ chmod -R 777 /var/nfsshare/
</pre>

3. modify `/etc/exports` to decide who we will share.
  
   we want to share to boare(`192.168.0.1`), so add below line in `/etc/exports`
<pre>
/var/nfsshare    192.168.0.*(rw,sync,no_root_squash,no_all_squash)
</pre>

4. restart NFS server
<pre>
$ /etc/init.d/nfs-kernel-server restart
</pre>

# How to test