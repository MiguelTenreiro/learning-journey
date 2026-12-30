# Permissions and SSH Keys

[Back to index](../README.md)

## Contents

- [Permissions in one minute](#permissions-in-one-minute)
- [Working out the number](#working-out-the-number)
- [Reading ls -l](#reading-ls--l)
- [What an SSH key is](#what-an-ssh-key-is)
- [Copying files with scp](#copying-files-with-scp)
- [Logging in with a key](#logging-in-with-a-key)
- [Errors and what they mean](#errors-and-what-they-mean)

## Permissions in one minute

Every file answers one question: **who can do what?**

There are three kinds of people, always in this order:

1. **Owner**: me
2. **Group**: users who share a group with the file
3. **Others**: everyone else

A permission such as `640` has one number for each of them:

| Number | Who | Can do |
|---|---|---|
| `6` | Owner | Read and write |
| `4` | Group | Read |
| `0` | Others | Nothing |

## Working out the number

Add up what each person is allowed to do:

| Action | Value |
|---|---|
| Read | 4 |
| Write | 2 |
| Execute | 1 |
| Nothing | 0 |

Example: I want to read and write a file, and nobody else should touch it.

- Me: 4 + 2 = **6**
- Group: **0**
- Others: **0**

```bash
chmod 600 private.txt
```

Three numbers cover most situations:

| Number | Use it for | Meaning |
|---|---|---|
| `600` | Private files and keys | Only I can read and write |
| `644` | Normal files | I can edit, everyone else can read |
| `755` | Programs and scripts | I can edit, everyone else can read and run |

## Reading ls -l

```bash
ls -l private.txt
```

```
-rw-------  1 maria maria  120 Jan 10 09:00 private.txt
```

Skip the first character (`-` is a file, `d` is a folder) and split the rest into groups of three:

| Owner | Group | Others |
|---|---|---|
| `rw-` | `---` | `---` |
| 4 + 2 = 6 | 0 | 0 |

So `-rw-------` is `600`.

## What an SSH key is

A key replaces the password when logging in to another computer. It comes in two parts:

- **Public key**: the lock. It sits on the server, and anyone can see it.
- **Private key**: the key to that lock. It stays with me, and nobody else should have it.

Anyone who can read my private key could log in as me. That is why SSH refuses to use a private key that other users can read.

**Never** share a private key, show it in a screenshot or upload it to GitHub.

## Copying files with scp

`scp` always works as **from**, then **to**:

```
scp <from> <to>
```

The remote side is written as `user@server:path`.

```bash
# Download: server to my computer (the dot means "this folder")
scp -P 2222 maria@example.com:report.txt .

# Upload: my computer to the server
scp -P 2222 report.txt maria@example.com:/tmp/
```

The port option is a capital `-P` in `scp`, but a small `-p` in `ssh`.

Before pressing Enter, look at the prompt. It shows which computer I am on, and `scp` should run on mine.

## Logging in with a key

```bash
chmod 600 mykey                              # 1. only I can read the key
ssh -i mykey maria@example.com -p 2222       # 2. log in with it
```

`-i` stands for *identity file*: the key to use.

A new file is often readable by other users, so run `chmod 600` every time I save a key.

To check that a key was copied completely, without showing it:

```bash
head -n 1 mykey    # should be the BEGIN line
tail -n 1 mykey    # should be the END line
```

## Errors and what they mean

| Message | Cause | Fix |
|---|---|---|
| `UNPROTECTED PRIVATE KEY FILE` | Other users can read the key | `chmod 600 mykey` |
| `invalid format` | The key was not copied completely | Copy it again, including the `BEGIN` and `END` lines |
| `Connection refused` | Nothing is accepting connections on that port | Check the port number |
| It asks for a password instead of using the key | The key was not given, or it was ignored | Add `-i mykey` and read any warning above the prompt |
| `Could not resolve hostname` | The server name is wrong or incomplete | Write the full address |
| `No such file or directory` | Wrong name or wrong folder | Check with `ls` |
| `Permission denied` | Wrong user, password or key | Check each one |
