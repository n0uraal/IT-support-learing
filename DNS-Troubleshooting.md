# DNS Troubleshooting
## 1. Overview
DNS (Domain Name System) translates domain names into IP addresses.

For example, when a user enters google.com, DNS helps the computer find the corresponding IP address.

## 2. Common Symptoms
• Websites do not open using domain names.
• Websites may work when accessed using an IP address.
• DNS lookup requests may fail or time out.

## 3. Troubleshooting Commands
### Check DNS Resolution

nslookup google.com
This command queries the DNS server to find the IP address associated with a domain name.

### Test Network Connectivity

ping google.com
This command tests name resolution and attempts to check connectivity to the resolved IP address.

## 4. Practical Testing
The following commands were tested on a Windows computer:

• nslookup google.com — returned a DNS response with IP address information.
• ping google.com — received replies without an error message.

## 5. Findings
DNS resolution was successful during testing.

A successful DNS lookup does not necessarily mean that the website or all network services are working correctly.

A failed ping does not always indicate a DNS problem, because ICMP traffic may be blocked.

## 6. Conclusion
DNS troubleshooting helps identify whether a problem is related to domain name resolution or network connectivity

6. Conclusion
DNS troubleshooting helps identify whether a problem is related to domain name resolution or network connectivity
