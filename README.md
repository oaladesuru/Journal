# Journal

## Week 1
### Tutorial Tasks Completed
- Created GitHub account
- Created GitHub Repository
### Screenshots / Command Outputs
-![GitHub account creation](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-09%20164747.png?raw=true)
### Notes & Explanations
- Created GitHub account for journal entries as well as other projects and assignments. Proof ^^
### Project Contributions
- N/A, group for project has not been formed yet.

## Week 2
### Tutorial Tasks Completed
## 09/09/2026:
- Tutorial 1 - Powershell
### Screenshots / Command Outputs
- ![Tutorial1](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-09%20151702.png?raw=true)
-![VirtualBox Installation](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-09%20164144.png?raw=true)
### Notes & Explanations
- The boot manager is the small program that runs before the operating system and decides wgicg OS or kernal to load. In OpenWRT running inside VirtualBox, the boot manager is GRUB.
- I found this by starting the VM, watching the first screen that appeared, and checking the text at the top which showed "GRUB" during startup. I installed everything through Windows CMD rather than [...]
- Kernal is the part of the operating system that manages hardware, memory, processes, and networking. OpenWRT uses a Linux Kernel, and I found the kernel version by running the command "uname -a" wit[...]
### Project Contributions
- N/A, group for project has not been formed yet.

## Week 3
### Tutorial Tasks Completed
09/14/2026
- Task 1
-   I ran an Internet speed test check my internet performance. The results depend on things like my ISP, network congestion, Wi-Fi strength, distance to the server, and time of day.
- Task 2
-   I looked at many network maps to understand how global internet is connected and how traffic moves between countries and ISPs.
- Task 3
-   I used certain Get-NetAdapter to view my network adapter details.
- Task 4
-   I used Get-NetIPConfiguration and Get-NetIPAddress to see my computer's IP settings and my router's gateway address.
- Task 5
-   I found my router's IP address and pinged it to measure minimum, average, and maximum delay. I noticed how things like Wi-fi interference, distance, and network load could affect the delay.
- Task 6
-   I picked a website and used DNS tools to get its addressing information.
### Screenshots / Command Outputs
- ![SpeedTest](https://github.com/oaladesuru/Journal/blob/main/images/Screenshot%202026-09-14%20151956.png?raw=true)
- ![NetworkMaps](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-14%20163434.png?raw=true)
- ![AdapterDetails](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-14%20163036.png?raw=true)
- ![IPSettings](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-14%20152315.png?raw=true)
- ![Ping](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-14%20164607.png?raw=true)
- ![Website](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-14%20163043.png?raw=true)

### Notes & Explanations
...
### Project Contributions
- N/A, group for project has not been formed yet.

## Week 4–10 (Final Journal)
### Tutorial Tasks Completed
## 09/21/2026
- Used PowerShell to view ARP Table

### Diagram / Network Topology
- [blank.drawio](https://github.com/oaladesuru/Journal/blob/main/blank.drawio)
- [Open diagram in diagrams.net](https://app.diagrams.net/?splash=0&url=https://raw.githubusercontent.com/oaladesuru/Journal/main/blank.drawio)

### Screenshots / Command Outputs
![GetNetNeighbor](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-21%20153200.png?raw=true)
![Diagram](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-24%20114411.png?raw=true)
![GetAdapter](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-28%20142807.png?raw=true)
### Notes & Explanations
- The purpose of ARP packets are to map an IPv4 address to a MAC address so devices on the same LAN can deliver frams to the correct machine.
- From the screenshot of the ARP table, only one entry is reachable: 00-00-5E-00-01-09. It is not a single computer, it is a multicast group.
- The network diagram shows two switched LAN designs. The first design connects four PCs to one central switch, while the second uses a star topology with eight PCs connected through three switches. This demonstrates how switches allow devices on the same LAN to communicate efficiently.
### Project Contributions
- Formed group
## Reflection
- Used PowerShell to view ARP table
- PowerShell can be useful to view information regarding how a device communicates with other devices like pinging other computers and accessing websites
- Used Github's drawIO to create a network diagram for the first time
- This is useful for viewing and explaining networking, systems, and data workflows
-  PowerShell is very useful and can help in other courses by doing tasks like managing files, monitoring system performances and checking network status.
- Tools we used the past couple of weeks have been PowerShell for network and system commands, Speedtest.net to measure internet throughput, an electric map to explore global networks.
- Some commands we have used are pings (Test-NetConnection), to test connectivity, Get-NetAdapter, Get-NetIPConfiguration to view network adapter details, IP configuration, and DNS mappings.
## 09/23/2026
## Tutorial Tasks completed
- Task 1: Viewed my routing table
- Task 2: Used PowerShell to trace routes
- Task 3: Used whatismyip to attain my IP and other information
- Task 4: Wrote project plan in group's repository.
  
## Screenshots / Command Outputs
![Route](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-28%20142827.png?raw=true)
![Harvard](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-28%20143739.png?raw=true)
![Youtube](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-28%20144322.png?raw=true)
![UK](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-28%20144426.png?raw=true)
![IP](https://github.com/oaladesuru/Journal/blob/main/Screenshot%202026-09-28%20150051.png?raw=true)
## Notes and Explanations
- My computer sent packets that hopped before reaching www.gov.uk. The first few hops were private IPs, then traffic moved through routers owned by Zayo, then reached Fastly which is a CDN that hosts the UK Government website.
- Internet delay was higher than local communication because of the distance, number of hops, and busy networks can also cause delays.
- Using What's my IP succesfully gave me my IP address and location.
## Project Contributions
- Assigned Roles
- Completed Project Plan

## Additional Journal Entries (October–November 2026)

## 10/05/2026
### Tutorial Tasks Completed
- Worked on the project plan.
- Inspected browser cookies and discussed privacy.
- Inspected DNS root servers.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add notes about browser cookies, privacy, and DNS root servers here.
### Project Contributions
- Worked on the project plan.

## 10/07/2026
### Tutorial Tasks Completed
- Scanned nearby Wi-Fi networks.
- Identified SSIDs, channels, bands, and security modes.
- Accessed Wi-Fi router or emulator settings.
- Analyzed Wi-Fi configuration choices.
- Connected wireless settings to network performance and security.
- Worked on the group project during lab time.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add observations about the Wi-Fi networks and configuration choices here.
### Project Contributions
- Worked on the group project during lab time.

## 10/12/2026
### Tutorial Tasks Completed
- Learned about Azure resource organization.
- Created and managed Azure resources.
- Deployed a virtual machine in Azure.
- Configured network access using security rules.
- Installed and configured a web server.
- Created cloud storage.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add notes about the Azure resources and configuration steps here.
### Project Contributions
- Add project updates here.

## 10/14/2026
### Tutorial Tasks Completed
- Drew HTTP packet diagrams.
- Analyzed ARP and ICMP packets in Wireshark.
- Reviewed malware traffic analysis.
- Reflected on tools used so far.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add observations from the packet analysis and reflection here.
### Project Contributions
- Add project updates here.

## 10/19/2026
### Tutorial Tasks Completed
- Worked on the project draft.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add notes about progress on the project draft here.
### Project Contributions
- Worked on the project draft.

## 10/21/2026
### Tutorial Tasks Completed
- Analyzed HTTP packets in Wireshark.
- Captured HTTP traffic using tcpdump.
- Drew packet encapsulation diagrams.
- Identified addresses at different protocol layers.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add observations from the HTTP traffic and packet encapsulation activities here.
### Project Contributions
- Add project updates here.

## 10/26/2026
### Tutorial Tasks Completed
- Reviewed CIA protections.
- Studied threat sources and their motivations.
- Explored vulnerabilities and vulnerability disclosures.
- Reviewed the OWASP Top 10 vulnerabilities.
- Explored the MITRE ATT&CK database.
- Worked on the project.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add notes about the vulnerabilities and threats reviewed here.
### Project Contributions
- Worked on the project.

## 10/28/2026
### Tutorial Tasks Completed
- Created an asset inventory.
- Conducted a risk analysis for the project.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add notes about the assets and risks identified here.
### Project Contributions
- Conducted risk analysis for the project.

## 11/02/2026
### Tutorial Tasks Completed
- Continued the security management tutorial tasks.
- Continued working on the project.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add notes about progress on the risk analysis and project here.
### Project Contributions
- Continued working on the project.

## 11/04/2026
### Tutorial Tasks Completed
- Selected Essential Eight mitigation strategies.
- Selected and justified NIST SP 800-53 controls.
- Linked security controls to identified risks.
- Encrypted and decrypted files and shared a secret key.
- Examined Linux password storage in `/etc/shadow`.
- Configured key-based authentication.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add notes about the controls selected and the security activities here.
### Project Contributions
- Add project updates here.

## 11/09/2026
### Tutorial Tasks Completed
- Worked on the project report.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add notes about progress on the project report here.
### Project Contributions
- Worked on the project report.

## 11/11/2026
### Tutorial Tasks Completed
- Completed the NIST NICE Self-Assessment.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add notes about the self-assessment and career areas explored here.
### Project Contributions
- Add project updates here.

## 11/16/2026
### Tutorial Tasks Completed
- Worked on finalizing the GitHub Journal.
- Worked on the Cyber Security Learning Toolkit.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add notes about the journal and toolkit here.
### Project Contributions
- Add project updates here.

## 11/18/2026
### Tutorial Tasks Completed
- Finalized the GitHub Journal.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add any final notes about completing the journal here.
### Project Contributions
- Add project updates here.

## 11/23/2026
### Tutorial Tasks Completed
- Attended the virtual class.
- Worked on the project.
- Worked on the Cyber Security Learning Toolkit.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add notes about the virtual class and work completed here.
### Project Contributions
- Worked on the project.
