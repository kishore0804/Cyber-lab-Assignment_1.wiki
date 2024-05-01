Welcome to the Cyber-lab-Assignment_1 wiki!


### Information Gathering
Amass
It is an open-source tool used for network mapping and information gathering.

Used For:

Subdomain Enumeration.
Network Mapping.
Attack Surface Discovery.
Vulnerability Assessment.
Threat Intelligence Integration.
Penetration Testing.
Bug Bounty Hunting.
Security Research.
Incident Response.
amass enum -d google.com -log debug.txt -v

amass: This is the command-line tool for Amass.

enum: This is the Amass subcommand used for enumerating subdomains.

-d google.com: Specifies the target domain for which you want to enumerate subdomains. In this case, it's set to google.com.

-log debug.txt: This parameter instructs Amass to log debugging information to a file named debug.txt. The debug log will contain detailed information about Amass's activities, which can be useful for troubleshooting if any issues arise.

-v: This flag stands for "verbose." When used, it makes Amass output more detailed information during its execution. It provides additional insights into the process, which can be helpful for understanding what Amass is doing at each step.

![image](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/8477fef5-c695-4f5d-857e-6110f4b9cc7f)



![image](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/7b7d15ee-90e3-4623-b012-b6edfb71f0a9)



### NetDiscover


It is a simple tool that allows us to discover active hosts on our network. It works by sending ARP requests and then listening for the responses to identify live hosts.

sudo netdiscover


![image](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/45cfde87-c81a-4df3-8ed4-5599179503b4)


### Nmap

nmap (Network Mapper) is a open-source tool for network discovery and security auditing. It's commonly used for port scanning, service version detection, and vulnerability assessment.

nmap -oN scan_results.txt 192.168.117.244




### Vulnerability Analysis

Nikto
Nikto is a open-source web server scanner that helps identify potential security vulnerabilities on web servers.

Nikto is designed to perform tests on web servers to discover common issues and misconfigurations that could be exploited by attackers.

Nikto also checks for server configuration items such as the presence of multiple index files, HTTP server options, and will attempt to identify installed web servers and software.

nikto -h http://192.168.232.11/ -o niktoresult.txt


![293698541-6550a57b-a9e3-42be-9265-6646edd2c613](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/903ae10d-76b5-4e93-893a-2d734bcbeba1)



### Legion

Legion tool is a semi-automated network penetration testing framework. Legion is very easy to operate.

It has the feature of real-time auto-saving of project results and tasks.

Automatic detection of CVEs (Common Vulnerabilities and Exposures)

We have installed a vulnerable Virtual machine to test the Legion tool.




![image](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/41977c5c-9381-4b37-b9c7-089f4053c0ed)


### NSE(NMap Scripting Engine)


Nmap Scripting Engine (NSE) is a feature of Nmap that allows us to write and execute scripts to automate a variety of tasks during the scanning process.

Nmap scripts are written in the Lua programming language and are used for tasks such as service version detection, vulnerability detection, and more.


Web Application Analysis
Burp Suite
Burp Suite is a cybersecurity tool used for web application security testing.

It provides various features for assessing the security of web applications, including scanning for vulnerabilities, manipulating and analyzing web traffic.



![image](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/d82047d2-046e-49b4-a904-f80a2bacea9e)


### SKIPFISH

Skipfish is a open-source Automated Penetration Testing tool.

Skipfish is used for information gathering and testing the security of websites and web servers.

Skipfish tool functions and makes a map on the console of the targeted site using recursive crawl and dictionary-based probes.

Skipfish tool gives us all the security checks that are active in the domain.

skipfish -o SkipfishTEST http://192.168.232.11/

![image](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/989b8592-e997-4bf8-85ea-96097d3032dd)

Dirb

Dirb is an online directory scanner that searches web servers for hidden files, directories, and pages.

Dirb may be used to detect typical web server folders and files, such as admin pages, backup files, and configuration files.

It operates by sending [HTTP ]queries to the server and analyzing the answers to identify the existence of a file or directory.

dirb http://192.168.232.11/ -o result.txt




Database Assessment

SQLMAP
sqlmap is a powerful open-source penetration testing tool that automates the process of identifying and exploiting SQL injection vulnerabilities in web applications.

SQL injection is a common and severe security vulnerability that occurs when an attacker is able to insert or manipulate SQL queries in a way that allows unauthorized access to the underlying database.




Password Attacks

Hashcat
Hashcat is a open-source password recovery tool that uses brute-force and dictionary attacks to crack password hashes.

Hashcat supports a wide range of hashing algorithms and can utilize the computing power of GPUs for faster cracking.

Hashcat is often employed for security audits and penetration testing to assess the strength of passwords and identify potential vulnerabilities in systems.

Hashcat versatility and speed make it a valuable tool for cybersecurity professionals.



Hydra


Hydra is a powerful online password-cracking tool that supports various protocols for attack.

Hydra is used to perform brute-force attacks to guess login credentials such as usernames and passwords.

Hydra supports a wide range of protocols and services including HTTP, HTTPS, FTP, SMB, SSH, Telnet, and more.

Hydra is only applicable for commonly used password it cant be used for complicated passwords.

hydra -l demo -P /usr/share/wordlists/rockyou.txt ssh://192.168.232.126




John The Ripper

John the Ripper is a open-source password cracking software.

John the Ripper is designed to identify weak passwords by performing various types of attacks on password hashes.

John the Ripper supports a variety of hash algorithms and password hash formats.

John the Ripper doesn't need any username to crack the password, if we give the hash value it will give the password.

ssh2john id_rsa > hash.txt

john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt





Exploitation Tools


Metasploit
Metasploit is an open source platform that supports vulnerability research, exploit development.

Metasploit provides a vast collection of exploits, payloads, and modules to identify and exploit vulnerabilities in target systems.

Metasploit's modular architecture and community support make it a powerful tool for analyzing and securing computer systems.

nmap -sV 192.168.232.11




![image](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/d198bd22-ca3d-4b97-a128-10db7fbe604c)


![image](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/e76784cb-d9fb-47ac-9af4-1c55a1d5e98e)


![image](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/92067299-4151-45ac-8848-29f25a8d0d00)


![image](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/a57be217-30a1-4b2a-8a5a-05e28305f10f)



Wireshark

Wireshark is a network protocol analyzer that captures and inspects data traveling over a network in real-time.

Wireshark allows users to examine packet details, decode protocols, and analyze network traffic comprehensively.

Wireshark is a powerful tool for troubleshooting network issues, identifying security threats, and understanding communication patterns.



Reverse Engineering Tools

NASM
NASM (Netwide Assembler) is a assembly language compiler used for x86 and x86-64 architectures.

NASM allows developers to write low-level, efficient code that directly corresponds to machine instructions.

NASM is known for its clear syntax and flexibility, enabling programmers to create high-performance programs and system-level applications.

Test.asm

![image](https://github.com/kishore0804/Cyber-lab-Assignment_1/assets/109405629/f18744ee-8444-4eb5-9e7d-982d9812209b)
