# Lian_Yu

**Platform:** [TryHackMe — Lian_Yu](https://tryhackme.com/room/lianyu)

**Category:** Enumeration / Steganography / Privilege Escalation

**Status:** Documented

![Lian_Yu room banner and introduction on TryHackMe](./images/01-room-intro.png)

## Introduction & Objectives

> *"A beginner level security challenge"*

**Lian_Yu** is an Arrowverse-themed boot-to-root Linux CTF involving web directory enumeration, Base58 decoding, FTP enumeration, PNG magic-byte repair, Steghide extraction, and `sudo` privilege escalation via `pkexec`. The room tracks six questions:

1. **What is the Web Directory you found?**
2. **What is the file name you found?**
3. **What is the FTP Password?**
4. **What is the file name with SSH password?**
5. **`user.txt`**
6. **`root.txt`**

![TryHackMe Lian_Yu task overview showing the room questions](./images/02-task-overview.png)

---

## Environment & Connection Setup

I connected to the TryHackMe lab network from my local Linux machine using **OpenVPN**. Throughout this write-up, `<TARGET_IP>` represents the assigned TryHackMe machine IP address.

---

## Tools Used

| Tool | Purpose |
| --- | --- |
| **Nmap** | Port scanning, service version detection, and OS fingerprinting. |
| **Gobuster** | Brute-forcing hidden web directories and `.ticket` files. |
| **CyberChef** | Decoding Base58-encoded tokens (`From Base58`). |
| **FTP (`ftp`)** | Authenticating to the FTP server, downloading images, and enumerating `/home`. |
| **ExifTool & `xxd`** | Inspecting metadata and hexadecimal file headers of downloaded images. |
| **Python 3** | Patching corrupted PNG magic bytes (`89 50 4E 47 0D 0A 1A 0A`). |
| **Steghide & `unzip`** | Extracting embedded archives from images and unpacking credentials. |
| **OpenSSH (`ssh`)** | Logging into the target host as `slade`. |

---

## Phase 1: Reconnaissance & Web Enumeration

### 1.1 Port & Service Discovery (Nmap)

I ran an aggressive Nmap scan against `<TARGET_IP>` to identify open ports and services.

| Command | Purpose | Explanation |
| --- | --- | --- |
| `nmap -sS -sV -Pn -A <TARGET_IP>` | Service and OS enumeration | `-sS` performs a TCP SYN scan, `-sV` probes service versions, `-Pn` skips host discovery, and `-A` enables OS detection, version detection, and script scanning. |

![Nmap scan output showing ports 21, 22, 80, and 111 open](./images/03-nmap-scan.png)

The scan revealed:
- **21/tcp — FTP (`vsftpd 3.0.2`)**
- **22/tcp — SSH (`OpenSSH 6.7p1`)**
- **80/tcp — HTTP (`Apache httpd`, title *Purgatory*)**
- **111/tcp — `rpcbind`**

### 1.2 Web Discovery (Gobuster)

Browsing to `http://<TARGET_IP>` showed an **ARROWVERSE** story page about Oliver Queen and Lian Yu.

![Arrowverse homepage on port 80](./images/04-homepage.png)

I ran **Gobuster** with `directory-list-2.3-medium.txt` against the root URL, which discovered `/island/`.

| Command | Purpose | Explanation |
| --- | --- | --- |
| `gobuster dir -u http://<TARGET_IP> -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt` | Directory brute-forcing | Enumerates directories on the root web server using DirBuster's medium wordlist. |

![Gobuster scan discovering /island/](./images/05-gobuster-root.png)

Next, I ran Gobuster on `http://<TARGET_IP>/island/`, which revealed a 4-digit directory (`/island/2100/`).

![Gobuster scan discovering /island/2100/](./images/06-gobuster-island.png)

- **Answer 1 — Web Directory:** `2100`

### 1.3 Source Code Clue & `.ticket` Enumeration

Browsing to `http://<TARGET_IP>/island/2100/` displayed a page asking *"How Oliver Queen finds his way to Lian_Yu?"* with an unavailable embedded YouTube video.

![Web page at /island/2100/](./images/07-island-2100-page.png)

Viewing the page source (`view-source:`) revealed an HTML comment: `<!-- you can avail your .ticket here but how? -->`.

![HTML source comment hinting at a .ticket file](./images/08-island-2100-source.png)

I ran Gobuster again on `/island/2100/` with `-x .ticket` and found `green_arrow.ticket`.

| Command | Purpose | Explanation |
| --- | --- | --- |
| `gobuster dir -u http://<TARGET_IP>/island/2100/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x .ticket` | File brute-forcing with `.ticket` extension | `-x .ticket` searches for files ending in `.ticket`. |

![Gobuster finding green_arrow.ticket](./images/09-gobuster-ticket.png)

- **Answer 2 — File name found:** `green_arrow.ticket`

Reading `green_arrow.ticket` yielded the encoded token `RTy8yhBQdscX`. Meanwhile, visiting `http://<TARGET_IP>/island/` directly displayed the code word **`vigilante`**, which serves as the FTP username.

![Contents of green_arrow.ticket](./images/10-green-arrow-ticket.png)

![Code word vigilante on /island/](./images/11-island-codeword.png)

Using **CyberChef** (`From Base58`), I decoded `RTy8yhBQdscX` to obtain the **FTP password** (`[REDACTED]`).

![CyberChef Base58 decoding of green_arrow.ticket token](./images/12-base58-decode.png)

- **Answer 3 — FTP Password:** `[REDACTED]`

---

## Phase 2: FTP, PNG Repair & Steganography

### 2.1 FTP Login & File Retrieval

I connected to FTP as `vigilante` with the decoded password and listed three image files: `Leave_me_alone.png`, `Queen's_Gambit.png`, and `aa.jpg`.

![FTP login as vigilante and directory listing](./images/13-ftp-login.png)

I downloaded all three files locally with `get`.

![Downloading the three image files via FTP](./images/14-ftp-download-images.png)

### 2.2 Repairing Corrupted PNG Magic Bytes

Running `file Leave_me_alone.png` returned `data`, and `exiftool Leave_me_alone.png` reported `Error: File format error`.

![file and exiftool reporting a file format error on Leave_me_alone.png](./images/15-exiftool-error.png)

Researching this error confirmed that corrupted or altered magic bytes in the file header cause `exiftool` to fail.

![Notes on PNG magic bytes corruption](./images/16-magic-bytes-research.png)

Inspecting the header with `xxd Leave_me_alone.png | head -n 5` showed the first 4 bytes were `58 45 6f ae` (`XEo.`) instead of the standard PNG signature `89 50 4E 47`.

![xxd hex dump showing corrupted PNG header](./images/17-xxd-header.png)

I wrote a short Python one-liner to patch the first 8 bytes to `89504e470d0a1a0a` into `fixed.png` and verified it with `exiftool fixed.png`.

```bash
python3 -c '
data = bytearray(open("Leave_me_alone.png", "rb").read())
data[0:8] = bytes.fromhex("89504e470d0a1a0a")
open("fixed.png", "wb").write(data)
' && exiftool fixed.png
```

![Repairing Leave_me_alone.png with Python and verifying with exiftool](./images/18-python-fix-png.png)

Before opening `fixed.png`, an initial `steghide extract -sf aa.jpg` attempt with a guessed passphrase failed (`could not extract any data with that passphrase!`). Opening `fixed.png` then revealed the actual passphrase (`[REDACTED]`).

![Failed steghide extraction attempt before reading fixed.png](./images/19-steghide-wrong-pass.png)

![Viewing fixed.png to obtain the steghide passphrase](./images/20-fixed-png-passphrase.png)

### 2.3 Extracting `ss.zip` & Recovering SSH Credentials

Running `steghide extract -sf aa.jpg` with the passphrase from `fixed.png` extracted `ss.zip`.

![Extracting ss.zip from aa.jpg with steghide](./images/21-steghide-extract-zip.png)

Unzipping `ss.zip` (`unzip ss.zip`) produced `passwd.txt` and `shado`. (I initially mistyped `cat password.txt` before reading `cat passwd.txt`.)

![Unzipping ss.zip and reading passwd.txt](./images/22-unzip-passwd.png)

Reading `cat shado` revealed the **SSH password** (`[REDACTED]`).

![Reading shado containing the SSH password](./images/23-shado-password.png)

- **Answer 4 — File name with SSH password:** `shado`

To confirm the SSH username, I checked the parent directory in the active FTP session (`cd ..`, `ls -la`), which showed two home directories: `slade` and `vigilante`.

![Checking /home via FTP to identify the slade user](./images/24-ftp-find-slade.png)

---

## Phase 3: Initial Access & Privilege Escalation

### 3.1 SSH Login as `slade` & User Flag

I logged into SSH as `slade` (`ssh slade@<TARGET_IP>`) using the password from `shado`.

![SSH login as slade on LianYu](./images/25-ssh-slade.png)

Listing `/home/slade` and reading `cat user.txt` retrieved the **user flag** (`[REDACTED]`).

![Reading user.txt as slade](./images/26-user-flag.png)

- **Answer 5 — `user.txt`:** `[REDACTED]`

### 3.2 Escalating to `root` via `sudo /usr/bin/pkexec`

Checking `sudo -l` showed that `slade` can run `(root) PASSWD: /usr/bin/pkexec`.

![Output of sudo -l showing /usr/bin/pkexec](./images/27-sudo-l-pkexec.png)

After checking `/usr/bin/pkexec` privilege escalation references, I realized that because `sudo` already grants `slade` permission to run `/usr/bin/pkexec` as `root`, I could simply spawn a root shell directly with `sudo /usr/bin/pkexec /bin/sh`.

![Researching pkexec privilege escalation](./images/28-pkexec-research.png)

Running `sudo /usr/bin/pkexec /bin/sh` gave an immediate `root` shell (`uid=0(root)`).

![Spawning a root shell via sudo /usr/bin/pkexec /bin/sh](./images/29-sudo-pkexec-root.png)

Listing `/root` and reading `cat root.txt` retrieved the **root flag** (`[REDACTED]`).

![Reading root.txt as root](./images/30-root-flag.png)

- **Answer 6 — `root.txt`:** `[REDACTED]`

---

## Lessons Learned

- **Directory & Extension Enumeration:** Combining nested directory brute-forcing (`/island/` → `/island/2100/`) with HTML source inspection (`view-source:`) and extension fuzzing (`-x .ticket`) uncovered hidden entry points.
- **File Signature (Magic Bytes) Analysis:** When `file` or `exiftool` reports `data` or `File format error`, inspecting the hex header with `xxd` can reveal intentional header corruption that is easily repaired.
- **Dangerous `sudo` Rules (`pkexec`):** Allowing a user to run `pkexec` (or any binary capable of executing arbitrary commands) via `sudo` provides a direct path to a `root` shell.

---

## Conclusion

By enumerating `/island/2100/green_arrow.ticket`, decoding the Base58 FTP password, repairing `Leave_me_alone.png` to obtain the Steghide passphrase, extracting `shado` from `aa.jpg`, and executing `/bin/sh` via `sudo /usr/bin/pkexec`, I gained `root` access and captured both flags.

---

## References

- [TryHackMe — Lian_Yu](https://tryhackme.com/room/lianyu)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Gobuster Documentation](https://github.com/OJ/gobuster)
- [CyberChef — GCHQ](https://gchq.github.io/CyberChef/)
- [ExifTool Documentation](https://exiftool.org/)
- [Steghide Documentation](https://steghide.sourceforge.net/)
