# Baseline

Configuration that every Host gets, independent of the Services it runs.

## Language

**Host**:
One physical or virtual machine with a general-purpose operating system that this repository manages.
_Avoid_: Node, server, box

**Baseline**:
The configuration that every Host gets: initial setup, packages, and hardening. Part of it applies to every Host and part of it is specific to a Platform.
_Avoid_: Common, base, bootstrap

**Service**:
One application that runs on one or more Hosts, with its own context directory.
_Avoid_: App, workload, stack

**Admin User**:
The one human operator account on a Host. It logs in with an SSH key and has full sudo access. Automation connects as this account too.
_Avoid_: Root, ansible user, service account

**Platform**:
The operating system family and release that a Host runs, for example Ubuntu Server 26.04 LTS. Each Host has exactly one Platform.
_Avoid_: Distro, flavour, OS image

**System Disk**:
The disk on a Host that holds the operating system.
_Avoid_: System SSD, OS disk, boot disk

**Data Disk**:
A disk on a Host that holds the data of one Service and not the operating system.
_Avoid_: Data drive, storage disk, volume
