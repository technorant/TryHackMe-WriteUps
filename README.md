# TryHackMe Write-Ups

![A terminal display connects to a map of linked observations in a dark technical illustration](./assets/banners/security-lab.png)

**Hands-on cybersecurity lab notes by Antech**

A collection of practical cybersecurity write-ups documenting my journey through TryHackMe. Each walkthrough records the evidence, commands, and reasoning behind the solution, including attempts that changed the approach.

[![TryHackMe profile for r00tant3ch](https://img.shields.io/badge/TryHackMe-r00tant3ch-222A3C?style=for-the-badge&logo=tryhackme&logoColor=A2E92E&labelColor=1C222F)](https://tryhackme.com/p/r00tant3ch)
[![GitHub profile for Antech-greyhat](https://img.shields.io/badge/GitHub-Antech--greyhat-222A3C?style=for-the-badge&logo=github&logoColor=F9F9FB&labelColor=1C222F)](https://github.com/Antech-greyhat)

[Room Directory](#room-directory) · [Technical Focus](#technical-focus) · [Documentation Standards](#documentation-standards) · [Custom Scripts & Resources](#custom-scripts--resources) · [Contributing](./CONTRIBUTING.md)

## Room Directory

Each room has a walkthrough with the commands, evidence, and supporting resources needed to follow the lab.

<!-- BEGIN ROOM DIRECTORY -->

| Room | Category | Status | Write-up |
| --- | --- | :---: | --- |
| Agent Sudo | Linux / Network Security | Documented | [Agent Sudo write-up](./agentsudoctf/README.md) |
| Behind Every Door | Web Application Security | Documented | [Behind Every Door write-up](./Behind%20Every%20Door/README.md) |
| Blaster | Enumeration / Windows Privilege Escalation | Documented | [Blaster write-up](./Blaster/README.md) |
| Blue | Windows / SMB Security | Documented | [Blue write-up](./Blue/README.md) |
| Bolt | Web security | Documented | [Bolt write-up](./Bolt/README.md) |
| Bounty Hacker | Enumeration / Linux Privilege Escalation | Documented | [Bounty Hacker write-up](./cowboyhacker/README.md) |
| Break Out The Cage | Enumeration / Privilege Escalation | Documented | [Break Out The Cage write-up](./BreakOutTheCage/README.md) |
| Brute It | Enumeration / Password Cracking | Documented | [Brute It write-up](./bruteit/README.md) |
| c4ptur3-th3-fl4g | Cryptography / Steganography / Forensics | Documented | [c4ptur3-th3-fl4g write-up](./C4ptur3Th3Fl4g/README.md) |
| Corridor | Web security / Access control | Documented | [Corridor write-up](./corridor/README.md) |
| Crack the Hash Level 2 | Cryptography / Password Cracking | Documented | [Crack the Hash Level 2 write-up](./crash%20the%20hash2/README.md) |
| CyberHeroes | Web security / Authentication | Documented | [CyberHeroes write-up](./cyberheroes/README.md) |
| Dreaming | Web application security / Linux permissions | Documented | [Dreaming write-up](./dreaming/README.md) |
| Ice | Windows / Network Service Security | Documented | [Ice write-up](./Ice/README.md) |
| Letter | Open-source intelligence (OSINT) | Documented | [Letter write-up](./letter/README.md) |
| Lian\_Yu | Enumeration / Steganography / Privilege Escalation | Documented | [Lian\_Yu write-up](./LianYu/README.md) |
| Mr Robot CTF | Web / WordPress / Privilege Escalation | Documented | [Mr Robot CTF write-up](./MrRobotCTF/README.md) |
| OhSINT | Open-source intelligence (OSINT) | Documented | [OhSINT write-up](./ohsint/README.md) |
| Open House | Open-source intelligence (OSINT) | Documented | [Open House write-up](./open%20house/README.md) |
| Overpass | Web security / Linux privilege escalation | Documented | [Overpass write-up](./Overpass/README.md) |
| Pickle Rick | Web / Privilege Escalation | Documented | [Pickle Rick write-up](./PickleRick/README.md) |
| Room 404 | Web | Documented | [Room 404 write-up](./room%20404/README.md) |
| Simple CTF | Linux / Web Application Security | Documented | [Simple CTF write-up](./Simple%20Ctf/README.md) |
| The Brochure | Open-source intelligence (OSINT) | Documented | [The Brochure write-up](./The%20bronchure/README.md) |

<!-- END ROOM DIRECTORY -->

A new top-level room directory appears here after a push to `main` if its `README.md` links to the TryHackMe room. Include `metadata.json` with each new room to set its display title, category, and status. [Room directory workflow](./.github/workflows/update-room-directory.yml)

## Technical Focus

![Three connected panels depict a network route, a key, and a magnifier over a document](./assets/banners/technical-focus.png)

| Focus | What the write-ups cover |
| --- | --- |
| Open-source intelligence (OSINT) | Image metadata, public account correlation, Wi-Fi observations, and browser page source. |
| Network and web security | Service discovery, HTTP responses, and web application enumeration. |
| Cryptography and password auditing | Hash identification, offline candidate testing, and password mutation rules. |
| Linux and privilege escalation | SSH authentication, file permissions, and the conditions that allow a user to gain additional privileges. |
| Security automation | Python and shell commands that reproduce analysis, generate candidates, and verify results. |

### Tools & Technologies

| Area | Tools and resources |
| --- | --- |
| Operating systems | Kali Linux, Linux, Windows |
| Network analysis and enumeration | Nmap, Wireshark, Gobuster, FFUF, Netcat |
| Web security | Burp Suite, browser developer tools |
| OSINT and metadata | ExifTool, WiGLE, GitHub, WordPress |
| Password auditing and authentication | John the Ripper, Hashcat, Hydra, OpenSSH |
| Exploitation framework | Metasploit Framework |
| Scripting | Python, Bash, PowerShell |
| Candidate generation and wordlists | Mentalist, SecLists, RockYou, CeWL, custom wordlists |

## Documentation Standards

| Section | What to look for |
| --- | --- |
| Challenge Context | The lab objective, starting material, and original clues. |
| Analysis and Methodology | What the clues suggest and why a particular tool or technique fits. |
| Execution | Reproducible commands, configuration, and a description of the output. |
| Results and Verification | Screenshots, terminal output, and the checks that support each finding. |
| Troubleshooting | Failed attempts, error messages, and the adjustments that resolved them. |
| Lessons Learned and References | Security implications, practical takeaways, and source documentation. |

The write-ups link to external sources when they provide context and identify limits in the evidence when they affect a finding.

### Repository Organization

```text
room-name/
├── README.md         # Room walkthrough or index
├── metadata.json     # Room directory details
├── tasks/            # Separate pages for multi-task rooms
├── images/           # Screenshots and other evidence
├── scripts/          # Reusable tooling
├── rules/            # Password-auditing rules
└── wordlists/        # Wordlist sources and instructions
```

Some rooms use a `screenshots/` directory for their evidence. Each room includes the directories it needs.

## Custom Scripts & Resources

Crack the Hash Level 2 includes Python candidate generators, John the Ripper and Hashcat rules, and instructions for obtaining or generating wordlists. [Scripts](./crash%20the%20hash2/scripts/README.md) · [Rules](./crash%20the%20hash2/rules/README.md) · [Wordlists](./crash%20the%20hash2/wordlists/README.md)

Large generated wordlists and third-party resources are documented separately when redistribution is inappropriate or unnecessary.

## Disclaimer

These write-ups are for education and authorized cybersecurity training. Run the exercises in the designated labs or on systems you have explicit authorization to test.

## Author

**Antech** · [TryHackMe · r00tant3ch](https://tryhackme.com/p/r00tant3ch) · [GitHub · Antech-greyhat](https://github.com/Antech-greyhat)
