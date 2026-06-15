# Enterprise Network Design — CMPG315
A full enterprise network design project completed as part of my BSc Information Technology degree at North West University.


Project Overview

Designed and implemented a complete three-tier hierarchical network for a single-story enterprise office building using Cisco Packet Tracer. The building included 13 offices, a reception area, a meeting room, a kitchen, and a large open floor area — all requiring network access, department isolation, and shared internet connectivity through a single ISP connection.

This project simulated a real client brief: we were given specific constraints and had to produce a working network, a hardware cost estimate, a security plan, and a written report as a professional deliverable.


What's in This Repo

FileDescriptiongroupassignment_1.pktCisco Packet Tracer file — open this to view and interact with the full networkCMPG315_Packet_Tracer_Network_Project_Report.docxFull project report including topology design, hardware costs, security plan, and evaluation


Network Design Summary

Topology: Three-tier hierarchical (Core → Distribution → Access)

Core / Machine Room:


1x Cisco 2911 Integrated Services Router (ISP uplink)
1x Cisco Catalyst 3560 Layer 3 Switch (routing + core switching)


Access Layer (per room):


32x Cisco WS-C2960-8TC-L 8-port switches
12x Wireless Access Points (one per zone)


Total devices connected: 100+ wired endpoints across all zones


Key Technical Features


Subnetting — each department/room assigned its own subnet for isolation
ACLs (Access Control Lists) — block lateral movement between departments while allowing shared internet access
BYOD / Guest Subnet — wireless devices isolated from the main LAN
Remote Access — AnyDesk business licence included in the plan for secure remote connectivity
Hardware budget — full cost breakdown produced (R86,875 total including contingency)



Skills Demonstrated


Network topology design and documentation
Cisco IOS device configuration (routers and switches)
Subnetting and IP addressing
Network security policy design (ACLs, segmentation, firewall rules)
Professional technical report writing
Budget estimation and hardware selection



Tools Used


Cisco Packet Tracer
Microsoft Word (report)
Google Drive (team collaboration)



BSc Information Technology — North West University | CMPG315 Networking Module
