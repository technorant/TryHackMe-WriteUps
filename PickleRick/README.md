# Pickle Rick

**Platform:** [TryHackMe — Pickle Rick](https://tryhackme.com/room/picklerick)

**Category:** Web / Privilege Escalation

**Status:** Documented

![Pickle Rick room banner and introduction on TryHackMe](./images/01-room-intro.png)

## Introduction & Objectives

> *"A Rick and Morty CTF. Help turn Rick back into a human!"*

This Rick and Morty-themed challenge requires exploiting a web server and finding three secret ingredients to help Rick make his potion and transform himself back into a human from a pickle:

1. **What is the first ingredient that Rick needs?**
2. **What is the second ingredient in Rick's potion?**
3. **What is the last and final ingredient?**

![TryHackMe Pickle Rick task overview showing the three questions](./images/02-task-overview.png)

---

## Environment & Connection Setup

I connected to the TryHackMe lab network from my local Linux machine using **OpenVPN**. Throughout this write-up, `<TARGET_IP>` represents the assigned TryHackMe machine IP address.

---

## Tools Used

| Tool | Purpose |
| --- | --- |
| **Nmap** | Port scanning, service version detection, OS fingerprinting, and traceroute. |
| **Gobuster** | Brute-forcing hidden web directories and `.php` files. |
| **Web Browser** | Inspecting the web application, `robots.txt`, `/assets/`, and the Command Panel. |
| **Linux CLI utilities** | Enumerating files and privileges inside the web portal (`ls`, `less`, `sudo`, `find`, `od`). |

---

## Phase 1: Reconnaissance & Enumeration

### 1.1 Port & Service Discovery (Nmap)

I started with an aggressive Nmap scan against `<TARGET_IP>` to identify open TCP ports and running services.

| Command | Purpose | Explanation |
| --- | --- | --- |
| `nmap -sS -sV -Pn -A <TARGET_IP>` | Service and OS enumeration | `-sS` runs a TCP SYN scan, `-sV` probes service versions, `-Pn` skips host discovery, and `-A` enables OS detection, version detection, script scanning, and traceroute. |

![Nmap scan output showing ports 22 and 80 open](./images/03-nmap-scan.png)

The scan revealed two open ports:
- **22/tcp — SSH (`OpenSSH 8.2p1`):** Ubuntu Linux SSH service.
- **80/tcp — HTTP (`Apache httpd 2.4.41`):** Serving a page titled *Rick is sup4r cool*.

### 1.2 Web Enumeration (`robots.txt` & Gobuster)

Browsing to `http://<TARGET_IP>` displayed a message from Rick asking Morty to log into his computer and find the last three secret ingredients.

![Pickle Rick home page on port 80](./images/04-home-page.png)

Checking `http://<TARGET_IP>/robots.txt` revealed a single string (`[REDACTED]`), which later served as the login password.

![robots.txt content on the web server](./images/05-robots-txt.png)

Next, I ran **Gobuster** with `-x php` to enumerate directories and PHP endpoints.

| Command | Purpose | Explanation |
| --- | --- | --- |
| `gobuster dir -u http://<TARGET_IP> -w /usr/share/dirb/wordlists/common.txt -x php` | Directory and PHP file brute-forcing | `-u` sets the target URL, `-w` specifies the dirb `common.txt` wordlist, and `-x php` appends `.php` to each wordlist entry. |

![Gobuster scan results discovering login.php, portal.php, and assets](./images/06-gobuster.png)

Gobuster discovered:
- `/assets/` (`301` redirect)
- `/login.php` (`200`)
- `/portal.php` and `/denied.php` (`302` redirecting to `/login.php`)

Inspecting `/assets/` showed directory listing enabled with front-end assets and images.

![Apache directory listing of /assets/](./images/07-assets-dir.png)

---

## Phase 2: Initial Access (Portal Login & Command Panel)

Navigating to `/login.php` presented the **Portal Login Page**. Using the username `R1ckRul3s` (from the home page source) and the password from `robots.txt` (`[REDACTED]`), I logged in and was redirected to `/portal.php`.

![Portal Login Page at /login.php](./images/08-login-page.png)

The `/portal.php` page exposed a **Command Panel** that executes OS commands directly on the server.

![Authenticated Command Panel at /portal.php](./images/09-portal-command-panel.png)

### 2.1 First Ingredient

I listed the web root directory with `ls -la` (`ls la` in the input) and found `Sup3rS3cretPickl3Ingred.txt` and `clue.txt`.

![Directory listing of the web root via Command Panel](./images/10-portal-ls-la.png)

Attempting to read `clue.txt` with `cat clue.txt` returned a restriction message (*"Command disabled to make it hard for future PICKLEEEE RICCCKKKK"*).

![Command Panel blocking the cat command](./images/11-cat-disabled.png)

I bypassed the `cat` filter by using `less` instead:

- `less clue.txt` → *"Look around the file system for the other ingredient."*

![Reading clue.txt with less](./images/12-less-clue.png)

- `less Sup3rS3cretPickl3Ingred.txt` → Revealed the **first ingredient** (`[REDACTED]`).

![Reading Sup3rS3cretPickl3Ingred.txt with less](./images/13-first-ingredient.png)

- **Answer 1 — First ingredient:** `[REDACTED]`

---

## Phase 3: Privilege Escalation & Remaining Ingredients

### 3.1 Checking `sudo` Privileges

To see what privileges the web server user (`www-data`) had, I ran `sudo -l` in the Command Panel.

![Output of sudo -l showing NOPASSWD ALL for www-data](./images/14-sudo-l.png)

`www-data` can run `(ALL) NOPASSWD: ALL`, meaning any command can be executed as `root` without a password. I verified this by running `sudo whoami`, which returned `root`.

![Confirming root execution with sudo whoami](./images/15-sudo-whoami.png)

### 3.2 Second Ingredient

I searched the filesystem for files matching `*ingredient*` using `sudo`:

```bash
sudo find / -type f -iname "*ingredient*" 2>/dev/null
```

This located `/home/rick/second ingredients`.

![Finding the second ingredient file under /home/rick](./images/16-find-second-ingredient.png)

Reading it with `sudo less "/home/rick/second ingredients"` revealed the **second ingredient** (`[REDACTED]`).

![Reading /home/rick/second ingredients with sudo less](./images/17-second-ingredient.png)

- **Answer 2 — Second ingredient:** `[REDACTED]`

### 3.3 Third Ingredient

Next, I listed all files inside `/root` with `sudo find /root -type f 2>/dev/null`, which revealed `/root/3rd.txt`.

![Listing files in /root to find 3rd.txt](./images/18-find-root-files.png)

Because normal `less` returned empty due to hidden/control characters in `/root/3rd.txt`, I used `sudo od -c /root/3rd.txt` to dump the character-by-character contents and recover the **third ingredient** (`[REDACTED]`).

![Dumping /root/3rd.txt with sudo od -c](./images/19-third-ingredient.png)

- **Answer 3 — Final ingredient:** `[REDACTED]`

---

## Lessons Learned

- **Command Blacklists Are Easily Bypassed:** Blocking only `cat` in a web command panel does not prevent arbitrary file reads when alternatives like `less` or `od` are available. Never expose raw OS command execution to users.
- **Excessive `sudo` Privileges (`NOPASSWD: ALL`):** Granting `www-data` passwordless `sudo` for all commands turns any web application vulnerability into immediate `root` compromise.
- **Sensitive Data in `robots.txt`:** `robots.txt` is publicly accessible and should never contain credentials or sensitive hints.

---

## Conclusion

By enumerating `/robots.txt` and `/login.php`, bypassing the `cat` restriction in `/portal.php` with `less`, and leveraging `www-data`'s `NOPASSWD: ALL` `sudo` rule alongside `find` and `od -c`, I recovered all three ingredients needed to turn Rick back into a human.

---

## References

- [TryHackMe — Pickle Rick](https://tryhackme.com/room/picklerick)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Gobuster Documentation](https://github.com/OJ/gobuster)
- [GNU Coreutils — `od` invocation](https://www.gnu.org/software/coreutils/manual/html_node/od-invocation.html)
