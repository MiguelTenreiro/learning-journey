# TryHackMe

[Back to index](../README.md)

Rooms I have completed on [TryHackMe](https://tryhackme.com/), and what I learned in each one.
This log leaves out answers and flags.

## Pre Security path

| Room | Topic | Tools |
|---|---|---|
| Offensive Security Intro | Finding hidden pages on a practice website | DirBuster |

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
