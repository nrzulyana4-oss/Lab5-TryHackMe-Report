# Lab 5 — Vulnversity (TryHackMe) Walkthrough to Root

![Course](https://img.shields.io/badge/Course-IKB21403%20Vulnerability%20Analysis-blue)
![Lab](https://img.shields.io/badge/Lab-5%20Vulnversity-green)
![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Result](https://img.shields.io/badge/Result-ROOT%20achieved-success)

| | |
|---|---|
| **Name** | Siti Nurzulyana binti Yusree |
| **Student ID** | 52215125509 |
| **Class / Group** | L01-B04 |
| **Course** | IKB21403 / IKB21004 — Vulnerability Analysis |
| **Lecturer** | Ts. Adani Kamal |
| **Lab Title** | Lab 5 — TryHackMe Vulnversity |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Objectives](#2-objectives)
3. [Target & Environment](#3-target--environment)
4. [Methodology](#4-methodology)
5. [Walkthrough](#5-walkthrough)
   - [Step 1 — Deploying the Machine](#step-1--deploying-the-machine)
   - [Step 2 — Reconnaissance with Nmap](#step-2--reconnaissance-with-nmap)
   - [Step 3 — Directory Enumeration with Gobuster](#step-3--directory-enumeration-with-gobuster)
   - [Step 4 — Compromising the Webserver (File Upload)](#step-4--compromising-the-webserver-file-upload)
   - [Step 5 — Webserver Access & User Flag](#step-5--webserver-access--user-flag)
   - [Step 6 — Privilege Escalation: SUID Enumeration](#step-6--privilege-escalation-suid-enumeration)
   - [Step 7 — Root Flag Retrieval](#step-7--root-flag-retrieval)
6. [Task Answers](#6-task-answers)
7. [Room Completion](#7-room-completion)
8. [Conclusion](#8-conclusion)
9. [Reference](#9-reference)

---

## 1. Introduction

This lab explores the **Vulnversity** room on TryHackMe, an intentionally vulnerable Linux environment. The exercise shows how network discovery, web application testing and insecure file permissions can chain together to expose a system to unauthorised access. All activity was carried out inside the TryHackMe training environment.

## 2. Objectives

- Identify the accessible network services and their versions.
- Discover hidden web directories using Gobuster.
- Examine weaknesses in the file-upload validation.
- Investigate SUID permissions and retrieve both lab flags.

## 3. Target & Environment

| Role | Address |
|---|---|
| Target (Vulnversity) | `10.49.147.49` |
| AttackBox | `10.49.107.238` |

The target is an Ubuntu Linux host running on TryHackMe. I worked from the TryHackMe AttackBox using its terminal and browser.

## 4. Methodology

I split the exercise into four stages — reconnaissance, directory enumeration, web application testing, and privilege escalation — and collected evidence from the terminal and browser at each stage.

## 5. Walkthrough

### Step 1 — Deploying the Machine

I launched the target machine and connected to the AttackBox. Once both were up, the room showed the assigned IP addresses and the terminal was ready.

![Active lab machine and connected AttackBox](images/01-active-machine.png)

### Step 2 — Reconnaissance with Nmap

I ran a service-version scan to map the exposed services on the target.

```bash
nmap -sV 10.49.147.49
```

![Nmap service discovery results](images/02-nmap.png)

The scan reported **six open TCP ports**:

| Port | Service | Version |
|---|---|---|
| 21 | FTP | vsftpd 3.0.5 |
| 22 | SSH | OpenSSH 8.2p1 (Ubuntu) |
| 139 | NetBIOS | Samba smbd 4.6.2 |
| 445 | NetBIOS | Samba smbd 4.6.2 |
| 3128 | HTTP proxy | Squid 4.10 |
| 3333 | HTTP | Apache 2.4.41 (Ubuntu) |

The banners point to an Ubuntu host. The web server on the non-standard port **3333** became the focus of the next stage.

### Step 3 — Directory Enumeration with Gobuster

I ran Gobuster against the web service to find paths that were not linked from the main page.

![Gobuster directory enumeration](images/03-gobuster.png)

Gobuster returned `/images`, `/css`, `/js` and **`/internal`**, each with HTTP 301. Browsing to `/internal` revealed a **file upload form**.

![File upload page in the internal directory](images/04-upload-page.png)

### Step 4 — Compromising the Webserver (File Upload)

I tested the upload form in the controlled lab. A plain `.php` file is blocked, but the server accepted a file named **`shell.phtml`** — an alternative PHP extension the filter missed. The success message confirmed the upload went through, which shows the validation only checks for a limited set of extensions.

![Selected PHTML file](images/05-phtml-file.png)

![Successful file upload](images/06-upload-success.png)

### Step 5 — Webserver Access & User Flag

With a listener running on the AttackBox, requesting the uploaded `shell.phtml` triggered a reverse connection back to me, giving a shell as the **`www-data`** account.

```bash
nc -lvnp <port>     # listener on the AttackBox
```

![Reverse connection received from the target](images/07-reverse-shell.png)

From that shell I listed `/home`, found the user **`bill`**, and read the user flag from his home directory.

```bash
ls -la /home
cat /home/bill/user.txt
```

![Home directory listing and user flag](images/08-user-flag.png)

- **Webserver user:** `bill`
- **User flag:** `8bd7992fbe8a6ad22a63361004cfcedb`

### Step 6 — Privilege Escalation: SUID Enumeration

As `www-data`, I searched for root-owned files carrying the **SUID** bit, which run with the file owner's privileges regardless of who starts them.

```bash
find / -perm -4000 -type f 2>/dev/null
```

![Initial SUID search results](images/09-suid-search.png)

![SUID listing showing /bin/systemctl](images/10-suid-systemctl.png)

Alongside the usual utilities, the output included **`/bin/systemctl`** with the SUID bit set. That is a serious misconfiguration — `systemctl` manages system services, and running it as root lets an unprivileged user start a service that executes any command as root.

### Step 7 — Root Flag Retrieval

Using the SUID `systemctl`, I created a small service unit in `/tmp` that runs a command as root, linked it, and started it. The service wrote the protected root flag to a readable location, which I then displayed.

```bash
# create a service that copies the root flag somewhere readable
/bin/systemctl link /tmp/tmp.<rand>.service
/bin/systemctl enable --now /tmp/tmp.<rand>.service
cat /tmp/flag.txt
```

![Service configuration and activation evidence](images/11-systemctl-exploit.png)

![Root flag displayed in the terminal](images/12-root-flag.png)

- **Abused SUID binary:** `/bin/systemctl`
- **Root flag:** `a58ff8579f0a9270368d33a9966c7fd5`

The interactive prompt still shows `www-data`, because the privileged action runs inside the service as root rather than dropping me into an interactive root shell — but the result is the same: the root-only file was read.

## 6. Task Answers

| Task | Question / finding | Answer |
|---|---|---|
| 1 | Deploy the machine | Completed |
| 2 | Number of open ports | 6 |
| 2 | Squid proxy version | 4.10 |
| 2 | Ports scanned with `-p-400` | 400 |
| 2 | Likely operating system | Ubuntu |
| 2 | Web server port | 3333 |
| 2 | Verbose flag | `-v` |
| 3 | Upload directory | `/internal/` |
| 4 | Blocked extension | `.php` |
| 4 | Accepted extension | `.phtml` |
| 4 | Webserver user | `bill` |
| 5 | Unusual SUID file | `/bin/systemctl` |

A couple of rows (the blocked extension and the Nmap option flags) are answers to the TryHackMe room's own questions, which I completed in the room but did not screenshot individually. The rest are backed by the terminal and browser evidence shown above.

## 7. Room Completion

The final TryHackMe screen confirms all five tasks were completed, with 104 points earned.

![TryHackMe room completion evidence](images/13-room-complete.png)

## 8. Conclusion

This exercise showed how several small weaknesses connect into a full compromise. Network scanning exposed the web service on port 3333, directory enumeration uncovered the hidden upload page, and the weak upload filter let me run code as `www-data`. The SUID bit on `systemctl` then turned that limited access into a root-level read. To reduce these risks, administrators should restrict the file types an upload accepts, stop uploaded files from executing, and regularly audit which binaries carry the SUID bit.

## 9. Reference

1. TryHackMe — *Vulnversity room*. https://tryhackme.com/room/vulnversity
2. GTFOBins — *systemctl (SUID privilege escalation)*. https://gtfobins.github.io/gtfobins/systemctl/
3. Nmap Project — *Nmap Reference Guide*. https://nmap.org/book/man.html
4. Tools used: Nmap, Gobuster, Netcat, Linux `find` (SUID enumeration), systemctl.
