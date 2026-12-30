# OverTheWire: Bandit

[Bandit](https://overthewire.org/wargames/bandit/) teaches the Linux terminal through small challenges.
This log lists the skills I practised. It leaves out passwords and solutions, so it does not spoil the game.

| Levels | Skills practised | Commands |
|---|---|---|
| 0 to 2 | Connecting over SSH, reading files, unusual file names | `ssh`, `ls`, `cat` |
| 3 to 4 | Hidden files, identifying file types, wildcards | `ls -a`, `cd`, `file` |
| 5 to 6 | Searching by size, owner and permissions, hiding errors | `find` |
| 7 to 8 | Filtering and sorting text, combining commands | `grep`, `sort`, `uniq` |
| 9 to 10 | Extracting readable text from binary files, decoding Base64 | `strings`, `base64` |
| 11 to 12 | Substitution ciphers, hex dumps, nested compression | `tr`, `xxd`, `gunzip`, `bunzip2`, `tar`, `mktemp` |
| 13 | Copying files over SSH, private keys, file permissions | `scp`, `chmod`, `ssh -i` |
| 14 | Sending text to a network port | `nc` |
| 15 | Sending text over an encrypted connection | `ncat --ssl`, `openssl s_client` |
| 16 | Scanning ports, identifying services, saving a private key correctly | `nmap`, `ncat --ssl`, `chmod`, `ssh -i` |
| 17 | Comparing two files | `diff` |
| 18 | Running a single command over SSH, how `.bashrc` works | `ssh` |
| 19 | Programs that run with their owner's permissions (`setuid`) | `ls -l`, `whoami` |
| 20 | Listening for a connection, client and server roles | `nc -l` |
| 21 | Scheduled tasks, reading a script, absolute paths | `cron`, `cat` |

The steps behind each skill are in [Linux techniques](../linux/techniques.md), [Permissions and SSH keys](../linux/permissions-and-ssh-keys.md) and [How connections work](../linux/how-connections-work.md).

## Notes

- In `find -size`, `c` means bytes and `b` means 512-byte blocks.
- `uniq` only compares neighbouring lines, so the input has to be sorted first.
- `2>/dev/null` hides error messages, which helps when searching the whole system.

## What I learned along the way

- **Level 13:** The hardest part was understanding how to use the SSH key to get to the next level. Once I knew how permissions work, everything became clearer and easier.
- **Level 14:** This level was quite simple. I learned that overthinking does not always help: take a break, get some air and come back with a simpler approach.
