# Pre-Security Labs on TryHackMe

**Date:** 03 December 2026  
**Author:** MD Mahafuz Faysal  
**Post:** 01

## My journey so far

I have been working through these labs for the last six months, more than six months actually. I was learning and completing the labs, but I was not updating anything anywhere. So I have decided to update each section from now on, one by one, starting with this post.

My goal is to become a Junior Penetration Tester just for now, but I am keen to learn through Red Teaming. Inside TryHackMe Learning, the first task is Computer Science Basics. In that, Pre-Security comes first. So before anything else, I have to complete Pre-Security. That is why I started with Pre-Security.

## Overview: what I learned, how I practised, and how far it took me

I completed these labs hands-on on TryHackMe, task by task, following each lab step by step and practising what it taught. That is how I learned it, not by reading only, but by doing it in the labs.

What I learned across these sections: the basics of cyber security, how computers work, how operating systems work, how networks work, and how the web works. That took my knowledge from the very beginning to a clear foundation. Now I understand the base that penetration testing builds on: computers, operating systems, networks, and the web. I am still learning, and I will keep building on this foundation.

Below is the overview of the sections I have completed so far. For each lab I have written what I learned from it, and how it will help me in the future.

## *Section 1: Introduction to Cyber Security*

### Lab 01: Offensive Security Intro

**What I learned:** What offensive security is, how attackers think, and how I find weaknesses in a system as a penetration tester.

**How it will help me in future:** This is the base of my goal. In the Junior Penetration Tester path, and in Red Team work, I will use this way of thinking every day: find the weakness first, then show how it can be fixed.

### Lab 02: Defensive Security Intro

**What I learned:** What defensive security is, how defenders protect systems, and how the Blue Team detects and stops attacks.

**How it will help me in future:** I must understand defence too. Knowing how defenders work helps me write better reports, and it will help me in SOC work, where defence is the main job.

### Lab 03: Careers in Cyber Security

**What I learned:** What careers exist in cyber security, what each role does, and which skills each role needs.

**How it will help me in future:** It helped me choose my direction clearly: SOC as the entry route, with Red Team practice alongside it. I know now which roles to aim for and what to learn next.

## *Section 2: Computer Fundamentals*

### Lab 01: Inside a Computer System

**What I learned:** What is inside a computer, how its parts work together, and how data moves inside it.

**How it will help me in future:** In penetration testing I will work with systems every day. Knowing what is inside a computer helps me understand where a problem is, and in which part of the system it happens.

### Lab 02: Computer Types

**What I learned:** The different types of computers and devices, and what each type is used for.

**How it will help me in future:** Systems I test will not all be the same. Knowing computer types helps me understand the target I am working with before I start testing it.

### Lab 03: Client Server Basics

**What I learned:** How clients and servers talk to each other, and how a request goes from a user to a server and back.

**How it will help me in future:** Almost everything in penetration testing and in SOC work is client and server. This helps me in the Web and Network sections of the Junior Penetration Tester path, and in understanding how attacks and defences work over a network.

### Lab 04: Virtualization Basics

**What I learned:** What virtualization is, what hypervisors and virtual machines are, and how containers work.

**How it will help me in future:** I use virtual machines for my own lab practice, and real systems I test are often virtual. This helps me set up labs safely and understand virtual systems in future work.

### Lab 05: Cloud Computing Fundamentals

**What I learned:** What cloud computing is, and how services run in the cloud instead of on one computer.

**How it will help me in future:** Many companies now run in the cloud. This helps me in the Cloud Security part of my learning, and in understanding cloud targets in future penetration testing work.

## *Section 3: Operating System Basics*

### Lab 01: Operating System Introduction

**What I learned:** What an operating system is, what it does, and how it manages the computer.

**How it will help me in future:** Every system I test runs an operating system. This is the base for everything after it: Windows, Linux, and operating system security.

### Lab 02: Windows Basics

**What I learned:** How Windows works, its parts, and how to use it.

**How it will help me in future:** Most company computers run Windows. This helps me in SOC work, in understanding Windows systems I will defend or test, and in the Windows parts of the Junior Penetration Tester path.

### Lab 03: Linux CLI Basics

**What I learned:** How to use Linux from the command line, and the basic commands to move around and work in Linux.

**How it will help me in future:** Linux is the main system for penetration testing tools, including Kali Linux. This helps me in almost every later section, especially in the Red Team labs where I will use the Linux command line daily.

### Lab 04: Windows CLI Basics

**What I learned:** How to use Windows from the command line, and the basic commands to work in Windows.

**How it will help me in future:** This helps me in SOC and Windows work, where the command line is faster than clicking, and in understanding Windows systems during testing.

### Lab 05: Operating System Security

**What I learned:** How operating systems can be attacked, and how they are protected.

**How it will help me in future:** This connects directly to penetration testing and SOC work. Knowing how an operating system is secured helps me find where it is weak, and helps me explain how to fix it.

## *Section 4: Software Basics*

### Lab 01: Data Representation

**What I learned:** How computers store data as binary, what bits and bytes are, how numbers and colours are represented, and how hexadecimal works. For example, 240 in decimal is 11110000 in binary and F0 in hex.

**How it will help me in future:** This is the base of how data is stored and read inside a computer. It helps me in encoding and decoding work, in reading data during testing, and in later sections where I will work with files, payloads, and network data.

### Lab 02: Data Encoding

**What I learned:** How text is turned into numbers that a computer can store, and the different character sets: ASCII, ISO-8859-1 and ISO-8859-2, and Unicode with UTF-8, UTF-16, and UTF-32.

**How it will help me in future:** Encoding is used everywhere in web work. This helps me in web penetration testing, where encoding is often part of how attacks and bypasses work, and in understanding how data moves between systems.

### Lab 03: Python: Simple Demo

**What I learned:** The basics of Python by building a Guess the Number game: variables, print() to show text, int() to change input into a number, if/elif/else conditions, and while loops to repeat until the guess is right.

**How it will help me in future:** Python is the main language for security tools and automation. This is my first step toward writing my own scripts for recon, scanning, and automation in penetration testing and bug bounty work.
**Commands I used:**

| Command | Task | What it does |
| --- | --- | --- |
| `import random` | Task 2 Variables | Brings in Python's random-number tools, so the game can pick a secret number. |
| `random.randint(1, 20)` | Task 2 Variables | Picks a whole number between 1 and 20 as the secret number. `random` is the toolset, `randint` means random integer, `(1, 20)` is the range from 1 to 20. |
| `print()` | Task 2 Variables | Shows text on the screen. |
| `input()` | Task 2 Variables | Waits for my guess and reads what I type. |
| `int()` | Task 2 Variables | Changes the typed text into a number, so it can be compared with the secret number. |
| `tries = tries + 1` | Task 2 Variables | Adds 1 to the guess count after each guess. |
| `if / elif / else` | Task 3 Conditionals | Checks the guess: right, too high, too low, or out of range. |
| `while guess != secret` | Task 4 Iterations | Repeats the guessing until the guess matches the secret number. `while` means repeat while the condition is true, `guess != secret` means the guess is not yet the secret number. |


### Lab 04: JavaScript: Simple Demo

**What I learned:** The basics of JavaScript in Node.js, by building the same Guess the Number game: let for variables, const for values that never change, Math.random() for a random secret number, console.log() to show text, readline to wait for my guess, parseInt() to change text into a number, and while loops with if/else if/else hints.

**How it will help me in future:** JavaScript is the language of the web. Understanding it helps me in web penetration testing and bug bounty work, where I will read website code, test how it behaves, and work with attacks like XSS.
**Commands I used:**

| Command | Task | What it does |
| --- | --- | --- |
| `node demo.js` | Tasks 1–3 | Runs the JavaScript file. `node` is Node.js, which runs JavaScript outside the browser, `demo.js` is the file to run. |
| `let` and `const` | Tasks 1–3 | Store values. `let` is for values that change, like my guess, `const` is for values that never change. |
| `Math.floor(Math.random()*20)+1` | Tasks 1–3 | Makes the secret number. `Math.random()` gives a random decimal from 0 to below 1, `*20` scales it to 0–20, `Math.floor()` rounds it down to a whole number, `+1` shifts it to 1–20. |
| `console.log()` | Tasks 1–3 | Shows text on the screen. |
| `readline` | Tasks 1–3 | Waits for my guess and reads what I type. |
| `parseInt(text, 10)` | Tasks 1–3 | Changes the typed text into a number. `parseInt` means parse to an integer, `text` is what I typed, `10` means base 10, normal decimal numbers. |
| `if / else if / else` | Conditional Statements task | Gives a hint when the guess is too high, too low, or out of range. |
| `while` loop | Iterations task | Repeats the guessing until the guess is right. |


### Lab 05: Database SQL Basics

**What I learned:** What a database is, how information is stored in tables with columns and rows, and how one row is one complete record. I practised SQL queries on a café database: SELECT to choose columns, FROM to choose the table, WHERE to filter rows, and ORDER BY to sort results.

**How it will help me in future:** SQL is the base of SQL injection, one of the OWASP Top 10. Understanding databases and queries helps me find and explain SQL injection in web testing, and in SOC work when I need to search through data.
**Commands I used:**

| Command | Task | What it does |
| --- | --- | --- |
| `SELECT * FROM Orders` | Task 2 | Shows all rows from the Orders table. `SELECT` means choose, `*` means all columns, `FROM Orders` means from the Orders table. |
| `WHERE drink = 'Coffee'` | Task 2 | Keeps only the rows where the drink is Coffee. |
| `ORDER BY price` | Task 2 | Sorts the results by price, lowest first. `ORDER BY price DESC` sorts highest first. |


## *Section 5: Network Fundamentals*

### Lab 01: What is Networking

**What I learned:** What networking is, and how computers connect and talk to each other.

**How it will help me in future:** Networking is the base of all cyber security work. This helps me in every later section, especially in the Network parts of the Junior Penetration Tester path and in SOC alert work.

### Lab 02: Intro to LAN

**What I learned:** What a local area network is, and how computers connect inside one network.

**How it will help me in future:** Company networks are LANs. This helps me understand the network I am defending or testing, and how traffic moves inside it.

### Lab 03: OSI Model

**What I learned:** The OSI model, its layers, and what each layer does.

**How it will help me in future:** The OSI model is used in networking, in SOC work, and in penetration testing to find where a problem is. When something goes wrong, I can now say which layer it is in.

### Lab 04: Packets and Frames

**What I learned:** What packets and frames are, and how data is broken into pieces and sent across a network.

**How it will help me in future:** This helps me in network analysis, in reading tools like Wireshark, and in the Network sections of the Junior Penetration Tester path, where I will look at real traffic.

### Lab 05: Extending Networks

**What I learned:** How networks are extended, and how larger networks are built from smaller ones.

**How it will help me in future:** Real company networks are large. This helps me understand bigger networks in future work, and how traffic moves between different parts of a network.

## *Section 6: How the Web Works*

### Lab 01: DNS in Detail

**What I learned:** What DNS is, and how a website name is turned into an address a computer can reach.

**How it will help me in future:** DNS is used in every web attack and in web defence. This helps me in the Web sections of the Junior Penetration Tester path, and in SOC work where DNS is often part of an alert.

### Lab 02: HTTP in Detail

**What I learned:** What HTTP is, and how a browser and a web server talk to each other.

**How it will help me in future:** Web testing is mostly HTTP. This helps me in the Web Hacking sections of the Junior Penetration Tester path, and in understanding how web attacks work.

### Lab 03: How Websites Work

**What I learned:** How a website is built and how it works from the browser to the server.

**How it will help me in future:** To test a website, I must first understand how it works. This helps me in web penetration testing, and in my bug bounty learning, where websites are the target.

### Lab 04: Putting It All Together

**What I learned:** How DNS, HTTP, and websites all work together as one system.

**How it will help me in future:** This joined the whole picture for me. In future work, when I test a website or look at a web alert, I will use this full picture, not just one part of it.

## *Section 7: Attacks & Defenses*

### Lab 01: The CIA Triad

**What I learned:** The three pillars of cyber security: Confidentiality, Integrity, and Availability. Confidentiality keeps information private, Integrity keeps it correct and unchanged, and Availability keeps it reachable when it is needed. Together they shape how I think about protecting a system.

**How it will help me in future:** Every security decision I make in SOC work and penetration testing comes back to the CIA Triad. When I look at an incident or a weakness, I can now say which pillar it breaks and what it puts at risk.

### Lab 02: Cryptography Concepts

**What I learned:** How encryption protects data: symmetric encryption uses one shared key, asymmetric encryption uses a public and private key pair. I learned the key distribution problem and the mailbox analogy, how HTTPS uses a hybrid approach — asymmetric encryption to exchange the key, symmetric encryption for the bulk data — and how certificates and Certificate Authorities prove a website is genuine.

**How it will help me in future:** Encryption is behind almost everything on the web: HTTPS, logins, and secure data. Understanding it helps me in web penetration testing and in SOC work when I need to explain how data is protected or where it can be exposed.

### Lab 03: Become a Hacker

**What I learned:** How to think like an attacker and chain small weaknesses into full access. On the practice shop I found the hidden login page with Gobuster — only /login loaded, the other pages gave 404 — then used Hydra to run a dictionary attack and found the admin password "qwerty". One weak password plus one hidden page was enough to take over the account. I also learned the core terms: Scope, Vulnerability, Exploit, Enumeration, Credentials, Authentication, and Dictionary attack.

**How it will help me in future:** This is the offensive mindset at the base of penetration testing and bug bounty work. Enumeration, finding hidden pages, and chaining weaknesses are the skills I will use every day as a Red Team learner.
**Commands I used:**

Task 2 — finding hidden pages. I used Gobuster to find hidden pages automatically, instead of trying page names by hand one by one.

```
gobuster dir --url http://www.onlineshop.thm/ -w /usr/share/wordlists/dirbuster/directory-list.txt
```

| Part | What it does |
| --- | --- |
| `gobuster` | The tool. |
| `dir` | Uses directory and file enumeration mode. |
| `--url http://www.onlineshop.thm/` | Sets the target website. |
| `-w /usr/share/wordlists/dirbuster/directory-list.txt` | Specifies the wordlist file with page names to try. |

It found `/login`, the hidden page.

Task 3 — finding a weak password. I used Hydra to run a dictionary attack on the login page.

```
hydra -l admin -P passlist.txt www.onlineshop.thm http-post-form "/login:username=^USER^&password=^PASS^:F=incorrect" -V
```

| Part | What it does |
| --- | --- |
| `hydra` | The command-line tool used to perform the dictionary attack. |
| `-l admin` | Attempts to log in using the username admin. |
| `-P passlist.txt` | Specifies the password list to try. |
| `www.onlineshop.thm` | Sets the target website. |
| `http-post-form` | Indicates that this is an HTTP POST request form. |
| `"/login:username=^USER^&password=^PASS^:F=incorrect"` | Specifies how the login request is sent and how Hydra determines whether a login attempt has failed. |
| `-V` | Enables verbose output, which displays each username and password attempted. |

It found the admin password `qwerty`.


### Lab 04: Become a Defender

**What I learned:** How to think like a defender by mapping the client's infrastructure like a city: employee devices are the homes, the web server is the shop, the mail server is the post office, the firewall is the city gate, and the internet is everything outside the walls. An attacker compromises one asset and pivots to the next, so I learned the five defender moves: Prevention, Detection, Mitigation, Analysis, and Response — plus the defender principles: threat anticipation, attack awareness, risk prioritization, and continuous adaptation. No single tool stops every attack, so layered defences make it much harder for an attacker to succeed.

**How it will help me in future:** This is the daily shape of Blue Team and SOC work: map what needs protecting, decide what matters most, and layer protection around it. It mirrors the SOC analyst role I am aiming for.

## My certificates

I completed the TryHackMe Pre-Security path on 06 December 2026.

**Certificate:** [Pre-Security Professional Certificate (SEC0)]() "In Process"

## Pre-Security Path — Summary Report

TryHackMe Pre-Security (SEC0) — 7 sections, 31 labs — completed 06 December 2026.

**What I learned, start to finish**

- **Introduction to Cyber Security** — offensive and defensive security, and cyber careers. It gave me my direction: SOC as the entry route, Red Team practice alongside.
- **Computer Fundamentals** — what is inside a computer, computer types, client-server, virtualization, cloud. The base for understanding every system I will test or defend.
- **Operating System Basics** — how operating systems work, Windows and Linux, the command line, OS security. The base for Windows and Linux work in SOC and pentesting.
- **Software Basics** — binary and hex, data encoding, Python, JavaScript, SQL. My first coding and database skills, the base of scripting, web attacks, and SQL injection.
- **Network Fundamentals** — networking, LAN, OSI model, packets and frames. The base for reading traffic and finding where a problem sits in a network.
- **How the Web Works** — DNS, HTTP, how websites work. The base for web testing, where almost every attack and alert lives.
- **Attacks & Defenses** — CIA Triad, cryptography, thinking like a hacker and like a defender. It joined everything into one picture: how attacks happen, and how defence stops them.

**Commands I used, in short**

- Python: I used print(), input(), int(), random, and while loops to build the guessing game.
- JavaScript: I used node, console.log(), parseInt(), and readline to build the same game.
- SQL: I used SELECT, WHERE, and ORDER BY to ask the database questions.
- Gobuster: I used it for finding hidden pages.
- Hydra: I used it for guessing passwords.

**How it will help me in future**

This path gave me the foundation for the Junior Penetration Tester path and for SOC work: I can now read a system, a network, and a website, find where it is weak, explain how to fix it, and think on both the Red and Blue side.

## Also posted on

- LinkedIn: *link will be added once posted*
- Hashnode: [Pre-Security Labs on TryHackMe](https://mahafuzfaysal2104.hashnode.dev/pre-security-labs-on-tryhackme)

