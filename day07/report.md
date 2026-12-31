# Day 7: files, users and IP addresses

## Users and groups
- Nobody should work as root all day, because: A small mistake can damage the entire system. Using sudo only when required improves security.
- If I forget the a in usermod -aG, this happens: The user loses membership in other supplementary groups and becomes a member of only the specified supplementary group.

## My IP addresses (only the first two parts, like 192.168.x.x)
- Laptop, private: 172.20.xx
- Phone on Wi-Fi, private: 192.168.x.x
- Codespace, private: 10.0.x.x
- Laptop, public: 49.36.x.x
- Phone on mobile data, public: 49.36.x.x
- Codespace, public: 49.36.x.x
- Laptop and phone on the same Wi-Fi share one public address, because: The router uses NAT to allow multiple devices to access the internet using the same public IP address.
- Does the shop's database server need a public address, and why: No, because only the web server needs to communicate with the database server. A private IP address reduces direct exposure to the internet.

## For my mentor
- The hardest part today: Switching between Linux user accounts and understanding user permissions.
- One question I still have:  Why did the sudo command ask for a password while switching to Asha's account?
