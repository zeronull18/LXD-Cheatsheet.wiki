```lxd --version```
#current version of LXD

```lxc list
+--------+---------+----------------------+-----------------------------------------------+------------+-----------+
|  NAME  |  STATE  |         IPV4         |                     IPV6                      |    TYPE    | SNAPSHOTS |
+--------+---------+----------------------+-----------------------------------------------+------------+-----------+
| debian | RUNNING | 10.235.224.74 (eth0) | fd42:78b4:34bd:9ebf:216:3eff:fef9:2fc3 (eth0) | PERSISTENT | 1         |
+--------+---------+----------------------+-----------------------------------------------+------------+-----------+
 ```     #displays information about all containers and their current state

```lxc start container_name    # start container, use lxc list to confirm container is active
```
```lxc exec container_name -- /bin/bash ``` #run a shell inside your container

```lxc remote list```  #displays the current image servers



