Welcome to the StoneNeedle wiki!

1. Overview
StoneNeedle contains NVMe driver patch and proc file system patch, and both are running in kernel space.
The NVMe device driver patch code is a bunch of C code within NVMe driver. Its responsibility is to monitor I/O requests and calculate required profiling metrics value.
The Linux proc file system patch exposes the StoneNeedle controlling trigger and the metrics data from kernel space to user space. User can start/stop workload data capturing, and access the I/O profiling data via this proc file system interface. Figure 1-1 shows the architecture of StoneNeedle.
 
Figure 1-1 Architecture of StoneNeedle
