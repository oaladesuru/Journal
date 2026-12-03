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
- The network diagram shows two switched LAN designs. The first design connects four PCs to one central switch, while the second uses a star topology with eight PCs connected through three switches. T[...]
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
- My computer sent packets that hopped before reaching www.gov.uk. The first few hops were private IPs, then traffic moved through routers owned by Zayo, then reached Fastly which is a CDN that hosts [...]
- Internet delay was higher than local communication because of the distance, number of hops, and busy networks can also cause delays.
- Using What's my IP succesfully gave me my IP address and location.
## Project Contributions
- Assigned Roles
- Completed Project Plan

## Additional Journal Entries (October–November 2026)

## 10/05/2026
### Tutorial Tasks Completed
- Inspected cookies for a website I regularly visit using browser developer tools.
- Researched how DNS root servers help with name resolution.
- Designed a small IPv4 test network with two LANs, three networks, and a router-to-router link.

### Screenshots / Command Outputs
- Add screenshots of the cookies, DNS process, and network design here.

### Notes & Explanations

#### Task 1: Cookies
I used the developer tools in my browser to look at cookies for a website I use often. The cookies showed that websites can store session IDs, login status, user preferences, and identifiers used for analytics or advertising. I did not show the cookie values because they can be private or sensitive.

#### Task 2: DNS Root Servers
When I enter `www.lmu.edu` in a browser, the browser asks a DNS resolver for the IP address. If the resolver does not already have the answer, it starts the lookup at a DNS root server.

The root server does not know the final IP address. It sends the resolver to the `.edu` top-level domain servers. The `.edu` server then sends the resolver to the authoritative DNS server for `lmu.edu`. That server gives the resolver the IP address for `www.lmu.edu`, and the resolver sends it back to my computer.

The lookup process is:
1. The browser asks the DNS resolver for `www.lmu.edu`.
2. The resolver asks a root server because it does not have the answer cached.
3. The root server sends the resolver to the `.edu` TLD servers.
4. The `.edu` TLD server sends the resolver to the authoritative server for `lmu.edu`.
5. The `lmu.edu` server returns the IP address for `www.lmu.edu`.
6. The resolver gives the answer to the browser and stores it for future requests.

```mermaid
sequenceDiagram
    participant U as User computer
    participant R as DNS resolver
    participant Root as Root server
    participant TLD as .edu TLD server
    participant Auth as lmu.edu authoritative server

    U->>R: What is the IP address for www.lmu.edu?
    R->>Root: Where should I look for .edu?
    Root-->>R: Ask a .edu TLD server
    R->>TLD: Where is lmu.edu authoritative DNS?
    TLD-->>R: Ask the lmu.edu authoritative server
    R->>Auth: Resolve www.lmu.edu
    Auth-->>R: Website IP address
    R-->>U: Website IP address
```

#### Task 3: IP Network Design
I designed a test network that is separate from a real workplace network. It has two switched Ethernet LANs connected through a point-to-point 1 Gb/s Ethernet link between two routers. There are three IPv4 networks, and each one uses a `/24` subnet mask.

**IP addresses**

| Device | Interface | IP address |
|---|---|---|
| PC1 | Ethernet | `192.168.10.11/24` |
| PC2 | Ethernet | `192.168.10.12/24` |
| PC3 | Ethernet | `192.168.10.13/24` |
| Router A | LAN | `192.168.10.1/24` |
| Router A | WAN | `192.168.30.1/24` |
| PC4 | Ethernet | `192.168.20.11/24` |
| PC5 | Ethernet | `192.168.20.12/24` |
| Router B | LAN | `192.168.20.1/24` |
| Router B | WAN | `192.168.30.2/24` |

The LANs use `192.168.10.0/24` and `192.168.20.0/24`. The WAN link uses `192.168.30.0/24`. The switches work at Layer 2, so they do not need IP addresses in this plan.

**Network diagram**

```mermaid
flowchart LR
    PC1[PC1<br/>192.168.10.11] --- SW1[Switch 1]
    PC2[PC2<br/>192.168.10.12] --- SW1
    PC3[PC3<br/>192.168.10.13] --- SW1
    SW1 --- RA[Router A<br/>LAN: 192.168.10.1<br/>WAN: 192.168.30.1]

    RA ---|1 Gb/s Ethernet<br/>192.168.30.0/24| RB[Router B<br/>WAN: 192.168.30.2<br/>LAN: 192.168.20.1]

    RB --- SW2[Switch 2]
    SW2 --- PC4[PC4<br/>192.168.20.11]
    SW2 --- PC5[PC5<br/>192.168.20.12]
```

**Routing tables**

| Device | Destination | Next hop / interface |
|---|---|---|
| PC1, PC2, PC3 | `192.168.10.0/24` | Directly connected |
| PC1, PC2, PC3 | Other networks | Router A at `192.168.10.1` |
| PC4, PC5 | `192.168.20.0/24` | Directly connected |
| PC4, PC5 | Other networks | Router B at `192.168.20.1` |
| Router A | `192.168.10.0/24` | Directly connected LAN |
| Router A | `192.168.30.0/24` | Directly connected WAN |
| Router A | `192.168.20.0/24` | Router B at `192.168.30.2` |
| Router B | `192.168.20.0/24` | Directly connected LAN |
| Router B | `192.168.30.0/24` | Directly connected WAN |
| Router B | `192.168.10.0/24` | Router A at `192.168.30.1` |

The PCs use their local router as the gateway for networks outside their own LAN. The routers use static routes to reach the other LAN.

### Project Contributions
- Worked on the project plan.

## 10/07/2026
### Tutorial Tasks Completed
- Checked Wi-Fi details and compared nearby access points.
- Looked through wireless router settings and considered which ones affect security and signal quality.
- Continued working on the group project and preparing the draft.

### Screenshots / Command Outputs
- Add a screenshot of the Wi-Fi details and the access point settings here. Hide any personal information before sharing.

### Notes & Explanations

#### Task 1: Wi-Fi Details
I used `netsh wlan show interfaces` to check the Wi-Fi connection details on my device. I still need to add the actual access point details I recorded; I have left the values blank rather than guess them.

| Access point | SSID | BSSID | Band / frequency | Channel | Data rate |
|---|---|---|---|---|---|
| 1 | Add observed value | Add observed value | Add observed value | Add observed value | Add observed value |

#### Task 2: Access Point Settings
The settings I would pay the most attention to are the Wi-Fi password, security mode, WPS, channel, and band. I would use WPA3 if the devices support it, or WPA2-AES if they do not. I would turn off WPS and use a strong, unique Wi-Fi password. I would also check which channels are busy nearby and choose a less congested one. For devices that support it, 5 GHz can help with speed, while 2.4 GHz can reach farther. I would check for firmware updates too.

I have not added a settings screenshot yet. I should take one from the router or emulator after checking the options, and avoid showing the Wi-Fi password or other private details.

#### Task 3: Project
I used lab time to keep working on the group project and get the draft closer to ready. I also need to ask the professor for feedback on any parts we are unsure about.

### Project Contributions
- Continued working on the group project and its draft.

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
- Add notes about Azure resource organization, the virtual machine, network security rules, web server, and cloud storage here.
### Project Contributions
- Continued working on the project.

## 10/14/2026
### Tutorial Tasks Completed
- Drew HTTP packet diagrams.
- Analyzed ARP and ICMP packets in Wireshark.
- Reviewed malware traffic analysis.
- Reflected on tools used so far.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.
### Notes & Explanations
- Add observations from the packet diagrams, Wireshark analysis, malware traffic activity, and reflection here.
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
- Add observations about the HTTP traffic and packet encapsulation activities here.
### Project Contributions
- Add project updates here.

## 10/26/2026
### Tutorial Tasks Completed
- Selected four NIST Cybersecurity Framework Protect and Detect subcategories for the project.
- Expanded the project asset inventory to cover six asset types.
- Conducted a risk analysis using the project template spreadsheet.
### Screenshots / Command Outputs
- Add screenshots or command outputs here.

### Notes & Explanations
For this draft, I treated the project as a small group-developed application with shared project files, team accounts, development devices, and hosted services. I should update the examples below if any of these do not match our actual project.

#### Task 1: Security Objectives

| Function | Category | Subcategory | Why it matters for the project / risk it helps reduce |
|---|---|---|---|
| Protect | Access Control (PR.AC) | PR.AC-1: Identities and credentials are issued, managed, verified, revoked, and audited. | Team members should have their own accounts and only the access they need. This helps reduce unauthorized access from guessed, shared, or stolen passwords and makes it easier to remove access when a member leaves. |
| Protect | Data Security (PR.DS) | PR.DS-1: Data-at-rest is protected. | Project files, configuration, and any user data should not be exposed if a device or storage account is lost or accessed by someone without permission. Access controls and encryption help reduce data theft or accidental disclosure. |
| Detect | Security Continuous Monitoring (DE.CM) | DE.CM-1: The network is monitored to detect potential cybersecurity events. | Monitoring activity on the project network or hosted environment can help spot unusual connections, scanning, or repeated login attempts before they cause more damage. |
| Detect | Anomalies and Events (DE.AE) | DE.AE-1: A baseline of network operations and expected data flows is established and managed. | Knowing what normal project traffic and access look like makes unusual changes easier to notice, such as unexpected data transfers or connections to unfamiliar systems. This can help identify compromised accounts or malware activity. |

#### Task 2: Asset Inventory

These tables are a working inventory for the project scenario above. Asset names and IDs are examples, not real serial numbers or account details.

**Data assets**

| Asset / identifier | Description | Classification | Important protections |
|---|---|---|---|
| Project source and report files (`DATA-01`) | Code, diagrams, and project documentation | Internal | Confidentiality: limit repository access; Integrity: version control and reviews; Availability: backups |
| Test data (`DATA-02`) | Sample records used during testing | Internal; use synthetic data where possible | Confidentiality: do not use real personal data; Integrity: control edits; Availability: keep a clean copy |
| Account and configuration notes (`DATA-03`) | Setup instructions and non-secret configuration | Internal | Confidentiality: restrict sharing; Integrity: track changes; Availability: store in the project repository |

**Hardware assets**

| Asset / identifier | Description | Example identifying information | Protections |
|---|---|---|---|
| Development laptop (`HW-01`) | Team member computer used for project work | Asset tag `DEV-LT-01` | Screen lock, disk encryption, updates, endpoint protection |
| Test server or VM host (`HW-02`) | Machine running the development or test environment | Asset tag `TEST-HOST-01` | Restricted administration, patching, backups, network isolation |
| Network router (`HW-03`) | Router used to connect the test environment | Asset tag `NET-RTR-01` | Change default credentials, update firmware, restrict management access |

**Software assets**

| Asset / identifier | Description | Owner / location | Protections |
|---|---|---|---|
| Project application (`SW-01`) | Application or prototype being developed | Project team repository | Code review, dependency updates, testing, least privilege |
| Operating system (`SW-02`) | OS on development devices and test VM | Device / VM | Security updates, supported versions, host firewall |
| Git client and repository tools (`SW-03`) | Tools used to track and review project changes | Team devices / repository | MFA where available, protected credentials, access review |

**People assets**

| Asset / identifier | Role | Access needed | Protections |
|---|---|---|---|
| Project team members (`PE-01`) | Develop, test, and document the project | Access only to assigned project resources | Individual accounts, MFA where available, brief security guidance |
| Project lead (`PE-02`) | Coordinates work and approves changes | Repository administration as needed | MFA, limited admin access, documented handover |
| Instructor / reviewer (`PE-03`) | Provides feedback on the draft | Read-only access to shared deliverables when needed | Share only the material needed for review |

**Service assets**

| Asset / identifier | Description | Example provider / location | Protections |
|---|---|---|---|
| Source repository (`SVC-01`) | Stores code and project documents | GitHub project repository | MFA, least-privilege permissions, branch review, backups |
| Cloud or virtual machine hosting (`SVC-02`) | Runs the test application or server | Azure or course lab, if used | Security groups, patching, logging, no unnecessary public ports |
| Network / internet access (`SVC-03`) | Connectivity used by the team and test environment | Campus or home network | Firewall, secure Wi-Fi, avoid exposing test services publicly |

**Facility assets**

| Asset / identifier | Description | Location / example | Protections |
|---|---|---|---|
| Team work area (`FAC-01`) | Place where project work is done | Campus lab or home workspace | Lock devices when away; prevent shoulder surfing |
| Network equipment area (`FAC-02`) | Physical location of router or test equipment | Lab or secure home location | Limit physical access; keep equipment ventilated and secured |
| Backup storage location (`FAC-03`) | Location holding copies of project files | Approved cloud storage or encrypted external drive | Access restrictions, encryption, and periodic restore checks |

#### Task 4: Risk Analysis
I completed the risk analysis in the project template spreadsheet, so I have not copied it into this journal.

### Project Contributions
- Added security objectives and asset information to the project work and completed the risk analysis spreadsheet.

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
- Asked the tutor for feedback on the project report.
- Discussed the feedback with the group and identified areas to revise.
- Prioritized report changes based on the tutor's comments.
### Screenshots / Command Outputs
- Add a screenshot or notes of the project report feedback here.
### Notes & Explanations
- During the tutorial, I showed the project report to the tutor and asked for feedback on whether it was clear, complete, and well supported.
- I noted the tutor's comments and will use them to improve the report before submission.
### Project Contributions
- Worked with the group to review the tutor's feedback and plan report revisions.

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
