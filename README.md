# Linux Namespaces, cgroups and overlayfs

Let’s dive into how namespaces, cgroups, and union filesystems work, these are the three fundamental pillars at the core of what we understand as containers. Let's first create cgroups because namespaces needs to be added to the cgroups right after it starts.

## Cgroups

Cgroups let you limit and account for resources (eg CPU, memory, I/O) for a group of processes. Everything lives under `/sys/fs/cgroups`, it's a filesystem that you control cgroups by reading and writing files.

### Creating a cgroup

Create a new cgroup named `mygroup`:

```
sudo mkdir /sys/fs/cgroup/mygroup
```

Enable memory controller:

```
echo "+memory" | sudo tee /sys/fs/cgroup/cgroup.subtree_control
```

Set resource imits to the `mygroup` cgroup:
```
echo $((50 * 1024 * 1024)) | sudo tee /sys/fs/cgroup/mygroup/memory.max
echo "10000 100000"         | sudo tee /sys/fs/cgroup/mygroup/cpu.max # 10% of CPU
echo 20 | sudo tee /sys/fs/cgroup/mygroup/pids.max # Max 20 processes
```

Run a process inside it:
```
echo $$ | tee /sys/fs/cgroup/mygroup/cgroup.procs
```

### Inspecting cgroups

Check which controller are available:

```
sudo cat /sys/fs/cgroup/cgroup.controllers
cpuset cpu io memory hugetlb pids rdma misc
```

Check which controller are enabled for children processes:

```
sudo cat /sys/fs/cgroup/cgroup.subtree_control
cpu memory pids
```

## Namespaces

When Linux boots, it creates an init process and a root namespace, one for each subsystem (net, uts, mount, mount-proc, pid, time, ipc and cgroup). Every process in the system starts in this namespace (shell, systemd, sshd ..), everything in the system runs inside the same namespace.

Namepsaces provides isolation which allows a set of processes to see a different view of the system compared to others. In Linux, you can use the `unshare` command to create namespaces, which basically start a new process, but first create a namespace of the specified types, and run the process in it. Eg, `unshare --uts --net --pid /bin/bash`, this is creating 3 namespaces (uts, net, pid) at once. 

#### Creating a namespace

To create a namespace, let's use the `unshare` command. Run:

```
unshare --pid --fork --mount --net --mount-proc --uts /bin/bash
```

This will redirect you to the shell inside the namespace, to confirm run `lsns`, you will see different namespace inodes compared to the ones from your host. Because you're almost mounting `--mount-proc` and `--pid` if you run `ps aux` you will see only the process in the namespace, see:

```
sudo unshare --pid --fork --mount-proc --mount --net --uts /bin/bash
root@instance-20260228-083934:/home/framsouza-personal# ps aux
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.3   4616  3672 pts/1    S    08:45   0:00 /bin/bash
root           4  0.0  0.4   8140  4040 pts/1    R+   08:45   0:00 ps aux
root@instance-20260228-083934:/home/framsouza-personal# lsns
        NS TYPE   NPROCS PID USER COMMAND
4026531834 time        2   1 root /bin/bash
4026531835 cgroup      2   1 root /bin/bash
4026531837 user        2   1 root /bin/bash
4026531839 ipc         2   1 root /bin/bash
4026532291 mnt         2   1 root /bin/bash
4026532292 uts         2   1 root /bin/bash
4026532293 pid         2   1 root /bin/bash
4026532294 net         2   1 root /bin/bash
```

Note that's not a completely isolated because we didn't create namespaces for ipc, time, cgroup and user, so these are still share with the host. If you want to isolate them, make sure to add them on the flags list in the unshare command.

### Inspecting namespaces

To check all namespaces in the system run `lsns`.
You can also do `ls -la /proc/$$/ns`

```
lsns
        NS TYPE   NPROCS   PID USER               COMMAND
4026531834 time        2  1266 test-test -bash
4026531835 cgroup      2  1266 test-test -bash
4026531836 pid         2  1266 test-test -bash
4026531837 user        2  1266 test-test -bash
4026531838 uts         2  1266 test-test -bash
4026531839 ipc         2  1266 test-test -bash
4026531840 net         2  1266 test-test -bash
4026531841 mnt         2  1266 test-test -bash

```

The firs column represents the namespace inode id, followed by the namespace type, number of process currently on the namespace, PID of the representative program, and the command.

**Connecting two network namespaces**

Create two namespaces:
```
sudo ip netns add ns1
sudo ip netns add ns2
```

Create the virtual ethernet pair:
```
sudo ip link add veth0 type veth peer name veth1
```

Move one end into each namespace:
```
sudo ip link set veth0 netns ns1
sudo ip link set veth1 netns ns2
```

Bring them up and assign IPs:
```
sudo ip netns exec ns1 ip addr add 192.168.10.1/24 dev veth0
sudo ip netns exec ns1 ip link set veth0 up

sudo ip netns exec ns2 ip addr add 192.168.10.2/24 dev veth1
sudo ip netns exec ns2 ip link set veth1 up
```

Ping ns2 via ns1:
```
sudo ip netns exec ns1 ping 192.168.10.2.
```

Let's say you want to have internet connectivity within these namespaces, for that, you need to create a bridge:

```
sudo ip link add bridge0 type bridge
sudo ip addr add 192.168.10.200/24 dev bridge0
sudo ip link set bridge0 up
```

Recreatea the namespaces:
```
sudo ip netns add ns1
sudo ip netns add ns2
```

Recreate the veth pairs:
```
sudo ip link add veth-ns1 type veth peer name veth0
sudo ip link add veth-ns2 type veth peer name veth1
```

Move namespaces-side ends into their namespaces:

```
sudo ip link set veth0 netns ns1
sudo ip link set veth1 netns ns2
```

Plug host-side ends into the bridge:

```
sudo ip link set veth-ns1 master bridge0
sudo ip link set veth-ns2 master bridge
sudo ip link set veth-ns1 up
sudo ip link set veth-ns2 up
```

Configure IP and set routes inside the namespaces:

```
sudo ip netns exec ns1 ip addr add 192.168.10.1/24 dev veth0
sudo ip netns exec ns1 ip link set veth0 up
sudo ip netns exec ns1 ip link set lo up
sudo ip netns exec ns1 ip route add default via 192.168.10.200

sudo ip netns exec ns2 ip addr add 192.168.10.2/24 dev veth1
sudo ip netns exec ns2 ip link set veth1 up
sudo ip netns exec ns2 ip link set lo up
sudo ip netns exec ns2 ip route add default via 192.168.10.200
```

At this point, ns1 and ns2 can connect with each other but they do not have internet connectivity. To add that, you need to enable packet forward in the host as well as a masquerade NAT rule:

```
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
```

```
sudo iptables -t nat -A POSTROUTING -s 192.168.10.0/24 -j MASQUERADE
```

At this point the namespaces must have access to the internet:

```
$ sudo ip netns exec ns1 ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=114 time=0.652 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=114 time=0.354 ms
^C
--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 0.354/0.503/0.652/0.149 ms
```


## Overlayfs

When you create a mount namespace with unshare `--mount`, the process gets an isolated mount table, but it starts as an exact copy of the host's mounts. The "container" can still read and modify the host's /etc, /usr, /bin and everything else. There's no filesystem boundary yet, just mount isolation.

For a real container you need the process to have its own root filesystem, completely separate from the host. That's what OverlayFS solves, it lets you stack multiple read-only filesystem layers on top of each other and present them as a single unified view, with a thin read-write layer on top where the container's changes land. The read-only layers are shared across all containers running the same image, and copy-on-write ensures the lower layers are never modified, changes always go to the top layer only.

Overlayfs allows to layer directories on top of each other and let us access it as single directory/file system. It uses a concept of upper layer and lower layer. The lower years are read-onyl, the upper laywer is where you can modify things.

### Creating overlayfs file system

Create the directories:
```
mkdir -p /tmp/overlayfs/{layer1,layer2,layer3,upper,workdir,merged}
```

Create files within the layers:

```
$ echo "debian base" | sudo tee layer1/os.txt
debian base
$ echo "original nginx" | sudo tee layer1/nginx.conf
original nginx
$ echo "nginx binary" | sudo tee layer2/nginx.bin
nginx binary
$ echo "custom config" | sudo tee layer3/nginx.conf
custom config
```

Mount with the all three lower layers (Add the most specific layer on the left and the base OS on the right):

```
sudo mount -t overlay overlay -o lowerdir=/tmp/overlay/layer3:/tmp/overlay/layer2:/tmp/overlay/layer1,upperdir=/tmp/overlay/upper,workdir=/tmp/overlay/workdir /tmp/overlay/merged
```

### Exploring

See all files merged together:

```
ls -la merged/
total 20
drwxr-xr-x 1 root root 4096 Feb 28 19:13 .
drwxr-xr-x 8 root root 4096 Feb 28 19:13 ..
-rw-r--r-- 1 root root   10 Feb 28 19:26 nginx.bin
-rw-r--r-- 1 root root   14 Feb 28 19:15 nginx.conf
-rw-r--r-- 1 root root   12 Feb 28 19:14 os.txt
```

See the content of the `nginx.conf`, it should contain the content from layer 3:

```
$ cat merged/nginx.conf 
custom config
```

Modify `nginx.conf` to trigger the copy up functionality (it'll copy the file from the lower to the upper layer):

```
echo "modified" | sudo tee /tmp/overlay/merged/nginx.conf
```

See that the only touched layer is the upper layer, the lower layers were untouched:

```
 echo "modified" | sudo tee /tmp/overlay/merged/nginx.conf
modified
$ cat layer1/nginx.conf 
original nginx
$ cat layer3/nginx.conf 
custom config
$ cat upper/nginx.conf 
modified
```

## Combining namespaces and cgroups

Enable the controllers first:

```
echo "+memory +cpu +pids" | sudo tee /sys/fs/cgroup/cgroup.subtree_control
```

Create the cgroup:

```
mkdir /sys/fs/cgroup/mycontainer
```

Set resource limits:
```
echo $((50 * 1024 * 1024)) | sudo tee /sys/fs/cgroup/mycontainer/memory.max
echo "10000 100000"         | sudo tee /sys/fs/cgroup/mycontainer/cpu.max
echo 20 | sudp tee /sys/fs/cgroup/mycontainer/pids.max
```

Start the ns in the backgroud:

```
sudo unshare --pid --fork --mount --mount-proc --net --uts /bin/bash -c "sleep infinity" &
NSPID=$!
```

Grab the ushare pid:
```
pstree -p $NSPID
sudo(4637)---sudo(4638)---unshare(4639)---sleep(4640)
```

Move the `---unshare(4639)` process in the cgroup:

```
echo "4639" | sudo tee /sys/fs/cgroup/mycontainer/cgroup.procs
```

Verify that worked:
```
cat /sys/fs/cgroup/mycontainer/cgroup.procs
```

Verify the namespace:
```
sudo lsns | grep 4639
```
 
 Enter and interact with it:
 ```
 sudo nsenter -t 4639 --all /bin/bash
 ```
