# DHCP Troubleshooting
## 1. What is DHCP?
DHCP stands for Dynamic Host Configuration Protocol.

It automatically assigns IP addresses and network configuration to devices.

## 2. What is APIPA?
APIPA stands for Automatic Private IP Addressing.

When a device cannot obtain an IP address from a DHCP server, Windows may automatically assign an address starting with 169.254.x.x.

### 3. Common DHCP Issues
- • DHCP server is unavailable.
- • Network connection problems.
- • Incorrect IP configuration.
- • Device cannot obtain an IP address automatically.

### 4. Troubleshooting Steps
1. Check the network connection.
2. Run ipconfig /all.
3. Check the IPv4 Address.
4. Check whether DHCP is enabled.
5. Check the DHCP Server address.
6. Investigate the DHCP server or network connection if the device has an APIPA address.

### 5. Useful Command
ipconfig /all
This command displays detailed network configuration, including DHCP information.

### 6. Practical Learning
Practiced checking IP configuration using Command Prompt and identifying DHCP-related network information
