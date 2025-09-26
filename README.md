# hrishi-3
This repository contains documentation and evidence for configuring and testing basic firewall rules on both Windows and Linux system. 
Objective- Configure and test basic firewall rules to allow or block incoming traffic, enhancing understanding of network filtering and firewall management.
Tools Used- Windows Firewall (for Windows systems)UFW (Uncomplicated Firewall) (for Linux systems, e.g., Ubuntu/Kali)
 Deliverables- Screenshots and/or configuration files showing applied firewall rules and outputs.

 
In Command Line (Linux/Ubuntu):After each command you run, note it down in a text file or your lab report.
For example:sudo ufw enablesudo ufw status numbered 
sudo ufw deny 23/tcptelnet 192.168.0.102 
23sudo ufw allow 22/tcpsudo 
ufw delete 1 (or the correct rule number)

In GUI (Windows Firewall):Write the steps, 
1- such as:"Opened Windows Firewall from the Control Panel"
   "Clicked 'Advanced Settings'"
<img width="1301" height="951" alt="Screenshot (25)" src="https://github.com/user-attachments/assets/eaa0646b-d74b-4eb9-9d1c-4e3e62834b57" />
<img width="1307" height="984" alt="Screenshot (24)" src="https://github.com/user-attachments/assets/5657f131-a7a1-42db-a89b-2c0e43debba5" />
   
"Created new inbound rule for TCP port 23, 
<img width="1496" height="789" alt="Screenshot (29)" src="https://github.com/user-attachments/assets/7c2f9244-d561-475b-af33-5ab72db8f497" />

<img width="1478" height="760" alt="Screenshot (26)" src="https://github.com/user-attachments/assets/1a5fa249-5e3e-4bc0-a71e-b4adfa6da153" />
<img width="1478" height="770" alt="Screenshot (27)" src="https://github.com/user-attachments/assets/693c3c74-66f5-4e60-9138-b4bf5831f6a1" />

action: block""Deleted the rule after testing"
<img width="1494" height="343" alt="Screenshot (30)" src="https://github.com/user-attachments/assets/af440f91-69b6-4393-92cb-559bc7852c38" />
<img width="713" height="692" alt="Screenshot (28)" src="https://github.com/user-attachments/assets/6f1b7be1-0ef8-4f59-96ca-21ba7390bb05" />

Example Documentation1. Ran: sudo ufw enable
2. Ran: sudo ufw deny 23/tcp
3. Tested with: telnet 192.162.0.102
4. Ran: sudo ufw allow 22/tcp
5. Ran: sudo ufw status numbered
6. Ran: sudo ufw delete 1

Resouces used- windows fierwall adv, linux for code exicution, nmap for scan, search Perpelxcity  
