On those machines where Basis is installed (e.g., Singe and Grendel at LLNL) one can install UEDGE with Basis. Furthermore, one can make a static executable there and subsequently ship it to compatible Linux systems.

On Grendel,

* dsys clean
* dsys config –g std/linux_grendel
* dsys build
* dsys load

The flag -g for debug version, -o for optimized version. On Singe, use linux_singe instead of linux_grendel.


To make a static version on Grendel (not possible on Singe),
 
* dsys clean
* dsys config –g std/linux_mds_static
* dsys build
* dsys load
