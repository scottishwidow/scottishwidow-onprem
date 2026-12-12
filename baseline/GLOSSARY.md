# Baseline

Terms that apply to every Host and every Service.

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
The one account on a Host for a human user. It logs in with an SSH key and has full sudo access. Automation connects as this account too.
_Avoid_: Root, ansible user, service account

**Platform**:
The operating system family and release that a Host runs. Each Host has exactly one Platform.
_Avoid_: Distro, flavour, OS image

**Platform Group**:
The inventory group that holds all Hosts of one Platform. The variables of the group set the Platform of each Host in it.
_Avoid_: OS group, distro group

**Control Node**:
The machine that runs Ansible and holds the private SSH key of the Admin User. It is not a Host.
_Avoid_: Control machine, workstation, laptop

**System Disk**:
The disk on a Host that holds the operating system.
_Avoid_: System SSD, OS disk, boot disk

**Data Disk**:
A disk on a Host that holds the data of one Service and not the operating system.
_Avoid_: Data drive, storage disk, volume
