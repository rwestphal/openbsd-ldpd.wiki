## Install

In order to test VPLS support on OpenBSD, the following software needs to be upgraded: kernel, ifconfig, ldpd and ldpctl. Rafael Zalamena did set up a repository with all these software plus a script to build and install everything:
<pre>
$ git clone https://github.com/rzalamena/vpls-src.git
$ cd vpls-src
$ git checkout -b develop origin/develop
$ sh build.sh -k -i -l
# tar -C / -xvzphf vpls.tgz
</pre>

A reboot is required to load the new kernel.

## Topology

In this topology there are 4 PE routers, 4 CE routers and one P router (not attached no any consumer site). PE1 (IOS-XE), PE2 (IOS-XE) and PE3 (OpenBSD) share the same VPLS membership. PE3 (IOS) doesn't not support VPLS, but supports VPWS (aka PWE3). A VPWS was then configured between PE4 and PE3. Since VPLS is a superset of VPWS when the layer 2 encapsulation is Ethernet, everything works as expected.

![](https://sockaddr.files.wordpress.com/2015/03/vpls1.png)

## Configuration

#### OpenBSD
The first step is to set up the interfaces:
* A loopback interface is required for the targeted neighbors;
* A bridge(4) interface is required for each VPLS;
* A mpw(4) interface is required for each pseudowired;
* All the local and mpw(4) interfaces should be attached to the VPLS's bridge(4) interface.
<pre>
ifconfig lo1 alias 4.4.4.4 netmask 255.255.255.255
ifconfig em2 10.0.4.4/24 mpls
ifconfig em1 up
ifconfig bridge0 create
ifconfig bridge0 up
ifconfig mpw0 create
ifconfig mpw0 up
ifconfig mpw1 create
ifconfig mpw1 up
ifconfig mpw2 create
ifconfig mpw2 up
ifconfig bridge0 add em1
ifconfig bridge0 add mpw0
ifconfig bridge0 add mpw1
ifconfig bridge0 add mpw2
</pre>

ospfd.conf:
<pre>
router-id 4.4.4.4

area 0.0.0.0 {
        interface lo1
        interface em2
}
</pre>

ldpd.conf:
<pre>
router-id 4.4.4.4
 
interface em2
 
neighbor 5.5.5.5 {
        password openbsd
}
 
l2vpn CUST_A type vpls {
        bridge bridge0
        interface em1
 
        pseudowire mpw0 {
                neighbor 1.1.1.1
                pw-id 100
        }
        pseudowire mpw1 {
                neighbor 2.2.2.2
                pw-id 100
        }
        pseudowire mpw2 {
                neighbor 3.3.3.3
                pw-id 200
        }
}
</pre>

#### Cisco routers
CE1 (IOS):
<pre>
interface FastEthernet0/0
 ip address 172.16.1.1 255.255.255.0
 !
!
</pre>

CE2 (IOS):
<pre>
interface FastEthernet0/0
 ip address 172.16.1.2 255.255.255.0
 !
!
</pre>

CE3 (IOS):
<pre>
interface FastEthernet0/0
 no ip address
 !
!
interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.3 255.255.255.0
!
</pre>

CE4 (IOS):
<pre>
interface FastEthernet0/0
 ip address 172.16.1.4 255.255.255.0
 !
!
interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.4 255.255.255.0
!
</pre>

PE1 (IOS-XE):
<pre>
l2vpn vfi context VFI 
 vpn id 1
 member pseudowire1
!
bridge-domain 1 
 member GigabitEthernet1 service-instance 1
 member vfi VFI
!
interface Loopback1
 ip address 1.1.1.1 255.255.255.255
 ip ospf 1 area 0
!
interface pseudowire1
 encapsulation mpls
 neighbor 4.4.4.4 100
 control-word exclude
!
interface GigabitEthernet1
 no ip address
 service instance 1 ethernet
  encapsulation untagged
 !
!
interface GigabitEthernet2
 ip address 10.0.1.1 255.255.255.0
 ip ospf 1 area 0
 mpls ip
!
router ospf 1
</pre>

PE2 (IOS-XE):
<pre>
l2vpn vfi context VFI 
 vpn id 2
 member 4.4.4.4 100 encapsulation mpls
!
bridge-domain 1 
 member GigabitEthernet2 service-instance 1
 member vfi VFI
!
interface Loopback1
 ip address 2.2.2.2 255.255.255.255
 ip ospf 1 area 0
!
interface GigabitEthernet1
 ip address 10.0.2.2 255.255.255.0
 ip ospf 1 area 0
 mpls ip
!
interface GigabitEthernet2
 no ip address
 service instance 1 ethernet
  encapsulation untagged
 !
!
router ospf 1
</pre>

PE3 (IOS):
<pre>
interface Loopback1
 ip address 3.3.3.3 255.255.255.255
 ip ospf 1 area 0
 !
!
interface FastEthernet0/0
 no ip address
 xconnect 4.4.4.4 200 encapsulation mpls
 !
!
interface FastEthernet1/0
 ip address 10.0.3.3 255.255.255.0
 ip ospf 1 area 0
 mpls ip
 !
!
router ospf 1
</pre>

P (IOS):
<pre>
interface Loopback1
 ip address 5.5.5.5 255.255.255.255
 ip ospf 1 area 0
 !
!
interface FastEthernet0/0
 ip address 10.0.1.5 255.255.255.0
 ip ospf 1 area 0
 mpls ip
 !
!
interface FastEthernet1/0
 ip address 10.0.3.5 255.255.255.0
 ip ospf 1 area 0
 mpls ip
 !
!
interface FastEthernet1/1
 ip address 10.0.4.5 255.255.255.0
 ip ospf 1 area 0
 mpls ip
 !
!
interface FastEthernet2/0
 ip address 10.0.2.5 255.255.255.0
 ip ospf 1 area 0
 mpls ip
 !
!
router ospf 1
</pre>

## Verification
<pre>
$ ldpctl show neighbor 
ID              State              Address         Uptime    
2.2.2.2         OPERATIONAL        2.2.2.2         00:52:53       
1.1.1.1         OPERATIONAL        1.1.1.1         00:52:54       
3.3.3.3         OPERATIONAL        3.3.3.3         00:52:54       
5.5.5.5         OPERATIONAL        5.5.5.5         01:36:05

$ ldpctl show discovery
ID              Type      Source          Holdtime 
5.5.5.5         Link      em2             15       
3.3.3.3         Targeted  3.3.3.3         45       
2.2.2.2         Targeted  2.2.2.2         45       
1.1.1.1         Targeted  1.1.1.1         45      
</pre>

<pre>
$ ldpctl show lib
Destination          Nexthop           Local Label    Remote Label   In Use    
1.1.1.1/32           2.2.2.2           19             17             no
1.1.1.1/32           1.1.1.1           19             Pop tag        no
1.1.1.1/32           3.3.3.3           19             20             no
1.1.1.1/32           5.5.5.5           19             16             yes
2.2.2.2/32           2.2.2.2           20             Pop tag        no
2.2.2.2/32           1.1.1.1           20             20             no
2.2.2.2/32           3.3.3.3           20             21             no
2.2.2.2/32           5.5.5.5           20             17             yes
3.3.3.3/32           2.2.2.2           21             21             no
3.3.3.3/32           1.1.1.1           21             21             no
3.3.3.3/32           3.3.3.3           21             Pop tag        no
3.3.3.3/32           5.5.5.5           21             18             yes
4.4.4.4/32           2.2.2.2           3              22             no
4.4.4.4/32           1.1.1.1           3              22             no
4.4.4.4/32           3.3.3.3           3              23             no
4.4.4.4/32           5.5.5.5           3              19             no
5.5.5.5/32           2.2.2.2           22             16             no
5.5.5.5/32           1.1.1.1           22             16             no
5.5.5.5/32           3.3.3.3           22             16             no
5.5.5.5/32           5.5.5.5           22             Pop tag        yes
10.0.1.0/24          2.2.2.2           23             20             no
10.0.1.0/24          1.1.1.1           23             Pop tag        no
10.0.1.0/24          3.3.3.3           23             19             no
10.0.1.0/24          5.5.5.5           23             Pop tag        yes
10.0.2.0/24          2.2.2.2           24             Pop tag        no
10.0.2.0/24          1.1.1.1           24             18             no
10.0.2.0/24          3.3.3.3           24             18             no
10.0.2.0/24          5.5.5.5           24             Pop tag        yes
10.0.3.0/24          2.2.2.2           25             19             no
10.0.3.0/24          1.1.1.1           25             19             no
10.0.3.0/24          3.3.3.3           25             Pop tag        no
10.0.3.0/24          5.5.5.5           25             Pop tag        yes
10.0.4.0/24          2.2.2.2           3              18             no
10.0.4.0/24          1.1.1.1           3              17             no
10.0.4.0/24          3.3.3.3           3              17             no
10.0.4.0/24          5.5.5.5           3              Pop tag        no
</pre>

<pre>
$ ldpctl show l2vpn pseudowires
Interface   Neighbor        PWID           Status    
mpw2        3.3.3.3         200            UP        
mpw1        2.2.2.2         100            UP        
mpw0        1.1.1.1         100            UP
</pre>

<pre>
$ ldpctl show l2vpn bindings  
Neighbor: 1.1.1.1 - PWID: 100 (Ethernet)
            Label          Group-ID       MTU       
  Local     18             0              1500
  Remote    27             0              1500
Neighbor: 2.2.2.2 - PWID: 100 (Ethernet)
            Label          Group-ID       MTU       
  Local     17             0              1500
  Remote    24             0              1500
Neighbor: 3.3.3.3 - PWID: 200 (Ethernet)
            Label          Group-ID       MTU       
  Local     16             0              1500
  Remote    24             0              1500
</pre>

<pre>
$ ifconfig mpw0
mpw0: flags=51<UP,POINTOPOINT,RUNNING> mtu 1500
        priority: 0
        encapsulation-type ethernet
        mpls label: local 18 remote 27
        neighbor: 1.1.1.1
        groups: mpw
$ ifconfig mpw1
mpw1: flags=51<UP,POINTOPOINT,RUNNING> mtu 1500
        priority: 0
        encapsulation-type ethernet, control-word
        mpls label: local 17 remote 24
        neighbor: 2.2.2.2
        groups: mpw
$ ifconfig mpw2
mpw2: flags=51<UP,POINTOPOINT,RUNNING> mtu 1500
        priority: 0
        encapsulation-type ethernet, control-word
        mpls label: local 16 remote 24
        neighbor: 3.3.3.3
        groups: mpw
</pre>