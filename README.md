# Network Lab: Linux + Windows 11 on VirtualBox

Virtual network with two machines in VirtualBox, with static IPs and ping connectivity testing.

## Topology
| Machine | Operating System | IP Address |
| --- | --- | --- |
| Linux | Linux | 10.10.10.10 |
| Windows 11 | Windows | 10.10.10.20 |

## What I did
- Installed Linux and Windows 11 virtual machines in VirtualBox
- Configured both machines on the same virtual network
- Set static IPs on both machines, in the 10.10.10.x range
- Tested ping in both directions

## Troubleshooting
The ping from Linux to Windows failed at first. Windows Firewall was blocking ICMP echo requests, so I enabled the inbound rule to allow them. After that, the ping worked in both directions.

## What I learned
- How static IP addressing works
- How to test connectivity between two machines
- How a firewall can block ping even when the network is configured correctly
