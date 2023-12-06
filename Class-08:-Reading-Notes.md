# Readings: RADIUS Authentication [Computer Network - AAA (Authentication, Authorization and Accounting)](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/) [RADIUS Concepts](https://archive.is/27Y19)

## Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
- The 3 A's of "AAA" are authentication - which deals with permissions, authorization - which manages what users can do, and accounting - which monitors and records what users do while using resources. In an analogy, it's like a bank worker's daily routine.  The keys gets them in the door, their badge enables them to access the vault, and it's all being recorded on camera. 

## What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
-  If the ACS server fails, the administrator should mention using the local database of the device as a backup.

## What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
- The Network Access Server, or NAS, sends authentication requests to the ACS server.
![image](https://github.com/drent23/301-reading-notes/assets/122935549/1495a696-13f1-411f-961a-56ee3954f159) Source: (https://www.geeksforgeeks.org/what-is-aaa-authentication-authorization-and-accounting/)


## What are the benefits of using RADIUS for authentication and authorization?
- RADIUS enables a company to maintain user profiles in a central [database](https://archive.is/o/27Y19/https://www.techtarget.com/searchdatamanagement/definition/database) that all remote servers can share. Having a central database provides better security, enabling a company to set up a policy that can be applied at a single administered network point. A central database also makes it easier to track usage for billing for the network access or internet service provider and for keeping network statistics. Source: (https://archive.is/27Y19#selection-875.0-879.340)

## What is RADIUS and what does it stand for?
- RADIUS (Remote Authentication Dial-In User Service) is a client-server protocol and software that enables remote access servers to communicate with a central server to authenticate dial-in users and authorize their access to the requested system or service. Source: (https://archive.is/27Y19#selection-871.0-871.257)

## Research: What encryption algorithms does RADIUS use?
- RADIUS uses MD5 XORing with a shared secret encryption. Source: (https://docs.oracle.com/cd/E19957-01/805-6061/archi-19/index.html#:~:text=The%20encryption%20mechanism%20is%20MD5%20XORing%20with%20a%20shared%20secret.)

## Things I want to know more about
-  I would like to get some practical exercise with RADIUS to see how it's implemented and all of its benefits. 