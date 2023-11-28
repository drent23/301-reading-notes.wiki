# Network scanning with NMAP [What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques/) [Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)
- Understanding network protocols and their respective ports allows IT professionals to better manage their networks and troubleshoot issues.

## What is a port? Describe it with an analogy that would help a family member understand.
- Ports are virtual locations where network communications take place. A good analogy of a network port would be an office or employee extension after calling the main organization's business phone number. 

## What does a port scanner send to a port to check the current status?
- The scanner sends a TCP or UDP packet to check statuses. 

## When a port scanner sends a request to connect, what are the three possible responses? Describe them.
- The 3 port responses are: 1) open/accepted where the port "asks" what it can do for a user; 2) closed/not listening where the port is unavailable or busy; and 3) filtered/dropped/blocked where the port doesn't even waste its time responding. 

## What is the difference between TCP and UDP?
- TCP provides reliability with a 3 way handshake involving acknowledgments, and UDP only cares about speed, not reliability. 


## List and describe the ports used for the following:
- Telnet: Port 23 enables remote connections between computers.
- SSH: Port 22 enables secure remote connections between computers by providing encryption, and it's more commonly used today over Telnet.
- DNS: Port 53 enables domain name resolution, meaning it converts the name of the website into an IP address of the service. 
- SMTP: Port 25 enables unsecure email message sending, and Port 587 provides secure email sending by using TLS. 
- HTTP: Port 80 enables web server communications through nonencrypted channels.
- HTTPS: Port 443 enables web server communications using encryption such as SSL or TLS.
- RDP: Port 3389 enables remote access to other computers' desktops.
- Ping: Ping is a connectionless protocol used to verify connectivity. 

## Things I want to know more about
- I would like to have most of the widely used ports memorized as well as have a better understanding of port scanners and how they can be configured to better protect networks. 