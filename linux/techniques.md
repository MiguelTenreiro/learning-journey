# Linux Techniques

[Back to index](../README.md)

Step-by-step reminders for things I practised in the terminal. The examples use made-up files.
For a list of single commands, see the [cheat sheet](cheat-sheet.md).

## Contents

- [Open files with awkward names](#open-files-with-awkward-names)
- [Find out what a file really is](#find-out-what-a-file-really-is)
- [Find a file by its properties](#find-a-file-by-its-properties)
- [Find a line in a large file](#find-a-line-in-a-large-file)
- [Find the line that is not repeated](#find-the-line-that-is-not-repeated)
- [Pull readable text out of a binary file](#pull-readable-text-out-of-a-binary-file)
- [Decode Base64](#decode-base64)
- [Decode ROT13](#decode-rot13)
- [Turn a hex dump back into a file](#turn-a-hex-dump-back-into-a-file)
- [Unpack a file compressed several times](#unpack-a-file-compressed-several-times)
- [Talk to a network port](#talk-to-a-network-port)
- [Talk to an encrypted port](#talk-to-an-encrypted-port)
- [Find open ports](#find-open-ports)

## Open files with awkward names

A leading dash looks like an option, and spaces split the name into pieces.

```bash
cat ./-notes.txt          # starts with a dash
cat "my notes.txt"        # contains spaces
cat "./--my notes.txt"    # both
ls -a                     # shows hidden files (names starting with a dot)
```

## Find out what a file really is

Linux does not rely on the extension. `file` looks at the content.

```bash
file ./*
```

| Result | Meaning |
|---|---|
| `ASCII text` | Readable, open it with `cat` |
| `data` | Binary, unknown format |
| `gzip compressed data` | Compressed, see [below](#unpack-a-file-compressed-several-times) |

## Find a file by its properties

Add one filter for each thing you know about the file.

```bash
find . -type f -size 500c ! -executable
find / -type f -user alice -group staff -size 500c 2>/dev/null
```

- `.` searches from the current folder, `/` searches the whole system
- `500c` means 500 bytes (`b` would mean 512-byte blocks)
- `!` reverses the next filter
- `2>/dev/null` hides "Permission denied" errors

## Find a line in a large file

```bash
grep "invoice" records.txt
grep -i "invoice" records.txt    # ignores upper and lower case
```

If nothing is printed, there was no match. Check the spelling first.

## Find the line that is not repeated

```bash
sort names.txt | uniq -u
```

`uniq` only compares neighbouring lines, so `sort` has to come first.

## Pull readable text out of a binary file

```bash
strings program.bin | grep "version"
```

`strings` keeps only the readable parts, and `grep` filters them.

## Decode Base64

Base64 text uses letters, digits, `+` and `/`, and often ends in `=`.

```bash
echo "hello" | base64          # aGVsbG8K
echo "aGVsbG8K" | base64 -d    # hello
```

It is encoding, not encryption: no key is needed to reverse it.

## Decode ROT13

ROT13 moves every letter 13 places. The alphabet has 26 letters, so the same command encodes and decodes.

```bash
echo "hello" | tr 'A-Za-z' 'N-ZA-Mn-za-m'    # uryyb
echo "uryyb" | tr 'A-Za-z' 'N-ZA-Mn-za-m'    # hello
```

`tr` replaces each character in the first set with the one in the same position in the second set.

## Turn a hex dump back into a file

A hex dump shows the bytes of a file as text. `xxd` works in both directions.

```bash
xxd photo.jpg > dump.txt       # file to hex dump
xxd -r dump.txt > photo.jpg    # hex dump to file
```

## Unpack a file compressed several times

Work in a temporary folder so the original stays untouched:

```bash
cd "$(mktemp -d)"
cp ~/mystery .
```

Then repeat: check the type, rename, unpack.

```bash
file mystery
```

| `file` says | What to run |
|---|---|
| `gzip compressed data` | `mv mystery mystery.gz && gunzip mystery.gz` |
| `bzip2 compressed data` | `mv mystery mystery.bz2 && bunzip2 mystery.bz2` |
| `POSIX tar archive` | `tar -xvf mystery` (the extracted file has its own name) |
| `ASCII text` | Finished: `cat mystery` |

`gunzip` and `bunzip2` need the right extension, which is why the file is renamed first.

## Talk to a network port

A port is like a numbered door on a computer, and a program can be listening behind each one.
`localhost` means "the computer I am on right now".

```bash
nc localhost 1234                      # connect, then type a message and press Enter
cat message.txt | nc localhost 1234    # send the contents of a file
```

- After connecting, nothing may appear. The program is waiting for input.
- Do not press the arrow keys inside `nc`. They are sent as symbols such as `^[[A` and spoil the message.
- `Ctrl+C` closes the connection.

## Talk to an encrypted port

`nc` sends everything as plain text. If the port expects SSL/TLS (the encryption behind `https`), use a tool that supports it.

```bash
cat message.txt | ncat --ssl localhost 1234
```

`openssl` does the same job and can also show the certificate:

```bash
openssl s_client -connect localhost:1234           # shows certificate details first
openssl s_client -connect localhost:1234 -quiet    # hides most of them
```

The long text about certificates is normal, not an error. Wait for it to stop before typing.

## Find open ports

`nmap` checks which ports on a computer are open and what is running behind them.

**Only scan computers I own or have permission to test.**

```bash
nmap -p 1000-2000 localhost         # 1. which ports in this range are open?
nmap -sV -p 1100,1500 localhost     # 2. what is running on those ports?
```

Scan the whole range first, because it is fast. Then use `-sV` only on the open ports, because it is slower.

| Result | Meaning |
|---|---|
| `open` | A program is listening |
| `closed` | Nothing is listening |
| `filtered` | Something, such as a firewall, is blocking the check |
| `unknown` | The port is open, but `nmap` does not know the service |
| `ssl/...` | The service uses encryption |
| `echo` | The service only repeats what it receives |
