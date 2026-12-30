# Commands Explained

[Back to index](../README.md)

What each command does, why it works, and how to read the result.
Every example can be typed as it is. To practise without touching real files, start in an empty folder:

```bash
cd "$(mktemp -d)"
```

`mktemp -d` creates an empty temporary folder and prints its path. `$( )` runs that command first and hands its result to `cd`.

## Contents

- [How a command is built](#how-a-command-is-built)
- [Relative and absolute paths](#relative-and-absolute-paths)
- [Joining commands: |, > and 2>](#joining-commands---and-2)
- [cat: show a file](#cat-show-a-file)
- [file: what is this?](#file-what-is-this)
- [find: search for files](#find-search-for-files)
- [grep: search inside files](#grep-search-inside-files)
- [sort and uniq: handle repeated lines](#sort-and-uniq-handle-repeated-lines)
- [diff: compare two files](#diff-compare-two-files)
- [strings: read a binary file](#strings-read-a-binary-file)
- [base64: encode and decode](#base64-encode-and-decode)
- [tr: swap characters](#tr-swap-characters)
- [chmod: change who can use a file](#chmod-change-who-can-use-a-file)
- [setuid: borrow the owner's permissions](#setuid-borrow-the-owners-permissions)
- [ssh: use another computer](#ssh-use-another-computer)
- [nc: both sides of a connection](#nc-both-sides-of-a-connection)
- [cron: scheduled tasks](#cron-scheduled-tasks)
- [Reading a long command](#reading-a-long-command)

## How a command is built

```
ls    -l       folder
|     |        |
what  how      on what
```

- **Command**: what to do
- **Options**: how to do it. They start with `-` or `--`
- **Arguments**: what to do it on, usually a file or folder

## Relative and absolute paths

| Kind | Example | Where Linux looks |
|---|---|---|
| Relative | `notes.txt` | In the folder I am in |
| Absolute | `/home/maria/notes.txt` | Always the same place, wherever I am |

An absolute path starts with `/`. It is like giving the full address instead of saying "next door".
`No such file or directory` often means the name is right but I am in the wrong folder.

## Joining commands: |, > and 2>

A command normally prints its result on the screen. These symbols send it somewhere else:

| Symbol | Sends the result to |
|---|---|
| `\|` | Another command |
| `>` | A file, replacing what was there |
| `>>` | The end of a file |
| `2>` | Same as `>`, but only for error messages |

```bash
printf "pear\napple\n" > fruit.txt
```

`printf` writes text, and each `\n` starts a new line. `>` saves that text in `fruit.txt` instead of showing it.

`/dev/null` is a place where everything disappears, so `2>/dev/null` means "throw the errors away".

## cat: show a file

```bash
cat fruit.txt
```

```
pear
apple
```

`cat -` means "read from the keyboard". That is why a file called `-` has to be written as `./-`: the `./` says "in this folder", so `cat` knows it is a file.

## file: what is this?

`file` looks at the content and ignores the name. This matters because a name can be wrong or have no extension.

```bash
file fruit.txt
```

```
fruit.txt: ASCII text
```

## find: search for files

`find` walks through a folder and everything inside it. Each filter removes the files that do not match.

```bash
find . -type f -size 11c
```

- `.` starts in the current folder
- `-type f` keeps only files
- `-size 11c` keeps only files of exactly 11 bytes

```
./fruit.txt
```

The file has 11 bytes because every letter counts as one, and so does every new line: `pear` (4) + 1 + `apple` (5) + 1.

## grep: search inside files

`find` searches for files. `grep` searches for text inside them, and prints every line that contains it.

```bash
grep "app" fruit.txt
```

```
apple
```

It also filters the result of another command: `ls | grep "fruit"`.

## sort and uniq: handle repeated lines

`uniq` compares each line only with the one before it. Repeated lines must be next to each other, so `sort` goes first.

```bash
printf "cat\ndog\ncat\n" > pets.txt
sort pets.txt | uniq -c
```

```
      2 cat
      1 dog
```

- `uniq` shows each line once
- `uniq -c` also counts them
- `uniq -u` shows only the lines that are never repeated, here `dog`

## diff: compare two files

`diff` prints only what is different, which helps when two files are long and almost the same.

```bash
printf "apple\npear\ngrape\n" > before.txt
printf "apple\nbanana\ngrape\n" > after.txt
diff before.txt after.txt
```

```
2c2
< pear
---
> banana
```

- `2c2`: line 2 of the first file was **c**hanged into line 2 of the second. `a` would mean added and `d` deleted
- `<`: how it is in the **first** file
- `>`: how it is in the **second** file

The order matters: swapping the two names swaps the arrows. With `diff old new`, `<` is what was there before and `>` is what is there now.

## strings: read a binary file

Programs and images contain mostly bytes that are not text. `strings` prints only the parts that look like text, 4 or more characters in a row.

```bash
strings /bin/ls | head -n 5
```

`head -n 5` keeps the first 5 lines, because the full result is very long.

## base64: encode and decode

Base64 rewrites any data using only common characters, so it can travel safely as text.

```bash
echo "hello" | base64          # aGVsbG8K
echo "aGVsbG8K" | base64 -d    # hello
```

`-d` means *decode*. There is no key, so anyone can reverse it. It hides nothing.

## tr: swap characters

`tr` takes two lists and swaps each character in the first list for the one in the same position in the second.

```bash
echo "abc" | tr 'abc' 'xyz'    # xyz
echo "abc" | tr 'a-z' 'A-Z'    # ABC
```

ROT13 uses the same idea, moving every letter 13 places: `tr 'A-Za-z' 'N-ZA-Mn-za-m'`.

- First list: `A` to `Z`, then `a` to `z`
- Second list: starts at `N`, the 14th letter, runs to `Z`, and continues from `A` to `M`. Then the same in lower case

## chmod: change who can use a file

The three numbers are me, my group and everyone else. Read is 4, write is 2, execute is 1, and they are added together.

```bash
chmod 600 pets.txt
ls -l pets.txt
```

The line starts with `-rw-------`: I can read and write, and nobody else can do anything.
More in [Permissions and SSH keys](permissions-and-ssh-keys.md).

## setuid: borrow the owner's permissions

A program normally runs with **my** permissions. A program marked `setuid` runs with the permissions of the **file's owner**, no matter who starts it.

It is like asking an employee to fetch something from a room I am not allowed to enter.

```bash
ls -l /usr/bin/passwd
```

```
-rwsr-xr-x 1 root root ... /usr/bin/passwd
```

The `s` in place of the owner's `x` is the `setuid` mark. `passwd` usually needs it because passwords are stored in a file that only `root` can change, and I still have to be able to change mine.

`whoami` shows which user a command is running as, so it is a quick way to check whose permissions are being used.

**Why it matters for security:** if a `setuid` program allows more than it should, anyone who runs it gains the owner's powers. This command lists them on my own computer:

```bash
find / -type f -perm -4000 2>/dev/null
```

`4000` is the number for `setuid`, and the `-` before it means "at least this permission".

## ssh: use another computer

```bash
ssh -i mykey maria@example.com -p 2222
```

- `-i mykey`: the private key to use instead of a password
- `maria`: the user on the **other** computer
- `example.com`: which computer
- `-p 2222`: which door to knock on

With a command at the end, `ssh` runs only that command, shows the result here and leaves:

```bash
ssh maria@example.com "ls"
```

### Why the difference matters: .bashrc

`.bashrc` is a file with commands that run every time an interactive terminal opens. It usually sets colours and shortcuts, but it can contain anything, even `exit`, which would close the terminal at once.

| How I connect | What happens |
|---|---|
| `ssh maria@example.com` | Opens an interactive terminal, so `.bashrc` runs completely |
| `ssh maria@example.com "ls"` | Nobody is typing, so `.bashrc` usually stops at the start |

If a broken `.bashrc` locks me out, a single command can still get in and read or repair it.

## nc: both sides of a connection

Every connection has two sides:

- The **server** waits for someone to connect
- The **client** starts the connection

`nc` can be either one. To see it working, open two terminals on the same computer.

Terminal A waits (`-l` means *listen*, `-p` chooses the port):

```bash
nc -l -p 4000
```

Terminal B connects:

```bash
nc localhost 4000
```

Now anything typed in one appears in the other. `Ctrl+C` ends it.

- Start the listening side first. Otherwise there is nobody to answer, and the result is `Connection refused`.
- Use a port above 1023. The lower ones are normally reserved for `root`.
- `Address already in use` means another program has that port. Choose a different one on both sides.
- Some versions of `nc` want `nc -l 4000`, without `-p`.

The other side does not have to be `nc`. It can be any program that connects to that port.

## cron: scheduled tasks

`cron` runs commands by itself at set times. System tasks are listed in files inside `/etc/cron.d/`, one per line:

```
30 8 * * *  maria  /home/maria/backup.sh
```

| Part | Meaning |
|---|---|
| `30` | Minute |
| `8` | Hour |
| `* * *` | Day of the month, month, day of the week. `*` means "every" |
| `maria` | The user the task runs as |
| `/home/maria/backup.sh` | What it runs |

- `* * * * *` means every minute
- `@reboot` means "when the computer starts". It does not restart anything
- `&> /dev/null` at the end throws away everything the task would print

A file ending in `.sh` is normally a **script**: a text file with commands that run in order. I can read it with `cat`. The first line, `#!/bin/bash`, says which program should run it.

**Why it matters for security:** the task runs with that user's permissions. If it copies private information to a place everyone can read, such as a file in `/tmp` with permission `644`, the original protection no longer helps.

## Reading a long command

A long command is only several small ones. Split it at each `|` and read from left to right.

```bash
ssh maria@example.com "cat notes.txt" | sed -n '/START/,/STOP/p' > part.txt
```

| Piece | What it does |
|---|---|
| `ssh maria@example.com` | Connects to the other computer |
| `"cat notes.txt"` | Runs there and shows the file |
| `\|` | Passes the text to the next command, which runs on my computer |
| `sed -n '/START/,/STOP/p'` | Keeps only the lines from `START` to `STOP` |
| `> part.txt` | Saves the result in a file on my computer |

In the `sed` part, `-n` means "print nothing by default", `/START/,/STOP/` chooses the lines, and `p` prints them.

If I do not understand a long command, I can run the first piece alone, look at the result, and then add the next one.
