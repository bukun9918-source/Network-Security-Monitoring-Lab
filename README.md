# Network-Security-Monitoring-Lab

## Overview

This project documents the creation of a virtual cybersecurity lab for learning network security fundamentals, traffic analysis, and security monitoring. The lab consists of a Kali Linux attacker machine and an Ubuntu victim machine connected through an isolated internal network.

The project focuses on capturing and analyzing network traffic, understanding common protocols, performing basic network reconnaissance, and documenting findings using industry-standard tools.

## Objectives

- Build a virtual cybersecurity lab
- Configure secure communication between virtual machines
- Capture and analyze network traffic
- Learn packet analysis using Wireshark
- Perform basic host discovery and port scanning
- Develop incident analysis and documentation skills

## Tools Used

- Kali Linux
- Ubuntu Linux
- VirtualBox
- Wireshark
- Nmap

## Lab Architecture

```text
+--------------------+
|   kAli Linux VM    |
|  (Attacker/Test)   |
|  192.168.50.20     |
+---------+----------+
          |
          |
   Internal Network
       (cyberLab)
          |
          |
+---------+----------+
|     Ubuntu VM      |
|    (Victim Host)   |
|    192.168.50.10   |
+--------------------+
