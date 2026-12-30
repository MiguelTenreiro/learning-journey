# Linux Command Cheat Sheet

[Back to index](../README.md)

A simple reference of everyday Linux commands, written while learning on Kali Linux.
Most commands work on any distribution. The package commands (`apt`) are for Debian-based systems such as Kali, Ubuntu and Mint.

## Contents

- [Getting help](#getting-help)
- [Moving around](#moving-around)
- [Files and folders](#files-and-folders)
- [Reading files](#reading-files)
- [Tricky file names](#tricky-file-names)
- [Finding files](#finding-files)
- [Searching and processing text](#searching-and-processing-text)
- [Pipes and redirection](#pipes-and-redirection)
- [Permissions and users](#permissions-and-users)
- [Processes](#processes)
- [System information](#system-information)
- [Packages](#packages)
- [Networking](#networking)
- [SSH and file transfer](#ssh-and-file-transfer)
- [Archives and compression](#archives-and-compression)
- [Encoding and hashes](#encoding-and-hashes)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Commands to be careful with](#commands-to-be-careful-with)

## Getting help

| Command | What it does |
|---|---|
| `man ls` | Opens the manual for `ls` (press `q` to quit) |
| `ls --help` | Shows a short summary of the options |
| `whatis ls` | Describes a command in one line |
| `which python3` | Shows where a program is installed |
| `history` | Lists the commands you have used |

## Moving around

| Command | What it does |
|---|---|
| `pwd` | Shows the folder you are in |
| `ls` | Lists files and folders |
| `ls -a` | Also shows hidden files (names starting with `.`) |
| `ls -l` | Shows details: permissions, owner, size and date |
| `ls -laR` | Shows everything, including inside subfolders |
| `cd folder` | Enters a folder |
| `cd ..` | Goes up one folder |
| `cd ~` | Goes to your home folder |
| `cd -` | Goes back to the previous folder |

**Path shortcuts:** `/` is the root of the system, `~` is your home folder, `.` is the current folder and `..` is the folder above.

## Files and folders

| Command | What it does |
|---|---|
| `touch file.txt` | Creates an empty file |
| `mkdir folder` | Creates a folder |
| `mkdir -p a/b/c` | Creates nested folders in one go |
| `mktemp -d` | Creates a temporary folder and prints its path |
| `cp file.txt copy.txt` | Copies a file |
| `cp -r folder backup` | Copies a folder and its contents |
| `mv old.txt new.txt` | Renames a file |
| `mv file.txt folder/` | Moves a file |
| `rm file.txt` | Deletes a file (there is no recycle bin) |
| `rm -r folder` | Deletes a folder and its contents |
| `nano file.txt` | Opens a simple text editor (`Ctrl+O` saves, `Ctrl+X` exits) |

## Reading files

| Command | What it does |
|---|---|
| `cat file.txt` | Prints the whole file |
| `less file.txt` | Opens the file one page at a time (`q` to quit) |
| `head -n 20 file.txt` | Shows the first 20 lines |
| `tail -n 20 file.txt` | Shows the last 20 lines |
| `tail -f app.log` | Follows a file live as new lines are added |
| `file photo.jpg` | Tells you what type of file it is |
| `strings program` | Extracts readable text from a binary file |
| `wc -l file.txt` | Counts the lines |

## Tricky file names

| Problem | Solution |
|---|---|
| Name starts with a dash | `cat ./-notes.txt` |
| Name contains spaces | `cat "my notes.txt"` |
| Both at once | `cat "./-my notes.txt"` |
| Many similar names | `file ./photo*` (`*` matches anything) |

Tip: press `Tab` to complete file names automatically.

## Finding files

Pattern: `find WHERE FILTERS`

| Command | What it does |
|---|---|
| `find . -type f` | Lists all files from the current folder down |
| `find . -type d` | Lists only folders |
| `find . -name "*.txt"` | Finds by name |
| `find . -iname "*.txt"` | Finds by name, ignoring upper and lower case |
| `find . -size 500c` | Finds files of exactly 500 bytes |
| `find . -size +100M` | Finds files larger than 100 MB |
| `find . -type f -executable` | Finds files you can execute |
| `find . -type f ! -executable` | Finds files you cannot execute (`!` means "not") |
| `find / -user alice 2>/dev/null` | Finds files owned by `alice`, hiding errors |
| `find / -group staff 2>/dev/null` | Finds files that belong to the group `staff` |

**Size units:** `c` = bytes, `k` = KB, `M` = MB, `G` = GB. Careful: `b` means 512-byte blocks, not bytes.

## Searching and processing text

| Command | What it does |
|---|---|
| `grep "word" file.txt` | Shows the lines containing a word |
| `grep -i "word" file.txt` | Ignores upper and lower case |
| `grep -v "word" file.txt` | Shows the lines that do **not** contain the word |
| `grep -n "word" file.txt` | Shows line numbers |
| `grep -r "word" folder/` | Searches every file in a folder |
| `sort file.txt` | Sorts lines alphabetically |
| `sort -n file.txt` | Sorts lines by number |
| `sort file.txt \| uniq` | Removes repeated lines |
| `sort file.txt \| uniq -c` | Counts how often each line appears |
| `sort file.txt \| uniq -u` | Shows only the lines that are never repeated |
| `cut -d ":" -f 1 file.txt` | Shows the first column, using `:` as separator |
| `awk '{print $2}' file.txt` | Prints the second column |
| `sed 's/old/new/g' file.txt` | Prints the text with `old` replaced by `new` |
| `tr 'a-z' 'A-Z' < file.txt` | Converts text to upper case |
| `diff a.txt b.txt` | Shows the differences between two files |

`uniq` only detects repeated lines that are next to each other, so use `sort` first.

## Pipes and redirection

| Symbol | What it does | Example |
|---|---|---|
| `\|` | Sends the output of one command to the next | `ls \| wc -l` |
| `>` | Saves output to a file, **replacing** its contents | `ls > list.txt` |
| `>>` | Adds output to the end of a file | `date >> log.txt` |
| `<` | Uses a file as input | `sort < names.txt` |
| `2>/dev/null` | Hides error messages | `find / -name "x" 2>/dev/null` |
| `&&` | Runs the next command only if the first one worked | `mkdir a && cd a` |

## Permissions and users

| Command | What it does |
|---|---|
| `whoami` | Shows your username |
| `id` | Shows your user and groups |
| `sudo command` | Runs a command as administrator |
| `passwd` | Changes your password |
| `chmod +x script.sh` | Makes a file executable |
| `chmod 644 file.txt` | Owner can read and write, everyone else can only read |
| `chmod 600 key.txt` | Only the owner can read and write |
| `sudo chown alice file.txt` | Changes the owner |

**Reading permissions:** in `-rwxr-x---`, the first character is the type (`-` file, `d` folder). The rest are three groups of three: owner, group and others.

| Letter | Meaning | Number |
|---|---|---|
| `r` | Read | 4 |
| `w` | Write | 2 |
| `x` | Execute | 1 |

Add the numbers for each group: `rwx` = 7, `r-x` = 5, `---` = 0, so `-rwxr-x---` is `750`.

## Processes

| Command | What it does |
|---|---|
| `ps aux` | Lists all running processes |
| `top` | Shows processes live (`q` to quit) |
| `kill 1234` | Asks process number 1234 to stop |
| `kill -9 1234` | Forces it to stop (last resort) |
| `command &` | Runs a command in the background |
| `jobs` | Lists background jobs |
| `fg` | Brings a background job to the front |
| `systemctl status ssh` | Shows the state of a service |
| `sudo systemctl start ssh` | Starts a service |
| `sudo systemctl stop ssh` | Stops a service |

## System information

| Command | What it does |
|---|---|
| `uname -r` | Shows the kernel version |
| `cat /etc/os-release` | Shows the distribution and version |
| `df -h` | Shows free disk space |
| `du -sh folder` | Shows the size of a folder |
| `free -h` | Shows memory usage |
| `uptime` | Shows how long the system has been running |
| `lsusb` | Lists USB devices |
| `sudo reboot` | Restarts the computer |
| `sudo poweroff` | Shuts it down |

## Packages

| Command | What it does |
|---|---|
| `sudo apt update` | Refreshes the list of available packages |
| `sudo apt full-upgrade` | Updates the whole system |
| `sudo apt install name` | Installs a program |
| `sudo apt remove name` | Removes a program |
| `sudo apt autoremove` | Removes packages that are no longer needed |
| `sudo apt clean` | Deletes downloaded installation files |
| `apt search word` | Searches for a package |

## Networking

| Command | What it does |
|---|---|
| `ip a` | Shows your network interfaces and IP addresses |
| `ip route` | Shows your gateway |
| `ping -c 4 example.com` | Tests the connection with 4 packets |
| `ss -tuln` | Lists listening ports |
| `dig example.com` | Looks up a domain name |
| `curl https://example.com` | Prints the contents of a web page |
| `wget https://example.com/file.zip` | Downloads a file |
| `nc host 1234` | Opens a raw connection to a port |
| `ncat --ssl host 1234` | Opens an encrypted connection to a port |
| `nmap -p 1000-2000 host` | Shows which ports in a range are open (only with permission) |
| `nmap -sV -p 1100 host` | Tries to identify the service on a port |

## SSH and file transfer

| Command | What it does |
|---|---|
| `ssh user@host` | Connects to another computer |
| `ssh user@host -p 2220` | Connects using a specific port |
| `ssh -i key user@host` | Connects using a private key |
| `ssh-keygen -t ed25519` | Creates a key pair |
| `scp file.txt user@host:/tmp/` | Copies a file to another computer |
| `scp user@host:/tmp/file.txt .` | Copies a file from another computer |
| `exit` | Closes the connection |

`scp` uses a capital `-P` for the port: `scp -P 2220 file.txt user@host:/tmp/`.

## Archives and compression

| Command | What it does |
|---|---|
| `tar -czf backup.tar.gz folder` | Creates a compressed archive |
| `tar -xzf backup.tar.gz` | Extracts it |
| `tar -tf backup.tar.gz` | Lists the contents without extracting |
| `zip -r backup.zip folder` | Creates a zip file |
| `unzip backup.zip` | Extracts a zip file |
| `gzip file.txt` | Compresses a file, replacing the original |
| `gunzip file.txt.gz` | Decompresses it |
| `bzip2 file.txt` | Compresses with bzip2, replacing the original |
| `bunzip2 file.txt.bz2` | Decompresses it |

## Encoding and hashes

| Command | What it does |
|---|---|
| `base64 file.txt` | Encodes a file in Base64 |
| `base64 -d file.txt` | Decodes it |
| `xxd file.bin` | Shows a file in hexadecimal |
| `xxd -r dump.txt` | Turns a hex dump back into binary |
| `sha256sum file.iso` | Calculates a hash, to check that a download is intact |

Base64 is encoding, not encryption: anyone can reverse it.

## Keyboard shortcuts

| Shortcut | What it does |
|---|---|
| `Tab` | Completes commands and file names |
| `Up` / `Down` | Moves through previous commands |
| `Ctrl+R` | Searches your command history |
| `Ctrl+C` | Stops the running command |
| `Ctrl+D` | Ends input or closes the session |
| `Ctrl+L` | Clears the screen |
| `Ctrl+A` / `Ctrl+E` | Jumps to the start or end of the line |
| `Ctrl+Shift+C` / `Ctrl+Shift+V` | Copies or pastes in most terminals |

If the terminal starts showing strange symbols, type `reset` and press Enter.

## Commands to be careful with

- **`rm -r`** deletes permanently. Run `ls` on the same path first to check what will go.
- **`>`** replaces the contents of a file without asking. Use `>>` to add to it.
- **`sudo`** removes most safety limits. Never run a command with it that you do not understand.
- **`chmod 777`** lets every user change a file. There is almost always a better option.

## Practice

- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/): learn the terminal by solving small challenges
- [TryHackMe](https://tryhackme.com/): guided rooms for beginners

Only use security tools on systems you own or have permission to test.
