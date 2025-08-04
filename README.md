# Task 1: Network Port Scanning using Nmap

## Objective
Scan the local network to discover open ports and understand the exposure of networked devices.

## IP Range Used
192.168.29.0/24

## Tools Used
- Nmap (Port Scanner)
- Command Prompt on Windows

## Steps Performed
1. Installed Nmap and verified installation using `nmap -V`.
2. Found local IP address using `ipconfig`.
3. Identified IP range as `192.168.29.0/24`.
4. Ran TCP SYN scan using:
   ```bash
   nmap -sS 192.168.29.0/24
