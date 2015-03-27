![](https://sockaddr.files.wordpress.com/2015/03/vpls1.png)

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