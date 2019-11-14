To make a static version on Grendel, replace std/linux_grendel with std/linux_mds_static in the configure line.  Thus, the sequence is now
 
dsys clean
dsys config –g std/linux_mds_static
dsys build
dsys load
