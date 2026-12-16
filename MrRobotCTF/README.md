# Mr Robot CTF

**Platform:** [TryHackMe — Mr Robot CTF](https://tryhackme.com/room/mrrobot)

**Category:** Web / WordPress / Privilege Escalation

**Status:** Documented

![Mr Robot CTF room banner and introduction on TryHackMe](./images/01-room-intro.png)

## Introduction & Objectives

> *"Based on the Mr. Robot show, can you root this box?"*

**Mr Robot CTF** (created by Leon Johnson) is a beginner/intermediate boot-to-root challenge styled after the *Mr. Robot* series. The room is divided into two tasks:

- **Task 1 — Connect to our network:** Connect to the TryHackMe VPN and deploy the target machine.
- **Task 2 — Hack the machine:** Find all three hidden keys on the system:
  1. **What is key 1?**
  2. **What is key 2?**
  3. **What is key 3?**

![Task 1 network connection overview](./images/02-task1-overview.png)

![Task 2 machine overview and three key questions](./images/03-task2-overview.png)

---

## Environment & Connection Setup

I connected to the TryHackMe lab network from my local Linux machine using **OpenVPN**. Throughout this write-up, `<TARGET_IP>` represents the assigned TryHackMe machine IP address, and `<ATTACKER_IP>` represents my local OpenVPN tunnel IP address.

---

## Tools Used

| Tool | Purpose |
| --- | --- |
| **Nmap** | Port scanning, service/version detection, and SUID privilege escalation via `--interactive`. |
| **Gobuster** | Brute-forcing hidden web directories and endpoints. |
| **Web Browser** | Inspecting the interactive fsociety terminal, `/feed/`, `robots.txt`, `/license`, and WordPress admin. |
| **CLI text utilities** | Deduplicating `fsocity.dic` (`wc`, `sort`, `uniq`, `head`, `tail`), fetching `/license` (`curl`, `tr`), and decoding Base64 (`base64 -d`). |
| **Netcat (`nc`)** | Listening for the incoming PHP reverse shell from WordPress. |
| **CrackStation** | Cracking the MD5 password hash found in `/home/robot/password.raw-md5`. |
| **GTFOBins** | Reference for exploiting SUID `nmap` (`--interactive` mode). |

---

## Phase 1: Reconnaissance & Enumeration

### 1.1 Initial Web Check & Nmap Scan

Opening `http://<TARGET_IP>` in the browser presented an interactive *fsociety* terminal interface.

![Interactive fsociety web interface on port 80](./images/04-web-homepage.png)

I ran an aggressive Nmap scan against `<TARGET_IP>` to enumerate open ports and services.

| Command | Purpose | Explanation |
| --- | --- | --- |
| `nmap -sS -sV -Pn -A <TARGET_IP>` | Service and OS enumeration | `-sS` performs a TCP SYN scan, `-sV` probes service versions, `-Pn` skips host discovery, and `-A` enables OS detection, script scanning, and traceroute. |

![Nmap scan output showing ports 22, 80, and 443 open](./images/05-nmap-scan.png)

The scan showed:
- **22/tcp — SSH (`OpenSSH 8.2p1`)**
- **80/tcp — HTTP (`Apache httpd`)**
- **443/tcp — HTTPS (`Apache httpd`, self-signed cert `www.example.com`)**

### 1.2 Directory Brute-Forcing (Gobuster) & WordPress Version

I ran **Gobuster** with SecLists' `common.txt` wordlist against `<TARGET_IP>`.

| Command | Purpose | Explanation |
| --- | --- | --- |
| `gobuster dir -u <TARGET_IP> -w /usr/share/seclists/Discovery/Web-Content/common.txt` | Web directory enumeration | Discovers hidden files and directories on the HTTP server. |

![Gobuster scan discovering WordPress endpoints, robots.txt, and license](./images/06-gobuster.png)

Gobuster uncovered several notable paths:
- WordPress endpoints (`/wp-admin/`, `/wp-login.php`, `/wp-content/`, `/feed/`)
- `/robots.txt` and `/robots`
- `/license`
- `/readme`

Checking `/feed/` revealed the site is running **WordPress 4.3.1** (`<generator>http://wordpress.org/?v=4.3.1</generator>`), which is outdated and affected by numerous known vulnerabilities.

![WordPress RSS feed revealing version 4.3.1](./images/07-wordpress-version.png)

![Researching WordPress 4.3.1 vulnerabilities](./images/08-wordpress-vulnerabilities.png)

### 1.3 `robots.txt` & Key 1

Visiting `http://<TARGET_IP>/robots.txt` listed two files: `fsocity.dic` and `key-1-of-3.txt`.

![robots.txt listing fsocity.dic and key-1-of-3.txt](./images/09-robots-txt.png)

- `fsocity.dic` appeared to be a large dictionary of usernames/passwords.

![Preview of fsocity.dic wordlist](./images/10-fsocity-dic.png)

- `http://<TARGET_IP>/key-1-of-3.txt` contained **Key 1** (`[REDACTED]`).

![Retrieving Key 1 from /key-1-of-3.txt](./images/11-key-1.png)

- **Key 1:** `[REDACTED]`

---

## Phase 2: Initial Access (WordPress Admin & Reverse Shell)

### 2.1 Wordlist Cleanup & `/license` Discovery

Navigating to `/wp-login.php` confirmed a WordPress login form (which returns `ERROR: Invalid username` for unknown usernames).

![WordPress login page at /wp-login.php](./images/12-wp-login-attempt.png)

I downloaded `fsocity.dic` as `robot.txt` (`858,160` lines) and noticed it contained many repeated entries. I deduplicated it with `sort -u robot.txt > clean.txt`, reducing it to `11,451` unique entries, and verified the result with `head` and `tail`.

![Deduplicating robot.txt into clean.txt](./images/13-sort-wordlist.png)

![Verifying clean.txt with head and tail](./images/14-verify-wordlist.png)

Before brute-forcing, I checked `/license` from the Gobuster output. At the very bottom of the page was a Base64-encoded string (`[REDACTED]`).

![/license page containing a Base64 string at the bottom](./images/15-license-page.png)

I fetched `/license` with `curl`, stripped whitespace with `tr`, saved it to `license.txt`, and decoded the Base64 string:

```bash
curl -s http://<TARGET_IP>/license | tr -d '[:space:]' > license.txt
echo "<BASE64_STRING>" | base64 -d
```

![Saving /license output to license.txt](./images/16-save-license.png)

![Decoding the Base64 credentials for elliot](./images/17-decode-license-creds.png)

This revealed the WordPress credentials for `elliot` (`elliot:[REDACTED]`).

### 2.2 WordPress Theme Editor Reverse Shell

Logging into `/wp-login.php` as `elliot` landed in the WordPress **Dashboard** with administrator privileges.

![Logged into WordPress Dashboard as elliot](./images/18-wp-dashboard.png)

Under **Appearance → Editor** (`/wp-admin/theme-editor.php`), I could edit the active **Twenty Fifteen** theme templates.

![WordPress Theme Editor with write access to templates](./images/19-wp-theme-editor.png)

I replaced `404.php` (`404 Template`) with the PentestMonkey PHP reverse shell configured with `<ATTACKER_IP>` and port `4444`, clicked **Update File**, and started a Netcat listener (`nc -lvnp 4444`).

![Pasting PentestMonkey PHP reverse shell into theme editor](./images/20-wp-reverse-shell-code.png)

![404.php updated successfully in Twenty Fifteen theme](./images/21-wp-404-updated.png)

Triggering `/wp-content/themes/twentyfifteen/404.php` (or any non-existent page) executed the payload and returned a shell as `daemon`.

![Netcat listener receiving reverse shell as daemon](./images/22-nc-reverse-shell.png)

Checking `id`, `whoami`, `hostname`, and `pwd` confirmed `uid=1(daemon)`.

![Confirming daemon shell identity](./images/23-shell-identity.png)

---

## Phase 3: Lateral Movement (`daemon` → `robot`) & Key 2

Navigating to `/home/robot` revealed two files: `key-2-of-3.txt` (permission denied for `daemon`) and `password.raw-md5` (world-readable), which contained:

```text
robot:c3fcd3d76192e4007dfb496cca67e13b
```

![Listing /home/robot and reading password.raw-md5](./images/24-robot-hash-file.png)

I submitted the MD5 hash `c3fcd3d76192e4007dfb496cca67e13b` to **CrackStation**, which cracked it immediately (`[REDACTED]`).

![Cracking robot's MD5 hash on CrackStation](./images/25-crackstation-md5.png)

Back in the reverse shell, I upgraded to an interactive PTY using Python 3:

```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
```

![Spawning an interactive bash PTY with python3](./images/26-pty-shell.png)

I then switched to `robot` with `su robot`, entered the cracked password, and read `cat key-2-of-3.txt` to obtain **Key 2** (`[REDACTED]`).

![Switching to robot and reading key-2-of-3.txt](./images/27-su-robot-key2.png)

- **Key 2:** `[REDACTED]`

---

## Phase 4: Privilege Escalation (`robot` → `root`) & Key 3

To find privilege escalation vectors, I searched for SUID binaries:

| Command | Purpose | Explanation |
| --- | --- | --- |
| `find / -type f -perm -4000 -ls 2>/dev/null` | Find SUID binaries | `-perm -4000` matches files with the SUID bit set; `2>/dev/null` hides permission errors. |

![Finding SUID binaries and spotting /usr/local/bin/nmap](./images/28-find-suid.png)

The output highlighted `/usr/local/bin/nmap` (`-rwsr-xr-x`, owned by `root`). Checking **GTFOBins** for `nmap` showed that older versions (`2.02` to `5.21`) support `--interactive` mode, which can spawn a shell while preserving effective `root` privileges.

![GTFOBins SUID entry for nmap --interactive](./images/29-gtfobins-nmap.png)

Running `/usr/local/bin/nmap --interactive` launched Nmap `V. 3.81` interactive mode, where `whoami` and `id` confirmed `uid=0(root)`.

![Escalating to root via nmap --interactive](./images/30-nmap-interactive-root.png)

From the `nmap>` prompt, I listed `/root` and read `cat /root/key-3-of-3.txt` to capture **Key 3** (`[REDACTED]`).

![Reading /root/key-3-of-3.txt as root](./images/31-key-3.png)

- **Key 3:** `[REDACTED]`

---

## Lessons Learned

- **Sensitive Data in Web Files:** `robots.txt` exposed `fsocity.dic` and `key-1-of-3.txt`, while `/license` leaked Base64-encoded administrator credentials.
- **Admin Theme Editor Abuse:** Authenticated WordPress administrators can edit PHP theme files (`404.php`), turning valid credentials into direct remote code execution.
- **Unsalted Weak Hashes & SUID Binaries:** Storing an unsalted MD5 hash (`password.raw-md5`) in a world-readable file enabled instant cracking, and leaving an outdated SUID `nmap` binary (`V. 3.81`) allowed trivial `root` escalation via `--interactive`.

---

## Conclusion

By enumerating `robots.txt` and `/license`, decoding `elliot`'s WordPress credentials, uploading a PHP reverse shell via the Twenty Fifteen `404.php` template, cracking `robot`'s MD5 hash on CrackStation, and exploiting SUID `nmap --interactive`, I rooted the machine and retrieved all three keys.

---

## References

- [TryHackMe — Mr Robot CTF](https://tryhackme.com/room/mrrobot)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Gobuster Documentation](https://github.com/OJ/gobuster)
- [CrackStation — Free Password Hash Cracker](https://crackstation.net/)
- [GTFOBins — `nmap` SUID](https://gtfobins.github.io/gtfobins/nmap/)
