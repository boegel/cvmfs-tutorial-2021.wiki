# CernVM-FS tutorial - practical overview for hands-on exercises

## Day 1 (Tue)
The participants will set up a **Stratum 0**, which hosts the contents of the repository, and a CernVM-FS **client** that connects to the Stratum 0. For now, they can use their login node as client.

### Requirements

* 2 VMs

### Login node (+ client)

- CentOS 7;
- 1-2 cores;
- 2-4GB of RAM;
- few GBs of storage for the CernVM-FS cache;
- should allow incoming SSH connections from anywhere;

### Stratum 0

- CentOS 7;
- 2 cores;
- 4-8GB of RAM;
- few GBs of storage for hosting CernVM-FS repository;
- should allow incoming connections from the other VMs on port 22 (SSH) and 80 (Apache);

## Day 2 (Wed)

In addition to the Stratum 0 and client/login machine, the participants will set up a **Stratum 1** (mirror of the Stratum 0), a **Squid proxy** (additional cache layer), and a separate **client**. This client will not directly connect to the Stratum 0 anymore (as on day 1), but use the proxy and Stratum 1.

### Requirements

* 2 VMs from day 1
* 3 additional VMs

### Stratum 1

- CentOS 7;
- 2 cores;
- 4-8GB of RAM;
- few GBs of storage for the mirror of the repository;
- should allow incoming connections from the other VMs on port 22 (SSH), 80 (Squid frontend), and 8000 (Squid frontend);

### Squid proxy
- CentOS 7;
- 1-2 cores;
- 2-4 GB of RAM;
- few GBs of storage for the Squid cache;
- should allow incoming connections from the other VMs on port 22 (SSH) and 3128 (Squid);

### Client

- CentOS 7;
- 1-2 cores;
- 2-4 GB of RAM;
- few GBs of storage for the CernVM-FS cache;
- should allow incoming connections from the other VMs on port 22 (SSH);


## Day 3 (Thu)

Now that all the required CernVM-FS infrastructure is in place, the participants will do some real stuff, e.g. ingest more files to their repository. They will not need additional resources / virtual machines on this day.

### Requirements

* 5 VMs from day 1+2