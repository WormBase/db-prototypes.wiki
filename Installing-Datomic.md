## System Requirements

TLDR: plenty of memory.

Datomic likes memory.  4GiB of Java heap is the recommended minimum for a production transactor.  For high-intensity writes (e.g. full-Wormbase imports), I've found 6GiB to be better (probably because the storage engine is running in the same JVM for free storage -- 4GiB is probably enough if you're running with external storage).

Memory is potentially even more important for Datomic **peer** processes.  2GiB of Java heap as an absolute minimum, but more is better.

When using the Free or Dev storage engines, the actual data storage uses [H2](http://www.h2database.com/html/main.html) (running in-process in the transactor's JVM).  This is pretty fast, but seems to be quite sensitive to the access latency of underlying storage.  Best performance is on non-virtualized machines with directly-connected (ideally PCIe) SSDs.

Actual storage requirements can be surprisingly small.  The core WormBase data set (as of WS249) takes <10GiB in Datomic.  If you add the full set of Feature_data and Homol_data, this rises to ~20GiB.  Still substantially smaller than ACeDB.  (NB. Datomic is believed to compress all data at rest).

### AWS

When using Free or Dev storage, we want SSD storage, not basic EBS.  

I suspect we'd do better using directly attached ephemeral storage as much as possible and only relying on EBS as backing store.  There are some (not-Datomic-specific) suggestions for how to set this up [here](http://hatim.eu/2014/05/24/leveraging-ssd-ephemeral-disks-in-ec2-part-1/), but needs someone with full admin rights to the AWS instance to test this stuff.

Given that Datomic tends to be more memory intensive than CPU intensive, it's probably worth investigating the EC2 "r3" family of instance types.

## Java

Java 7 is the minimum requirement.  Java 8 will give better performance.  Historically, I've preferred to use Oracle's JVM builds, but OpenJDK seems to be fine now.  When working on Linux, I used the [Zulu](http://www.azulsystems.com/products/zulu) builds of OpenJDK (these are likely to be better-tested than most Linux-distro builds...).  Zing would probably perform nicely...

## Transactor config.

## Ports

By default, Datomic Free binds ports 4334 (main Datomic message-bus port), 4335 and 4336 (both relating to the storage).  Datomic expects access control to be implemented elsewhere in the stack, so we don't want these ports open to the public.

## Running it

