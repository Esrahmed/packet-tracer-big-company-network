# Packet Tracer Company Network

A small company network designed and built in Cisco Packet Tracer by Esraa Ahmed Abdelghafour.

## Overview
The network connects a headquarters and a branch office. It includes multiple departments on separate VLANs, dynamic routing, automatic addressing, name resolution, a web server and access control.

## Features
- VLANs for each department (Admin, Accounts, Sales, HR)
- OSPF dynamic routing between HQ and Branch routers
- DHCP: hosts get IP addresses automatically
- DNS: the web server is reachable by name (www.company.local)
- HTTP web server with a custom company website (Home, About, Departments)
- Standard ACL: only approved networks can reach the server, and the Branch network is blocked on purpose

## Tools
- Cisco Packet Tracer

## Files
- *.pkt: the Packet Tracer project file
- topology.png: network diagram
- index.html, about.html, departments.html: web server pages
- banner.jpeg, Logo.jpeg: website images

## How to run
1. Install Cisco Packet Tracer.
2. Open the .pkt file.
3. From a PC in Admin, Accounts, Sales or HR, open Web Browser and go to www.company.local.
4. From the Branch PC the page is blocked by the ACL (expected behavior).

## What I learned
Subnetting, VLANs, OSPF, DHCP, DNS, and securing a server with ACLs.

## Author
Esraa Ahmed Abdelghafour
