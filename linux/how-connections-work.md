# How Connections Work

[Back to index](../README.md)

What happens behind `nmap`, `nc`, `ncat`, `openssl` and `ssh`.
For the commands themselves, see [Linux techniques](techniques.md#talk-to-a-network-port).

## Contents

- [Addresses and ports](#addresses-and-ports)
- [Opening a connection](#opening-a-connection)
- [nmap: knock on every door](#nmap-knock-on-every-door)
- [nc: walk in and talk](#nc-walk-in-and-talk)
- [ncat and openssl: talk in code](#ncat-and-openssl-talk-in-code)
- [ssh: walk in and work there](#ssh-walk-in-and-work-there)
- [Which tool to use](#which-tool-to-use)

## Addresses and ports

Think of a computer as a building:

- The **IP address** is the street address.
- The **ports** are numbered doors, from 1 to 65535.
- Behind an open door, a **program** is waiting to answer.

`localhost` means the building I am already in.

## Opening a connection

Most programs use TCP. The two computers greet each other in three steps, called the *three-way handshake*:

| Step | Who | Message | Meaning |
|---|---|---|---|
| 1 | Me | SYN | "Can I come in?" |
| 2 | Server | SYN-ACK | "Yes, I can hear you." |
| 3 | Me | ACK | "Good, let's talk." |

## nmap: knock on every door

`nmap` tries to start that greeting on each port and looks at the answer:

| Answer | Result |
|---|---|
| "Yes, come in" | `open` |
| "Nobody here" | `closed` |
| Silence | `filtered`, probably a firewall |

With `-sV` it goes further. It connects to the open ports, sends test messages and compares the replies with a list of known programs. That is why it takes longer.

## nc: walk in and talk

`nc` opens a connection and passes text in both directions. Everything travels as plain text, so anyone listening on the network can read it.

## ncat and openssl: talk in code

`ncat --ssl` and `openssl s_client` do the same job with encryption (TLS). Before any text is sent:

1. The server shows its **certificate**, which works like an ID card.
2. Both sides agree on a **secret key** for that conversation only.

After that, anyone listening sees only meaningless symbols. `https` protects websites in the same way.

## ssh: walk in and work there

`ssh` is also encrypted. Instead of only passing text, it opens a terminal on the other computer.

## Which tool to use

| I want to | Tool |
|---|---|
| Find out which ports are open | `nmap` |
| Send text to a port | `nc` |
| Send text to an encrypted port | `ncat --ssl` or `openssl s_client` |
| Work on another computer | `ssh` |
| Copy files to or from another computer | `scp` |
