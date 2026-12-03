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
- Inspected cookies for a regularly visited website using browser developer tools.
- Learned how DNS root servers help resolve domain names.
- Designed an isolated IPv4 test network with two LANs connected by a router-to-router link.

### Screenshots / Command Outputs
- Add screenshots of the cookie names or categories, DNS diagram, and network design here. Hide any personal cookie values before sharing.

### Notes & Explanations

#### Task 1: View Your Cookies
I used my browser's developer tools to inspect the cookies stored for a website I regularly visit. Cookies can store information such as a session identifier to keep a user signed in, preferences such as language or theme, and identifiers used for analytics or advertising. The exact information depends on the website. I did not include the cookie values because they may be private or sensitive.

#### Task 2: DNS Root Servers
When a user requests `www.lmu.edu`, the DNS root server helps the DNS resolver find the next server to ask. It does not usually provide the website's final IP address. Instead, it refers the resolver to the `.edu` Top-Level Domain (TLD) servers. The resolver then follows the referrals until it reaches a DNS server authoritative for `lmu.edu`, which can provide the record for `www.lmu.edu`.

A simplified lookup proceeds as follows:
1. The user's computer asks its configured DNS resolver for the address of `www.lmu.edu`.
2. If the resolver does not already have a valid cached answer, it queries a DNS root server.
3. The root server refers the resolver to the `.edu` TLD servers.
4. The resolver asks a `.edu` TLD server, which refers it to the authoritative DNS server for `lmu.edu`.
5. The resolver asks that authoritative server for `www.lmu.edu`.
6. The authoritative server returns the requested IP address (or another relevant DNS record).
7. The resolver returns the result to the user's computer and may cache it for later requests.

```mermaid
sequenceDiagram
    participant U as User computer
    participant R as DNS resolver
    participant Root as Root server
    participant TLD as .edu TLD server
    participant Auth as Authoritative DNS server for lmu.edu

    U->>R: What is the IP address for www.lmu.edu?
    R->>Root: Find the DNS server for .edu
    Root-->>R: Referral to .edu TLD servers
    R->>TLD: Find the authoritative server for lmu.edu
    TLD-->>R: Referral to lmu.edu authoritative DNS
    R->>Auth: Resolve www.lmu.edu
    Auth-->>R: Website IP address
    R-->>U: Website IP address
```

#### Task 3: IP Network Design
I designed a small test network that is physically separate from the employer's real network. It uses two switched Ethernet LANs connected by a 1 Gb/s point-to-point Ethernet link between two routers. Each of the three IPv4 networks uses a `/24` mask.

**Addressing plan**

| Device | Interface | Connected to | IPv4 address |
|---|---|---|---|
| PC1 | Ethernet | Switch 1 / LAN 1 | `192.168.10.11/24` |
| PC2 | Ethernet | Switch 1 / LAN 1 | `192.168.10.12/24` |
| PC3 | Ethernet | Switch 1 / LAN 1 | `192.168.10.13/24` |
| Router A | LAN interface | Switch 1 / LAN 1 | `192.168.10.1/24` |
| Router A | WAN interface | Router B | `192.168.30.1/24` |
| PC4 | Ethernet | Switch 2 / LAN 2 | `192.168.20.11/24` |
| PC5 | Ethernet | Switch 2 / LAN 2 | `192.168.20.12/24` |
| Router B | LAN interface | Switch 2 / LAN 2 | `192.168.20.1/24` |
| Router B | WAN interface | Router A | `192.168.30.2/24` |

The network addresses are `192.168.10.0/24` for LAN 1, `192.168.20.0/24` for LAN 2, and `192.168.30.0/24` for the router-to-router link. The switches operate at Layer 2, so they do not need IP addresses for this design.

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

**Simplified routing tables**

Each PC has a directly connected route for its own LAN and uses its local router interface as the default gateway.

| Device | Destination network | Next hop / interface |
|---|---|---|
| PC1, PC2, PC3 | `192.168.10.0/24` | Directly connected |
| PC1, PC2, PC3 | Other networks | Default gateway `192.168.10.1` |
| PC4, PC5 | `192.168.20.0/24` | Directly connected |
| PC4, PC5 | Other networks | Default gateway `192.168.20.1` |

| Router | Destination network | Next hop / interface |
|---|---|---|
| Router A | `192.168.10.0/24` | Directly connected, LAN interface |
| Router A | `192.168.30.0/24` | Directly connected, WAN interface |
| Router A | `192.168.20.0/24` | Via `192.168.30.2` |
| Router B | `192.168.20.0/24` | Directly connected, LAN interface |
| Router B | `192.168.30.0/24` | Directly connected, WAN interface |
| Router B | `192.168.10.0/24` | Via `192.168.30.1` |

The static routes allow each router to forward traffic to the LAN behind the other router. The PCs use their local router as the gateway when communicating with a device outside their own `/24` network.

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
