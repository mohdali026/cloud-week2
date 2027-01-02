# Day 8: permissions, processes and subnets

## Permissions
- chmod 640 allows the owner, the group and all others this: The owner can read and write, the group can only read, and others have no permissions.
- The password file gets 600, because: Only the owner should be able to read and modify confidential information. Group members and other users should not have access.

## Processes
- The program that ate the processor: stock-sync.sh, because it continuously executed an infinite loop without any pause.
- I stopped it with this command: kill PID, after identifying the actual process ID using ps aux.
- "Address already in use" means: Another program is already using the same network port. We must stop the existing program or use a different port.

## Subnets
## Subnets

- The subnet I chose for Sales, and why this size: I chose 192.168.20.0/26 because Sales requires 50 devices. A /26 subnet provides 64 total IP addresses and 62 usable IP addresses, which is sufficient for the Sales department.
## For my mentor
## For my mentor

- The hardest part today: Calculating subnet ranges and assigning IP addresses without overlapping networks.
- One question I still have: How can we expand an existing subnet without interrupting the running services?