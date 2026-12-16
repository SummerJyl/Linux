# Linux Server Tech

Lab notes and problem write-ups from my Linux Server Tech course, run on KVM VMs in NETLAB+.

## Labs

| Lab | Topic | What I built |
|-----|-------|--------------|
| 6A | Self-signed certificates | HTTPS on Apache2 and on nginx (server `lst2`), tested from a DHCP client with `curl -k` |
| 6B | MariaDB replication | MariaDB on `lst2` (primary) replicating the `emp` database to `lst1` (secondary) |

## Notes

- [Lab 6A and 6B problem notes](lab-notes.md): problems I hit, their causes and fixes

## Environment

- Ubuntu and Debian VMs on a KVM host, managed with `virsh` and Virtual Machine Manager
- Apache 2.4, nginx, MariaDB 11.8

## Not included

Private keys and certificates (`*.key`) are kept out of this repo.
