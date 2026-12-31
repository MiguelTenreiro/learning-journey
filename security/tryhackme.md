# TryHackMe

[Back to index](../README.md)

Rooms I have completed on [TryHackMe](https://tryhackme.com/), and what I learned in each one.
This log leaves out answers and flags.

My profile: [tryhackme.com/p/MiguelTenreiro](https://tryhackme.com/p/MiguelTenreiro)

## Pre Security path

| Room | Topic | Tools |
|---|---|---|
| Offensive Security Intro | Finding hidden pages on a practice website | DirBuster |
| Defensive Security Intro | What defensive security teams do | |
| Careers in Cyber | Different jobs in security. My quiz match: **penetration tester** | |
| Inside a Computer System | The main parts of a computer and how it starts up | |

## My thoughts

- **Careers in Cyber:** The quiz matched me with penetration tester. I think I liked it. Only time will tell.

## Ideas worth remembering

### Finding hidden pages

A website can have pages that no link points to, such as `/admin`. Tools like DirBuster look for them by guessing:

1. Take a **wordlist**, a long list of common names
2. Add each name to the address: `example.com/admin`, `example.com/login`
3. Read the code the server answers with

| Code | Meaning |
|---|---|
| `200` | The page exists and opens |
| `301` or `302` | It exists, but sends me to another address |
| `403` | I am not allowed to see it |
| `404` | It does not exist |

`nmap` tries every **port** on a computer. DirBuster tries many **pages** on a website.

**Lesson:** hiding a page does not protect it. The page has to check who is opening it.

**Only test websites I own or have permission to test.**

### Offensive and defensive security

| | Offensive | Defensive |
|---|---|---|
| Goal | Find weaknesses before attackers do | Prevent, detect and stop attacks |
| Typical question | "How could I get in?" | "Is someone getting in?" |
| Example job | Penetration tester | SOC analyst |

Words that come up often on the defensive side:

- **SOC** (Security Operations Center): the team that watches systems for signs of an attack
- **Log**: a record of what happened on a system, such as who logged in and when
- **SIEM** (Security Information and Event Management): a tool that collects logs from many systems in one place and raises alerts
- **Alert**: a warning that something looks unusual. Someone still has to check whether it is a real attack
- **False positive**: an alert that turns out to be harmless
- **Incident response**: the steps taken when an attack is real

### What is inside a computer

| Part | What it does |
|---|---|
| Motherboard | Connects all the other parts |
| CPU | Runs the instructions |
| RAM | Holds what is in use right now. It is emptied when the power goes off |
| Storage (SSD or HDD) | Keeps files and the operating system, even without power |
| Power supply | Gives electricity to every part |

What happens when I press the power button:

1. The parts receive power and the **UEFI** starts. This is the software stored on the motherboard, and it replaced the older BIOS
2. The UEFI checks that the basic hardware works
3. It looks for a device to start from, following a set order
4. The **bootloader** on that device loads the operating system into RAM
5. The operating system takes control

**Why it matters for security:** whatever runs before the operating system is hard for the operating system to check. **Secure Boot** helps by only allowing signed, trusted software to start.
