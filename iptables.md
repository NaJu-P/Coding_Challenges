descargar el paquete de iptables
iptables -A INPUT -p tcp -s 10.244.85.163 --dport 22 -j ACCEPT y se lo hace entre los dos usuarios bob@devapp01 y bob@devdb01
iptables -A INPUT -p tcp -s 10.244.102.154 --dport 5432 -j ACCEPT bob@devapp01 para permitir entrada de postgrel
iptables -A OUTPUT -p tcp --dport 443 -j DROP para bloquear los paquetes en el puerto 443
iptables -I OUTPUT -p tcp -d github.com --dport 443 -j ACCEPT para aceptar la salida en una pagina web que seria github

bob@caleston-lp10 ~ ➜  ssh bob@devapp01
The authenticity of host 'devapp01 (10.244.102.152)' can't be established.
ED25519 key fingerprint is SHA256:Oxc1O/edoAvmRn2/u5XLSWtsq7nHuAPD/zbmn6Utnzk.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'devapp01' (ED25519) to the list of known hosts.
bob@devapp01's password: 
Welcome to Ubuntu 24.04.4 LTS (GNU/Linux 6.8.0-87-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

bob@devapp01 ~ ➜  sudo -s

root@devapp01 /home/bob ➜  sudo apt install iptables
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  libip4tc2 libip6tc2 libjansson4 libnetfilter-conntrack3 libnfnetlink0
  libnftables1 libnftnl11 nftables
Suggested packages:
  firewalld kmod
The following NEW packages will be installed:
  iptables libip4tc2 libip6tc2 libjansson4 libnetfilter-conntrack3 libnfnetlink0
  libnftables1 libnftnl11 nftables
0 upgraded, 9 newly installed, 0 to remove and 0 not upgraded.
Need to get 1016 kB of archives.
After this operation, 4371 kB of additional disk space will be used.
Do you want to continue? [Y/n] Y
Get:1 http://archive.ubuntu.com/ubuntu noble/main amd64 libip4tc2 amd64 1.8.10-3ubuntu2 [23.3 kB]
Get:2 http://archive.ubuntu.com/ubuntu noble/main amd64 libip6tc2 amd64 1.8.10-3ubuntu2 [23.7 kB]
Get:3 http://archive.ubuntu.com/ubuntu noble/main amd64 libnfnetlink0 amd64 1.0.2-2build1 [14.8 kB]
Get:4 http://archive.ubuntu.com/ubuntu noble/main amd64 libnetfilter-conntrack3 amd64 1.0.9-6build1 [45.2 kB]
Get:5 http://archive.ubuntu.com/ubuntu noble/main amd64 libnftnl11 amd64 1.2.6-2build1 [66.0 kB]
Get:6 http://archive.ubuntu.com/ubuntu noble/main amd64 iptables amd64 1.8.10-3ubuntu2 [381 kB]
Get:7 http://archive.ubuntu.com/ubuntu noble/main amd64 libjansson4 amd64 2.14-2build2 [32.8 kB]
Get:8 http://archive.ubuntu.com/ubuntu noble/main amd64 libnftables1 amd64 1.0.9-1build1 [358 kB]
Get:9 http://archive.ubuntu.com/ubuntu noble/main amd64 nftables amd64 1.0.9-1build1 [69.8 kB]
Fetched 1016 kB in 0s (7732 kB/s)   
debconf: delaying package configuration, since apt-utils is not installed
Selecting previously unselected package libip4tc2:amd64.
(Reading database ... 18818 files and directories currently installed.)
Preparing to unpack .../0-libip4tc2_1.8.10-3ubuntu2_amd64.deb ...
Unpacking libip4tc2:amd64 (1.8.10-3ubuntu2) ...
Selecting previously unselected package libip6tc2:amd64.
Preparing to unpack .../1-libip6tc2_1.8.10-3ubuntu2_amd64.deb ...
Unpacking libip6tc2:amd64 (1.8.10-3ubuntu2) ...
Selecting previously unselected package libnfnetlink0:amd64.
Preparing to unpack .../2-libnfnetlink0_1.0.2-2build1_amd64.deb ...
Unpacking libnfnetlink0:amd64 (1.0.2-2build1) ...
Selecting previously unselected package libnetfilter-conntrack3:amd64.
Preparing to unpack .../3-libnetfilter-conntrack3_1.0.9-6build1_amd64.deb ...
Unpacking libnetfilter-conntrack3:amd64 (1.0.9-6build1) ...
Selecting previously unselected package libnftnl11:amd64.
Preparing to unpack .../4-libnftnl11_1.2.6-2build1_amd64.deb ...
Unpacking libnftnl11:amd64 (1.2.6-2build1) ...
Selecting previously unselected package iptables.
Preparing to unpack .../5-iptables_1.8.10-3ubuntu2_amd64.deb ...
Unpacking iptables (1.8.10-3ubuntu2) ...
Selecting previously unselected package libjansson4:amd64.
Preparing to unpack .../6-libjansson4_2.14-2build2_amd64.deb ...
Unpacking libjansson4:amd64 (2.14-2build2) ...
Selecting previously unselected package libnftables1:amd64.
Preparing to unpack .../7-libnftables1_1.0.9-1build1_amd64.deb ...
Unpacking libnftables1:amd64 (1.0.9-1build1) ...
Selecting previously unselected package nftables.
Preparing to unpack .../8-nftables_1.0.9-1build1_amd64.deb ...
Unpacking nftables (1.0.9-1build1) ...
Setting up libip4tc2:amd64 (1.8.10-3ubuntu2) ...
Setting up libip6tc2:amd64 (1.8.10-3ubuntu2) ...
Setting up libnftnl11:amd64 (1.2.6-2build1) ...
Setting up libjansson4:amd64 (2.14-2build2) ...
Setting up libnfnetlink0:amd64 (1.0.2-2build1) ...
Setting up libnftables1:amd64 (1.0.9-1build1) ...
Setting up nftables (1.0.9-1build1) ...
Setting up libnetfilter-conntrack3:amd64 (1.0.9-6build1) ...
Setting up iptables (1.8.10-3ubuntu2) ...
update-alternatives: using /usr/sbin/iptables-legacy to provide /usr/sbin/iptables (iptables) in auto mode
update-alternatives: using /usr/sbin/ip6tables-legacy to provide /usr/sbin/ip6tables (ip6tables) in auto mode
update-alternatives: using /usr/sbin/iptables-nft to provide /usr/sbin/iptables (iptables) in auto mode
update-alternatives: using /usr/sbin/ip6tables-nft to provide /usr/sbin/ip6tables (ip6tables) in auto mode
update-alternatives: using /usr/sbin/arptables-nft to provide /usr/sbin/arptables (arptables) in auto mode
update-alternatives: using /usr/sbin/ebtables-nft to provide /usr/sbin/ebtables (ebtables) in auto mode
Processing triggers for man-db (2.12.0-4build2) ...
Processing triggers for libc-bin (2.39-0ubuntu8.7) ...

root@devapp01 /home/bob ➜  ssh bob@devdb01
The authenticity of host 'devdb01 (10.244.102.154)' can't be established.
ED25519 key fingerprint is SHA256:Oxc1O/edoAvmRn2/u5XLSWtsq7nHuAPD/zbmn6Utnzk.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'devdb01' (ED25519) to the list of known hosts.
bob@devdb01's password: 
Welcome to Ubuntu 24.04.4 LTS (GNU/Linux 6.8.0-87-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

bob@devdb01 ~ ➜  sudo -s

root@devdb01 /home/bob ➜  apt install iptables
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  libip4tc2 libip6tc2 libjansson4 libnetfilter-conntrack3 libnfnetlink0
  libnftables1 libnftnl11 nftables
Suggested packages:
  firewalld kmod
The following NEW packages will be installed:
  iptables libip4tc2 libip6tc2 libjansson4 libnetfilter-conntrack3 libnfnetlink0
  libnftables1 libnftnl11 nftables
0 upgraded, 9 newly installed, 0 to remove and 0 not upgraded.
Need to get 1016 kB of archives.
After this operation, 4371 kB of additional disk space will be used.
Do you want to continue? [Y/n] Y
Get:1 http://archive.ubuntu.com/ubuntu noble/main amd64 libip4tc2 amd64 1.8.10-3ubuntu2 [23.3 kB]
Get:2 http://archive.ubuntu.com/ubuntu noble/main amd64 libip6tc2 amd64 1.8.10-3ubuntu2 [23.7 kB]
Get:3 http://archive.ubuntu.com/ubuntu noble/main amd64 libnfnetlink0 amd64 1.0.2-2build1 [14.8 kB]
Get:4 http://archive.ubuntu.com/ubuntu noble/main amd64 libnetfilter-conntrack3 amd64 1.0.9-6build1 [45.2 kB]
Get:5 http://archive.ubuntu.com/ubuntu noble/main amd64 libnftnl11 amd64 1.2.6-2build1 [66.0 kB]
Get:6 http://archive.ubuntu.com/ubuntu noble/main amd64 iptables amd64 1.8.10-3ubuntu2 [381 kB]
Get:7 http://archive.ubuntu.com/ubuntu noble/main amd64 libjansson4 amd64 2.14-2build2 [32.8 kB]
Get:8 http://archive.ubuntu.com/ubuntu noble/main amd64 libnftables1 amd64 1.0.9-1build1 [358 kB]
Get:9 http://archive.ubuntu.com/ubuntu noble/main amd64 nftables amd64 1.0.9-1build1 [69.8 kB]
Fetched 1016 kB in 0s (2744 kB/s)
debconf: delaying package configuration, since apt-utils is not installed
Selecting previously unselected package libip4tc2:amd64.
(Reading database ... 18818 files and directories currently installed.)
Preparing to unpack .../0-libip4tc2_1.8.10-3ubuntu2_amd64.deb ...
Unpacking libip4tc2:amd64 (1.8.10-3ubuntu2) ...
Selecting previously unselected package libip6tc2:amd64.
Preparing to unpack .../1-libip6tc2_1.8.10-3ubuntu2_amd64.deb ...
Unpacking libip6tc2:amd64 (1.8.10-3ubuntu2) ...
Selecting previously unselected package libnfnetlink0:amd64.
Preparing to unpack .../2-libnfnetlink0_1.0.2-2build1_amd64.deb ...
Unpacking libnfnetlink0:amd64 (1.0.2-2build1) ...
Selecting previously unselected package libnetfilter-conntrack3:amd64.
Preparing to unpack .../3-libnetfilter-conntrack3_1.0.9-6build1_amd64.deb ...
Unpacking libnetfilter-conntrack3:amd64 (1.0.9-6build1) ...
Selecting previously unselected package libnftnl11:amd64.
Preparing to unpack .../4-libnftnl11_1.2.6-2build1_amd64.deb ...
Unpacking libnftnl11:amd64 (1.2.6-2build1) ...
Selecting previously unselected package iptables.
Preparing to unpack .../5-iptables_1.8.10-3ubuntu2_amd64.deb ...
Unpacking iptables (1.8.10-3ubuntu2) ...
Selecting previously unselected package libjansson4:amd64.
Preparing to unpack .../6-libjansson4_2.14-2build2_amd64.deb ...
Unpacking libjansson4:amd64 (2.14-2build2) ...
Selecting previously unselected package libnftables1:amd64.
Preparing to unpack .../7-libnftables1_1.0.9-1build1_amd64.deb ...
Unpacking libnftables1:amd64 (1.0.9-1build1) ...
Selecting previously unselected package nftables.
Preparing to unpack .../8-nftables_1.0.9-1build1_amd64.deb ...
Unpacking nftables (1.0.9-1build1) ...
Setting up libip4tc2:amd64 (1.8.10-3ubuntu2) ...
Setting up libip6tc2:amd64 (1.8.10-3ubuntu2) ...
Setting up libnftnl11:amd64 (1.2.6-2build1) ...
Setting up libjansson4:amd64 (2.14-2build2) ...
Setting up libnfnetlink0:amd64 (1.0.2-2build1) ...
Setting up libnftables1:amd64 (1.0.9-1build1) ...
Setting up nftables (1.0.9-1build1) ...
Setting up libnetfilter-conntrack3:amd64 (1.0.9-6build1) ...
Setting up iptables (1.8.10-3ubuntu2) ...
update-alternatives: using /usr/sbin/iptables-legacy to provide /usr/sbin/iptables (iptables) in auto mode
update-alternatives: using /usr/sbin/ip6tables-legacy to provide /usr/sbin/ip6tables (ip6tables) in auto mode
update-alternatives: using /usr/sbin/iptables-nft to provide /usr/sbin/iptables (iptables) in auto mode
update-alternatives: using /usr/sbin/ip6tables-nft to provide /usr/sbin/ip6tables (ip6tables) in auto mode
update-alternatives: using /usr/sbin/arptables-nft to provide /usr/sbin/arptables (arptables) in auto mode
update-alternatives: using /usr/sbin/ebtables-nft to provide /usr/sbin/ebtables (ebtables) in auto mode
Processing triggers for man-db (2.12.0-4build2) ...
Processing triggers for libc-bin (2.39-0ubuntu8.7) ...

root@devdb01 /home/bob ➜  iptables -A INPUT -p tpc -s 10.244.85.163 --dport 22 -j ACCEPT
iptables v1.8.10 (nf_tables): unknown protocol "tpc" specified
Try `iptables -h' or 'iptables --help' for more information.

root@devdb01 /home/bob ✖ iptables -A INPUT -p tcp -s 10.244.85.163 --dport 22 -j ACCE
PT

root@devdb01 /home/bob ➜  ssh bob@devapp01
The authenticity of host 'devapp01 (10.244.102.152)' can't be established.
ED25519 key fingerprint is SHA256:Oxc1O/edoAvmRn2/u5XLSWtsq7nHuAPD/zbmn6Utnzk.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'devapp01' (ED25519) to the list of known hosts.
bob@devapp01's password: 
Welcome to Ubuntu 24.04.4 LTS (GNU/Linux 6.8.0-87-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro
Last login: Wed Dec  2 22:06:30 2026 from 10.244.85.163

bob@devapp01 ~ ➜  sudo -s

root@devapp01 /home/bob ➜  iptables -A INPUT -p tpc -s 10.244.85.163 --dport 22 -j AC
CEPT
iptables v1.8.10 (nf_tables): unknown protocol "tpc" specified
Try `iptables -h' or 'iptables --help' for more information.

root@devapp01 /home/bob ✖ iptables -A INPUT -p tpc -s 10.244.85.163 --dport 80 -j ACC
EPT
iptables v1.8.10 (nf_tables): unknown protocol "tpc" specified
Try `iptables -h' or 'iptables --help' for more information.

root@devapp01 /home/bob ✖ iptables -A INPUT -p tcp -s 10.244.85.163 --dport 80 -j ACC
EPT

root@devapp01 /home/bob ➜  iptables -A INPUT -p tcp -s 10.244.85.163 --dport 22 -j AC
CEPT

root@devapp01 /home/bob ➜  ssh bob@devdb01
bob@devdb01's password: 
Welcome to Ubuntu 24.04.4 LTS (GNU/Linux 6.8.0-87-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro
Last login: Wed Dec  2 22:07:18 2026 from 10.244.102.152

bob@devdb01 ~ ➜  ^C

bob@devdb01 ~ ✖ sudo -s

root@devdb01 /home/bob ➜  iptables -A INPUT -p tcp -s 10.244.85.163 --dport 22 -j AC
CEPT
iptables v1.8.10 (nf_tables): Chain 'AC' does not exist
Try `iptables -h' or 'iptables --help' for more information.
bash: CEPT: command not found

root@devdb01 /home/bob ✖ iptables -A INPUT -p tcp -s 10.244.85.163 --dport 22 -j AC
CEPT
iptables v1.8.10 (nf_tables): Chain 'AC' does not exist
Try `iptables -h' or 'iptables --help' for more information.
bash: CEPT: command not found

root@devdb01 /home/bob ✖ iptables -A INPUT -p tcp -s 10.244.85.163 --dport 22 -j ACCEPT

root@devdb01 /home/bob ➜  iptables -A INPUT -p tcp -s 10.244.85.163 --dport 80 -j ACC
EPT

root@devdb01 /home/bob ➜  iptables -A INPUT -p tcp -s 10.244.102.154 --dport 5432 -j 
ACCEPT

root@devdb01 /home/bob ➜  iptables -L
Chain INPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     tcp  --  10.244.85.163        anywhere             tcp dpt:ssh
ACCEPT     tcp  --  10.244.85.163        anywhere             tcp dpt:ssh
ACCEPT     tcp  --  10.244.85.163        anywhere             tcp dpt:http
ACCEPT     tcp  --  devdb01              anywhere             tcp dpt:postgresql

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         

root@devdb01 /home/bob ➜  iptables -AOUTPUT -d 10.244.102.154 -j ACCEPT

root@devdb01 /home/bob ➜  iptables -L
Chain INPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     tcp  --  10.244.85.163        anywhere             tcp dpt:ssh
ACCEPT     tcp  --  10.244.85.163        anywhere             tcp dpt:ssh
ACCEPT     tcp  --  10.244.85.163        anywhere             tcp dpt:http
ACCEPT     tcp  --  devdb01              anywhere             tcp dpt:postgresql

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     all  --  anywhere             devdb01             

root@devdb01 /home/bob ➜  iptables -A OUTPUT -p tcp -d 10.244.102.154 --dport 5432 -j
 ACCEPT

root@devdb01 /home/bob ➜  ssh bob@devapp01
bob@devapp01's password: 
Welcome to Ubuntu 24.04.4 LTS (GNU/Linux 6.8.0-87-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro
Last login: Wed Dec  2 22:09:41 2026 from 10.244.102.154

bob@devapp01 ~ ➜  sudo -s

root@devapp01 /home/bob ➜  iptables -A OUTPUT -p tcp -d 10.244.102.154 --dport 5432 -j ACCEPT

root@devapp01 /home/bob ➜  iptables -A OUTPUT -p tcp -d 10.244.229.37 --dport 80 -j A
CCEPT

root@devapp01 /home/bob ➜  iptables -L
Chain INPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     tcp  --  10.244.85.163        anywhere             tcp dpt:http
ACCEPT     tcp  --  10.244.85.163        anywhere             tcp dpt:ssh

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     tcp  --  anywhere             10.244.102.154       tcp dpt:postgresql
ACCEPT     tcp  --  anywhere             10.244.229.37        tcp dpt:http

root@devapp01 /home/bob ➜  iptables -A OUTPUT -p tcp --dport 80 -j DROP

root@devapp01 /home/bob ➜  iptables -A OUTPUT -p tcp --dport 443 -j DROP

root@devapp01 /home/bob ➜  iptables -L -n
Chain INPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     6    --  10.244.85.163        0.0.0.0/0            tcp dpt:80
ACCEPT     6    --  10.244.85.163        0.0.0.0/0            tcp dpt:22

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     6    --  0.0.0.0/0            10.244.102.154       tcp dpt:5432
ACCEPT     6    --  0.0.0.0/0            10.244.229.37        tcp dpt:80
DROP       6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:80
DROP       6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:443

root@devapp01 /home/bob ➜  iptables -A OUTPUT -p tcp --dport 443 -j ACCEPT

root@devapp01 /home/bob ➜  iptables -L -n
Chain INPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     6    --  10.244.85.163        0.0.0.0/0            tcp dpt:80
ACCEPT     6    --  10.244.85.163        0.0.0.0/0            tcp dpt:22

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     6    --  0.0.0.0/0            10.244.102.154       tcp dpt:5432
ACCEPT     6    --  0.0.0.0/0            10.244.229.37        tcp dpt:80
DROP       6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:80
DROP       6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:443
ACCEPT     6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:443

root@devapp01 /home/bob ➜  iptables -A OUTPUT -p tcp -d github.com --dport 443 -j ACC
EPT

root@devapp01 /home/bob ➜  iptables -L -n
Chain INPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     6    --  10.244.85.163        0.0.0.0/0            tcp dpt:80
ACCEPT     6    --  10.244.85.163        0.0.0.0/0            tcp dpt:22

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     6    --  0.0.0.0/0            10.244.102.154       tcp dpt:5432
ACCEPT     6    --  0.0.0.0/0            10.244.229.37        tcp dpt:80
DROP       6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:80
DROP       6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:443
ACCEPT     6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:443
ACCEPT     6    --  0.0.0.0/0            140.82.121.3         tcp dpt:443

root@devapp01 /home/bob ➜  iptables -I OUTPUT -p tcp -d github.com --dport 443 -j ACC
EPT

root@devapp01 /home/bob ➜  iptables -L -n
Chain INPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     6    --  10.244.85.163        0.0.0.0/0            tcp dpt:80
ACCEPT     6    --  10.244.85.163        0.0.0.0/0            tcp dpt:22

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     6    --  0.0.0.0/0            140.82.121.3         tcp dpt:443
ACCEPT     6    --  0.0.0.0/0            10.244.102.154       tcp dpt:5432
ACCEPT     6    --  0.0.0.0/0            10.244.229.37        tcp dpt:80
DROP       6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:80
DROP       6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:443
ACCEPT     6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:443
ACCEPT     6    --  0.0.0.0/0            140.82.121.3         tcp dpt:443

root@devapp01 /home/bob ➜  