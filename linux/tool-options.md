# Useful Options by Tool

[Back to index](../README.md)

The options I am most likely to need, and when to use them. This is not a full list: run `man tool` or `tool --help` for the rest.

## Contents

- [nmap](#nmap)
- [nc](#nc)
- [ncat](#ncat)
- [openssl s_client](#openssl-s_client)
- [ssh](#ssh)
- [scp](#scp)
- [find](#find)
- [grep](#grep)

## nmap

**Only scan computers I own or have permission to test.**

| Option | What it does | When to use it |
|---|---|---|
| `-p 80,443` | Checks specific ports | I know which ports matter |
| `-p 1000-2000` | Checks a range | The port is somewhere in a range |
| `-p-` | Checks all 65535 ports | I do not want to miss anything |
| `-F` | Checks only the 100 most common ports | I want a quick first look |
| `-sV` | Identifies the program and version | I already found open ports |
| `-sC` | Runs the default scripts | I want more detail about a service |
| `-sn` | Finds active computers, without scanning ports | I want to know what is on my network |
| `-Pn` | Skips the check that the computer is online | It is online but does not answer ping |
| `-O` | Guesses the operating system (needs `sudo`) | I need to know what the computer runs |
| `--open` | Shows only open ports | The output is too long |
| `-v` | Shows progress | The scan is slow |
| `-oN scan.txt` | Saves the result to a file | I want to keep it for later |

A common order: find the open ports first, then look closely at only those.

```bash
nmap -p- --open localhost
nmap -sV -sC -p 1100,1500 -oN scan.txt localhost
```

## nc

There are several versions of `nc`, so some options may differ.

| Option | What it does | When to use it |
|---|---|---|
| `-l` | Listens for a connection | I want this computer to receive data |
| `-v` | Shows what is happening | I am not sure it connected |
| `-z` | Tests a port without sending data | I only want to know if it is open |
| `-n` | Skips name lookups | I am using IP addresses |
| `-w 3` | Gives up after 3 seconds | It hangs without answering |
| `-u` | Uses UDP instead of TCP | The service uses UDP |

## ncat

| Option | What it does | When to use it |
|---|---|---|
| `--ssl` | Encrypts the connection | The port expects SSL/TLS |
| `--ssl-verify` | Also checks the certificate | I need to be sure who I am talking to |
| `-l` | Listens for a connection | I want this computer to receive data |
| `-k` | Keeps listening after a connection ends | Several connections will arrive |
| `-v` | Shows what is happening | Something is not working |

## openssl s_client

| Option | What it does | When to use it |
|---|---|---|
| `-connect host:port` | Chooses where to connect | Always |
| `-quiet` | Hides the certificate details and keeps the connection open | I want to send text |
| `-showcerts` | Shows all certificates sent by the server | I am checking a certificate |
| `-servername name` | Tells the server which site I want | One server hosts several sites |

Without `-quiet`, a line that starts with a capital `Q` or `R` is treated as a command instead of text.

## ssh

| Option | What it does | When to use it |
|---|---|---|
| `-p 2222` | Uses another port | The server does not use port 22 |
| `-i mykey` | Logs in with a private key | I have a key instead of a password |
| `-v` | Shows every step | The login fails and I do not know why |
| `-t` | Forces a terminal | I run an interactive program directly |
| `-L 8080:localhost:80` | Makes a remote port available on my computer | A service is only reachable from the server |

A command at the end runs on the server and returns: `ssh maria@example.com ls`

## scp

| Option | What it does | When to use it |
|---|---|---|
| `-P 2222` | Uses another port (capital P) | The server does not use port 22 |
| `-i mykey` | Uses a private key | I have a key instead of a password |
| `-r` | Copies a folder and its contents | I am copying more than one file |
| `-p` | Keeps dates and permissions | They matter for the copy |

## find

| Option | What it does | When to use it |
|---|---|---|
| `-type f` / `-type d` | Only files / only folders | Almost always |
| `-name "*.txt"` | Matches the name | I know part of the name |
| `-iname "*.txt"` | Same, ignoring upper and lower case | I am not sure how it is written |
| `-size 500c` | Matches the size in bytes | I know the exact size |
| `-user alice` / `-group staff` | Matches the owner / group | I know who it belongs to |
| `-perm 600` | Matches exact permissions | I am checking permissions |
| `-mtime -1` | Changed in the last 24 hours | I am looking for recent files |
| `-maxdepth 2` | Limits how deep it searches | There are too many folders |
| `-exec file {} \;` | Runs a command on each result | I want to do something with them |

## grep

| Option | What it does | When to use it |
|---|---|---|
| `-i` | Ignores upper and lower case | I am not sure how it is written |
| `-v` | Shows lines that do not match | I want to remove noise |
| `-n` | Shows line numbers | I need to find the place later |
| `-r` | Searches a whole folder | I do not know which file it is in |
| `-l` | Shows only file names | I only need to know which files |
| `-c` | Counts matching lines | I only need the total |
| `-w` | Matches whole words only | I get too many partial matches |
| `-A 3` / `-B 3` | Also shows 3 lines after / before | I need the context |
