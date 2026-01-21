# Linux Command Practice Log

This document contains the terminal output for the Linux environment setup and exploration tasks.

## Directory Structure and Permissions
```bash
peterase@Peterase:~$ pwd
/home/peterase
peterase@Peterase:~$ ls
%1  NUL  OS_Practice  computing  nul
peterase@Peterase:~$ ls -l
total 12
-rw-r--r-- 1 peterase peterase    0 Nov 25 11:42 %1
-rw-r--r-- 1 peterase peterase    0 Nov 25 11:42 NUL
drwxr-xr-x 4 peterase peterase 4096 Dec 26 13:41 OS_Practice
drwxr-xr-x 5 peterase peterase 4096 Dec 12 13:52 computing
-rw-r--r-- 1 peterase peterase   27 Nov 25 11:42 nul
```

## Navigation
```bash
peterase@Peterase:~$ cd /
peterase@Peterase:/$ cd ~
peterase@Peterase:~$ cd
.aws/        .cache/      .docker/     OS_Practice/
.azure/      .config/     .local/      computing/
peterase@Peterase:~$ cd OS_Practice/
peterase@Peterase:~/OS_Practice$ cd ~
```

## Creating and Managing Directories and Files
```bash
peterase@Peterase:~$ mkdir elevate-labs-devops-Practice
peterase@Peterase:~$ ls
%1  NUL  OS_Practice  computing  elevate-labs-devops-Practice  nul
peterase@Peterase:~$ cd elevate-labs-devops-Practice/
peterase@Peterase:~/elevate-labs-devops-Practice$ touch file1.txt
peterase@Peterase:~/elevate-labs-devops-Practice$ ls
file1.txt
peterase@Peterase:~/elevate-labs-devops-Practice$ rm file1.txt
peterase@Peterase:~/elevate-labs-devops-Practice$ cd ..
peterase@Peterase:~$ rmdir
.aws/                         .local/
.azure/                       OS_Practice/
.cache/                       computing/
.config/                      elevate-labs-devops-Practice/
.docker/
peterase@Peterase:~$ rmdir  elevate-labs-devops-Practice/
peterase@Peterase:~$ ls
%1  NUL  OS_Practice  computing  nul
```

## System Monitoring
```bash
peterase@Peterase:~$ top
top - 23:53:08 up  2:58,  2 users,  load average: 0.24, 0.06, 0.02
Tasks:  34 total,   1 running,  33 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.0 us,  0.0 sy,  0.0 ni, 99.9 id,  0.0 wa,  0.0 hi,  0.0 si,  0.
MiB Mem :   7776.2 total,   6563.0 free,    863.8 used,    545.2 buff/cache
MiB Swap:   2048.0 total,   2048.0 free,      0.0 used.   6912.4 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+
    193 redis     20   0   64912  13676  10112 S   0.3   0.2   0:23.58
      1 root      20   0   21988  12068   9124 S   0.0   0.2   0:01.69
      2 root      20   0    3072   1792   1664 S   0.0   0.0   0:00.02
      7 root      20   0    3072   1792   1792 S   0.0   0.0   0:00.00
     46 root      19  -1   66820  15200  14304 S   0.0   0.2   0:04.01
     92 root      20   0   25136   6016   4736 S   0.0   0.1   0:01.57
    175 systemd+  20   0   21456  12672  10496 S   0.0   0.2   0:00.25
    176 systemd+  20   0   91024   7680   6784 S   0.0   0.1   0:00.45
    183 root      20   0    4236   2560   2432 S   0.0   0.0   0:00.03
    186 message+  20   0    9640   4864   4352 S   0.0   0.1   0:00.74
    200 root      20   0   18152   8064   7296 S   0.0   0.1   0:00.33
    203 root      20   0 1756096  12800  10368 S   0.0   0.2   0:00.62
    208 syslog    20   0  222508   5504   4480 S   0.0   0.1   0:00.28
    213 root      20   0    3160   2048   1920 S   0.0   0.0   0:00.02
    226 root      20   0    3116   1792   1664 S   0.0   0.0   0:00.00
    232 root      20   0  107008  22400  13184 S   0.0   0.3   0:00.10
    334 root      20   0    3080    896    896 S   0.0   0.0   0:00.00
    336 root      20   0    3092   1152   1024 S   0.0   0.0   0:00.00
    338 peterase  20   0    2800   1536   1536 S   0.0   0.0   0:00.01
    339 root      20   0    6660   4224   3712 S   0.0   0.1   0:00.01
    385 peterase  20   0   20408  11136   9088 S   0.0   0.1   0:00.20
    386 peterase  20   0   21152   3516   1792 S   0.0   0.0   0:00.00
    404 peterase  20   0    6072   4864   3456 S   0.0   0.1   0:00.03
    468 root      20   0    6668   3840   3456 S   0.0   0.0   0:00.00
    500 root      20   0   20412  11136   9088 S   0.0   0.1   0:00.22
    501 root      20   0   21156   3380   1664 S   0.0   0.0   0:00.00
    556 root      20   0    6072   4992   3456 S   0.0   0.1   0:00.01
    673 root      20   0    3096   1156   1024 S   0.0   0.0   0:00.00
    674 root      20   0 1250472  22756  16384 S   0.0   0.3   0:00.78
    998 polkitd   20   0  308164   7680   6912 S   0.0   0.1   0:00.37
   2252 root      20   0    3076   1028    896 S   0.0   0.0   0:00.00
   2254 root      20   0    3092   1160   1024 S   0.0   0.0   0:00.03
   2257 peterase  20   0    6204   5376   3584 S   0.0   0.1   0:00.40
   2316 peterase  20   0    9292   5504   3328 R   0.0   0.1   0:00.05
peterase@Peterase:~$ htop
Command 'htop' not found, but can be installed with:
sudo snap install htop  # version 3.4.1, or
sudo apt  install htop  # version 3.2.2-2
See 'snap info htop' for additional versions.
peterase@Peterase:~$ df -h
Filesystem                                Size  Used Avail Use% Mounted on
none                                      3.8G     0  3.8G   0% /usr/lib/modules/6.6.87.2-microsoft-standard-WSL2
none                                      3.8G  4.0K  3.8G   1% /mnt/wsl
none                                      3.8G  660K  3.8G   1% /mnt/wsl/docker-desktop/shared-sockets/host-services
/dev/sdd                                  129M   66M   54M  55% /mnt/wsl/docker-desktop/docker-desktop-user-distro
/dev/loop0                                716M  716M     0 100% /mnt/wsl/docker-desktop/cli-tools
drivers                                   276G  236G   41G  86% /usr/lib/wsl/drivers
/dev/sdf                                 1007G  1.9G  954G   1% /
none                                      3.8G   76K  3.8G   1% /mnt/wslg
none                                      3.8G     0  3.8G   0% /usr/lib/wsl/lib
rootfs                                    3.8G  2.7M  3.8G   1% /init
none                                      3.8G  584K  3.8G   1% /run
none                                      3.8G     0  3.8G   0% /run/lock
none                                      3.8G     0  3.8G   0% /run/shm
none                                      3.8G   76K  3.8G   1% /mnt/wslg/versions.txt
none                                      3.8G   76K  3.8G   1% /mnt/wslg/doc
C:\                                       276G  236G   41G  86% /mnt/c
D:\                                       201G   65G  136G  33% /mnt/d
tmpfs                                     778M   20K  778M   1% /run/user/1000
tmpfs                                     778M   20K  778M   1% /run/user/0
C:\Program Files\Docker\Docker\resources  276G  236G   41G  86% /Docker/host
peterase@Peterase:~$ free -m
               total        used        free      shared  buff/cache   available
Mem:            7776         858        6540           4         573        6917
Swap:           2048           0        2048
peterase@Peterase:~$
```
