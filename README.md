# Dator- och internetteknik (DA216A)

Lab work from this course at Malmö University. The course covered computer networks and the internet, from the Linux command line and IP addressing to routing between networks, transport over TCP and UDP, HTTP and REST APIs, and application layer protocols.

This repository has no code. The labs were done during the lab sessions, and the Lab 4 code is not included here.

| Assignment | What it was about |
|---|---|
| Lab 1 | Linux command line on a Raspberry Pi and a static IP network |
| Lab 2 | Subnetting, DHCP, static routes and a firewall on OpenWRT routers, and a UDP chat program in Java |
| Lab 3 | Distance vector routing with RIP, simulated on paper |
| Lab 4 | A REST API in Java with Javalin, and protocol analysis in Wireshark |
| Protocols Party | A written report on the SSH protocol |

## Lab 1: Linux and a static IP network

The first part was the Linux command line on a Raspberry Pi. It covered moving around the file system and handling files with commands such as `ls`, `cd`, `cp`, `mv`, `rm`, `cat` and `vi`, file permissions with `chmod`, `chown` and `chgrp`, and processes with `ps`, `top` and `kill`, including a small bash script run in the background. The graded part was setting up a static IP network. Two computers were first connected point to point and then in a larger network, with addresses set by hand with `ifconfig` and the connections tested with `ping`.

## Lab 2: Private and public networks with OpenWRT

Each group got a LinkStar-H68K router running OpenWRT and a Raspberry Pi as a host. The shared class C network 192.168.10.0 was split into 32 subnets with the mask /29, and each group calculated its own network address, host range and broadcast address. The router was given a static address on its private network and handed out addresses to the Raspberry Pi over DHCP. The configuration was also read directly in `/etc/config/network` and `/etc/config/dhcp` over SSH.

All routers were then connected in a shared "public" network, 192.168.20.0/24. Static routes to the other groups' private networks and changes to the firewall zones let a host in one group's network reach hosts in the others, which was shown with `ping`. The last part was a simple chat program in Java on the Raspberry Pi, where a client sends each line as a UDP packet to a server running in another group's network.

## Lab 3: Distance vector routing

Each student in a group of four to six acted as a router running RIP, with two /28 backbone networks to the neighbouring routers and one /24 network of its own. Working on paper, the routers exchanged distance vectors with their neighbours and updated their forwarding tables until the network converged. Packets handed out by the lab assistants were then forwarded hop by hop using those tables. Finally one link was broken, with the cost set to 16 for "no route", and the network was run again to see how it reconverged, including the slow convergence problem where a router learns a route back through itself.

## Lab 4: REST API and protocol analysis

The REST API was for an online library service, written in Java as a Maven project in IntelliJ with the Javalin library. Books are stored in memory in a `HashMap` and sent as JSON. The endpoints list all books with `GET /books`, and get, add, update and remove a single book with `GET`, `POST`, `PUT` and `DELETE` on `/book`, returning status 404 when a book does not exist. The API was tested with Hoppscotch. In the second part the traffic was captured in Wireshark to follow the IP packets, the TCP handshake, the HTTP request and response, and the closing of the TCP connection.

## Protocols Party: SSH

The assignment was to study an application layer protocol and present it. SSH was chosen and handed in as a written report. The report covers why SSH replaced Telnet, how a session runs over TCP and how its packets are built, authentication with a private and a public key, tunnelling, and file transfer with SFTP and SCP.
