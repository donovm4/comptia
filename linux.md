# Linux+ Certification

`LDAP` | Lightweight Directory Access Protocol
- directory service protocol that runs over TCP|IP
  - defines **tasks clients can / cannot do** while accessing directory database
  - defines **query form**
  - defines **how the directory server will respond**

`PKI` | Public Key Infrastructure

`TCP` | Transmission Control Protocol

`IP`| Internet Protocol

`SSH` | Secure Shell

`TLS` | Transport Layer Security

`PATH`
- stores locations of commands to be used by shell

`LVM` | logical volume manager
- tool for logical volume management
  - allocating disks
  - striping
  - mirroring
  - resizing

`SSL` | Secure Sockets Layer
- security protocol
- encrypts data between web server and browser 

`RAID` | Redundant Array of Independent Disks
- storage technology combining multiple physical drives into single logical unit
- improves data storage performance, capacity, reliability


## Commands

`echo`
- display message on cmd line

`chage` | change age
- control password expiration, expiry warnings, idle days

`chgrp` | change group
- change group ownership of file or directory

`chmod` | change modification
- modify permissions of file or directory
  > only _file_ / _directory owner_ or _System Admin_ can change permissions

`chown` | change ownership
- change owner and/or group of file or directory

`cp` | copy

`iftop`
- displays bandwidth usage information

`mdadm` | multi-device administration
- manage RAID systems

`mv` | move

`multipathd` 
- check and display path information
  > daemon manages path and reconfigures network map

`nmap` | Nmap
- displays network configuration of remote system
  - ports
  - firewall status
  - OS ID

`lvdisplay`
- shows current config and attributes of logical volumes

`lvscan`
- scans for logical volumes on physical devices

`ping`
- checks network connectivity between client and server

`pvscan`
- scan for physical devices / volumes

`du` | disk usage

`df` | disk free

`top`
- displays processes consuming system resources

`openssl`

`host`
- tests name resolution to IP address(es)

## RAID Levels

### RAID 0

### RAID 1

### RAID 2

### RAID 4

### RAID 5

### RAID 6

### RAID 1+0

## Docker

`docker pull`
- download image from registry

`docker info`
- display system-wide container info
  - running containers
  - paused containers
  - stopped containers

`docker ps`
- list containers on system
  - creation date
  - uptime
  - ports in use

`docker push`
- upload image to registry

## Unit (?)

**default.target** unit files point to file used on system start-up process
 - choices:
   - **graphical.target** to start graphical sessions or system services
   - **multi-user.target** for setting up multi-user system (_non-graphical_)

**rescue.target** unit files take system into single user environment

## Processes

**systemd** (previously _sysvinit_)
- init system that controls when and how services start
- first process to start (after the kernel)