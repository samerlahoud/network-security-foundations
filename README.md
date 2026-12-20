# Network Security Foundations

A hands-on beginner course in network security, in four modules, followed by an AI for security lab. You'll install real security tools, capture and read network traffic, scan computers you're allowed to scan, build a virtual machine and defend it, then track an intruder through a packet capture.

## Start here

Open `index.html`, or the GitHub Pages link your mentor gives you, and work through the modules in order.

| Module | Topic | Time |
|---|---|---|
| 0 · Before you start | Rules of the lab, installing Wireshark and Nmap, your first capture, a private GitHub lab journal | About 70 minutes |
| 1 · How a network finds things | IP and MAC addresses, ARP, DNS and tracert | About 2 hours |
| 2 · Ports and scanning | Ports, the TCP handshake, scanning with Nmap | About 2 hours |
| 3 · Defending the network | A virtual machine, a firewall, encryption, and a final challenge | About 3 hours |
| 4 · AI for security lab | Build a spam detector in Python, evaluate it honestly, then fool it | About 6 hours |

You need a Windows 10 or 11 computer where you're allowed to install software. Module 3 also needs VirtualBox and about 25 GB of free disk space. Module 4 needs Python 3 and its starter files from `downloads/`.

After the course, `more-practice.html` lists free practice sites (TryHackMe, picoCTF, Gandalf and others) and competitions.

## How it works

- Each module is split into rooms with short readings, guided steps, questions and an "explain it back" note.
- Your answers are checked on the page. Hints cost points.
- Your progress is saved in your browser on that computer. Use the same browser each time.
- At the end of each day, press **Copy notebook** and send the text to your mentor.
- The `captures/` folder holds the reference capture files. Open them in Wireshark with File, Open, or use the packet viewer built into each page.

## Rules of the lab

1. Only test what you own, or what you have written permission to test.
2. Never run these tools on a school or work network.
3. At home, capture only your own traffic, and ask your household first.
4. The Nmap project's practice server, scanme.nmap.org, may be scanned a few times a day at most.

In Canada, using a computer system without permission can be a crime under section 342.1 of the Criminal Code. Permission is what separates security testing from an attack.
