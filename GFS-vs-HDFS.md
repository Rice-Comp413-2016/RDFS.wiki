# GFS vs HDFS
## Overview
This page basically tracks some of the key differences between the file system described in the GFS paper and HDFS's implementation. 

1. HDFS only supports appends. It does not support writing to a specific point as described in the GFS paper. So it is an actual Write-Once-Read-Many file system.
