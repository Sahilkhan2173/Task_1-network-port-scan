# Cyber Security Internship Task 1: Network Port Scanning

# Objective
To scan my local network using 'Nmap' and analyze packet traffic using 'Wireshark', in order to understand open ports and network exposure.

# Tools Used
- Nmap (v7.97)
- Wireshark
- Operating System: Windows 11

# Nmap Command Used
bash
nmap -sS 192.168.44.0/24 -oN scan_results.txt

Scan Summary
➤ 192.168.44.1
Open Ports: 135 (MSRPC), 139 (NetBIOS), 445 (SMB), 903 (VMware Remote Console)
➤ 192.168.44.128
Open Port: 22 (SSH)
➤ 192.168.44.254
All ports filtered (Firewall or no response)


///////// Wireshark Packet Capture

Filter used: tcp.flags.syn == 1 and tcp.flags.ack == 0
Screenshot: wireshark_capture.png
It shows SYN packets during the scan, indicating port probing.


# Security Observations

Ports like 445 and 139 can be exploited if left open without firewalls.
SSH (port 22) should be protected with strong passwords or key-based auth.
Filtered ports usually mean the system is well-protected (e.g., firewalls enabled).

# Learning Outcome

Learned how to run Nmap scans using TCP SYN
Understood how to interpret scan results and port purposes
Used Wireshark to view live packet data during scanning