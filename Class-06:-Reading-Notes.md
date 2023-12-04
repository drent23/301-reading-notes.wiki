# Network Address Translation [Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)
- NAT is a protocol that is very important for connecting to the Internet, and IT professionals must understand how to implement it properly in their networks to ensure users are able to maintain reliable connections. 

## What is the main purpose for implementing NAT on a network?
- Ther main purpose of NAT is to allow multiple devices to access the Internet through a single public address.

## At what layer of the OSI model does NAT happen?
- 3

## What happens to packets when NAT runs out of addresses in the pool of available IPs?
- If NAT runs out of address, then the packets will be dropped and an Internet Control Message Protocol (ICMP), or Ping, host unreachable packet to the destination is sent.

## What disadvantage does using NAT pose for routers?
- NAT's disadvantages to routers include complicating tunneling protocols, like IPsec, and tampering - which should be done at the transport layer, not network layer. 

## Things I want to know more about
- I would like more practice configuring and implementing NAT in some virtual networks. 