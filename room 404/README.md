# Room 404 | TryHackMe Write-up

**By Antech** · **Web** · **Very Easy**

![Room 404 banner showing the Hacker Holidays hotel theme and the port 8080 hint](images/room-intro.png)

## About This Room

Room 404 is a Web room from TryHackMe’s Hacker Holidays event. The introduction describes a quiet room that is “not on the floor plan, not in the brochure, not on any door,” then points to port `8080` and says that “the rooms it never lists are the ones worth finding.” [TryHackMe room](https://tryhackme.com/room/hh-room404-804573bf)

The scenario is the Byte Lotus Hotel. Its guest-experience platform was shipped in a hurry, and the briefing says the night-shift developer “shipped more than the website.” The task page lists two objectives:

1. Dump the exposed source code.
2. Find the flag.

The room has one task and one question: **What is the flag?** The task page shows the accepted answer with a green **Correct Answer** confirmation.

![Task 1 briefing, room access details, and the Correct Answer confirmation](images/task-overview.png)

| Room detail | Value |
| --- | --- |
| Platform | TryHackMe |
| Event | Hacker Holidays — Day 2 |
| Category | Web |
| Difficulty | Very Easy |
| Points | 30 |
| Task | Web Hacker Holidays: Day 2 |

## Tools and Setup

I used a Linux terminal and a web browser. The room supplied a URL in the form `http://<MACHINE_IP>:8080`. In the commands below I replaced the lab address with `<MACHINE_IP>`. In the screenshots I redacted the network addresses, the terminal account details, and the flag value.

| Tool | What it did in this room |
| --- | --- |
| Nmap | Identified the open services and ran the `http-git` script. |
| Gobuster | Enumerated web paths and confirmed that `.git` was accessible. |
| git-dumper | Reconstructed a usable working tree from the exposed Git repository. |
| Browser and shell | Displayed the hotel site and inspected the recovered files. |

The original screenshots remain in the room folder. The copies under `images/` are the publication versions with the network addresses, terminal account details, and flag value redacted.

## Task 1 — Web Hacker Holidays: Day 2

### Reconnaissance with Nmap

I started with an Nmap scan of the lab machine. The scan used the same options shown in my terminal capture:

```bash
nmap -sS -sV -Pn -A <MACHINE_IP>
```

| Option | What it does |
| --- | --- |
| `-sS` | Runs a TCP SYN scan. A SYN/ACK response indicates an open port, and a reset indicates a closed port. |
| `-sV` | Probes open ports to identify the service and version listening on each one. |
| `-Pn` | Skips host discovery and treats the target as online. |
| `-A` | Enables OS detection, version detection, default scripts, and traceroute. It already includes version detection, so `-sV` is redundant here, but I kept the command as I ran it. |

The scan found two open TCP ports:

| Port | Service | What Nmap reported |
| --- | --- | --- |
| `22/tcp` | SSH | `OpenSSH 9.6p1 Ubuntu 3ubuntu13.16` on Ubuntu Linux |
| `8080/tcp` | HTTP | `Werkzeug httpd 3.0.1` running on Python `3.12.3` |

The useful finding was on the HTTP service. Nmap’s `http-git` script reported a Git repository at `/.git/`, gave the last commit message as `initial Byte Lotus guest platform`, and showed the page title `Byte Lotus &mdash; Stay Noticed`. Nmap also reported the server header as `Werkzeug/3.0.1 Python/3.12.3`.

![Nmap scan showing SSH on port 22, Werkzeug on port 8080, and the exposed Git repository](images/nmap-scan.png)

SSH was open, but it was not part of the path I followed. The room’s objectives pointed to the web application and its source, so I focused on port `8080`. The `http-git` result was an early warning that the web root contained development metadata that should never have been deployed.

### Looking at the public site

I opened `http://<MACHINE_IP>:8080/` in the browser. The page presented the Byte Lotus hotel brand, navigation for rooms, the app, the concierge, and a “Reserve a stay” button. The visible page did not link to a source download. At the bottom, the footer described the site as a **guest experience platform · build staging**.

![Byte Lotus landing page with the build staging footer](images/web-view.png)

That footer was a useful clue. A staging build suggests a deployment that was assembled quickly, and a rushed deployment is more likely to include files that belong to development rather than production. The `.git` path from Nmap gave me a specific thing to confirm.

### Confirming the exposed `.git` directory with Gobuster

I used Gobuster in directory mode to check for paths that were not linked from the visible page:

```bash
gobuster dir -u http://<MACHINE_IP>:8080 \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

| Part | What it does |
| --- | --- |
| `dir` | Selects Gobuster’s directory and file enumeration mode. |
| `-u` | Sets the target URL. |
| `-w` | Selects the wordlist. I used the SecLists `common.txt` list, which contains many common web paths and developer leftovers. |

Gobuster processed all `4,752` candidates. It reported the following paths, each with HTTP status `200 OK`:

| Path | Status | Size |
| --- | --- | --- |
| `.git` | `200` | `437` |
| `.git/HEAD` | `200` | `21` |
| `.git/logs/` | `200` | `165` |
| `.git/index` | `200` | `289` |
| `.git/config` | `200` | `92` |

![Gobuster results showing the accessible .git paths](images/directory-enumeration.png)

A `200` response means the server returned the requested resource rather than refusing it or redirecting it. In this case, the web server was serving the repository’s internal files. The results matched Nmap’s `http-git` finding, which made the exposure more than a guess.

### Recovering the repository with git-dumper

Downloading individual files by hand would leave the working tree incomplete. I used `git-dumper`, a tool built to reconstruct a Git repository from an exposed `.git` directory:

```bash
git-dumper http://<MACHINE_IP>:8080/.git room
```

| Part | What it does |
| --- | --- |
| `http://<MACHINE_IP>:8080/.git` | The URL of the exposed repository metadata. |
| `room` | The local output directory. |

`git-dumper` fetched the repository metadata and objects, then ran `git checkout` to materialize the files. The run ended with:

```text
[-] Sanitizing .git/config
[-] Running git checkout
Updated 3 paths from the index
```

![git-dumper reconstructing the repository and checking out the working tree](images/git-dumper.png)

The tool is intended for authorized testing. Running `git` against a repository controlled by someone else carries risk, so it belongs in a disposable lab environment. Here, the room explicitly asked me to dump the exposed source code.

### Inspecting the recovered source

I listed the recovered directory and read the files that looked relevant:

```bash
ls -la room
cat room/app.js
cat room/README.md
```

| Command | Purpose |
| --- | --- |
| `ls -la room` | Lists the directory in long format and includes hidden entries such as `.git`. |
| `cat room/app.js` | Prints the front-end JavaScript. |
| `cat room/README.md` | Prints the repository README, which often contains setup notes and internal context. |

The directory contained `.git`, `app.js`, `index.html`, and `README.md`. The JavaScript was a small front-end stub:

```javascript
// Byte Lotus guest app — front-end stub
// concierge personalization is served from the profiling service.
const API = "/api/guest";
async function greet() {
  // TODO: wire to live endpoint before launch
  console.log("Welcome back. your usual?");
}
greet();
```

The JavaScript did not contain the flag, but it did reveal an internal API path and a clear “stub” left in the deployed code. The README was more direct. Its flag value is redacted here:

```markdown
# Byte Lotus — Guest Experience Platform

Internal staging repository for the guest app and concierge personalization
service. Do not deploy this folder to production.

Staging flag (remove before launch): THM{…}
```

![Recovered files, the JavaScript stub, and the redacted staging flag in README.md](images/recovered-source.png)

The README described itself as an internal staging repository and told the reader not to deploy the folder to production. It also contained a staging flag with a note to remove it before launch. The note shows why the value was in the repository, but it does not make the exposure safe: the file was still being served to anyone who requested it.

I submitted the recovered value in the room’s answer field. The task page confirmed it with **Correct Answer**, as shown in the task screenshot above.

## Lessons Learned

- **An exposed `.git` directory is a source-code disclosure.** Git metadata is not just a list of filenames. It can reconstruct the working tree, reveal commit messages, and expose files that were never meant to be public. This matches [CWE-527](https://cwe.mitre.org/data/definitions/527.html), Exposure of Version-Control Repository to an Unauthorized Control Sphere.
- **“Remove before launch” only works if the file is removed.** A warning in a README is documentation, not a control. A pre-deployment check or secret scan would have caught the staging value before the folder reached the web root.
- **Do not deploy the repository itself.** A build or export step should publish only the files the application needs. Copying a working directory, including `.git`, is a common way to expose source code and history.
- **Deny dotfiles at the web server.** A reverse proxy or web server should reject requests to `.git`, `.svn`, `.env`, and similar paths instead of serving them. [CWE-538](https://cwe.mitre.org/data/definitions/538.html) covers sensitive information in externally accessible files and directories.
- **Enumeration finds unlinked content.** The public page did not advertise the repository. Nmap’s `http-git` script and Gobuster’s directory wordlist both found it because they checked the server rather than the visible navigation.
- **Small clues are worth following.** The footer’s `build staging` label supported what the exposed repository already suggested: this was a development deployment that had not been separated from production.

## Conclusion

Room 404 is a short introduction to source-code exposure through an exposed Git repository. The path was direct: Nmap found the open web service and the `http-git` result, Gobuster confirmed that `.git` was accessible, and `git-dumper` reconstructed the working tree. Reading the recovered README revealed the staging flag. The real lesson is the deployment mistake: a repository containing internal notes and a secret was placed in a public web root.

## References

- [TryHackMe — Room 404](https://tryhackme.com/room/hh-room404-804573bf)
- [Nmap reference guide](https://nmap.org/book/man.html)
- [Nmap `http-git` NSE script](https://nmap.org/nsedoc/scripts/http-git.html)
- [Gobuster](https://github.com/OJ/gobuster)
- [git-dumper](https://github.com/arthaud/git-dumper)
- [Git documentation](https://git-scm.com/docs)
- [CWE-527: Exposure of Version-Control Repository to an Unauthorized Control Sphere](https://cwe.mitre.org/data/definitions/527.html)
- [CWE-538: Insertion of Sensitive Information into Externally-Accessible File or Directory](https://cwe.mitre.org/data/definitions/538.html)
