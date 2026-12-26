# OverTheWire: Bandit — Linux commands I learned

Concepts and commands I practised while playing the [Bandit](https://overthewire.org/wargames/bandit/) wargame, a beginner Linux command-line challenge played over SSH.

**Progress:** Level 0 → 18 (started Dec 2026)

> OverTheWire asks players not to post passwords, spoilers or solution write-ups. These notes are grouped by **topic**, not by level, and don't say which command solves which level. My level-by-level notes stay private.
> คำแนะนำของ OverTheWire: ห้ามโพสต์รหัสผ่าน สปอยล์ หรือ write-up เฉลย โน้ตนี้จึงจัดตาม **หัวข้อ** ไม่ใช่ตามด่าน

## Connecting with SSH
```bash
ssh <user>@<host> -p <port>
```
- `-p` connects on a custom port instead of SSH's default port 22.
- On first connect, SSH asks to trust the server's key fingerprint and stores it in `~/.ssh/known_hosts`. If that fingerprint ever changes unexpectedly, stop: it may be a man-in-the-middle attack.

## Exploring a system
- `ls` lists files; `ls -la` also shows **hidden files** (names starting with `.`) and details.
- `cd DIR` enters a folder, `cd ..` goes up, `pwd` shows where you are.
- `cat FILE` prints a file. `man CMD` opens a command's manual (`q` to quit).

## Awkward file names
| Problem | Why it breaks | Fix |
|---|---|---|
| Name is just `-` | Many commands read `-` as "standard input" | Give a path: `./-` |
| Name starts with `-` or `--` | Parsed as an option | `./name` or `cmd -- name` (`--` = end of options) |
| Name has spaces | The shell splits arguments on spaces | Quote it: `"my file"`, or press Tab to auto-complete |

## Reading permissions (`ls -l`)
```
-rw-r-----  1  alice  staff  33  notes.txt
```
| Field | Meaning |
|---|---|
| `-` | Regular file (`d` = directory) |
| `rw-` | Owner (`alice`) can read and write |
| `r--` | Group (`staff`) can read |
| `---` | Everyone else has no access |
| `33` | Size in bytes |

## Identifying files by content
- `file FILE` inspects the **contents** (not the extension) and reports the type, e.g. `ASCII text` vs `data`.
- `file ./*` checks every file in a folder at once.

## Finding files with `find`
| Option | Meaning |
|---|---|
| `find DIR` | Search `DIR` and all sub-folders (`.` = current folder, `/` = whole system) |
| `-type f` / `-type d` | Files only / directories only |
| `-size Nc` | Exactly N bytes (`c` = bytes; plain `N` means 512-byte blocks) |
| `-user U` / `-group G` | Owned by user U / group G |
| `! -executable` | NOT executable (`!` negates the next test) |

## Hiding error messages
- Every program has **stdout** (stream 1) and **stderr** (stream 2).
- `2>/dev/null` sends errors to `/dev/null`, which throws them away — handy when a search prints hundreds of `Permission denied` lines.

## Searching text with `grep`
- `grep PATTERN FILE` prints only matching lines.
- Useful options: `-i` ignore case, `-n` line numbers, `-r` search folders recursively, `-v` invert (non-matching lines).

## Sorting and de-duplicating lines
- `sort FILE` sorts lines alphabetically (`-n` numeric, `-r` reverse).
- `uniq` only compares **neighbouring** lines, so it is almost always used after `sort`.
- `uniq -c` counts repeats, `-d` shows only repeated lines, `-u` shows only lines that appear once.
- Note: `uniq A B` reads file A and **writes to file B** — to chain commands, use a pipe instead.
- Log-analysis classic: `sort | uniq -c | sort -nr` shows the most frequent lines first (e.g. IPs hitting a server).

## Reading text inside binary files
- `cat` on a binary file prints unreadable garbage. Check first with `file FILE`.
- `strings FILE` extracts only the human-readable text (4+ printable characters in a row; `-n N` changes the minimum).
- Combine with `grep` to filter: `strings FILE | grep PATTERN`.
- Security use: a quick first look at malware or unknown programs — URLs, IPs, hard-coded passwords and messages often show up without running the file.

## Base64: encoding is not encryption
- Base64 text uses only `A–Z a–z 0–9 + /`, has no spaces and often ends with `=` or `==` (padding).
- `base64 FILE` encodes, `base64 -d FILE` decodes. Example: `echo "hello" | base64` → `aGVsbG8K`.
- **Encoding** (base64) needs no key and anyone can reverse it. **Encryption** (AES) needs a key. **Hashing** (SHA-256) is one-way.
- Security use: a password "hidden" as base64 in a config file, cookie or source code is effectively leaked. HTTP Basic Auth is only base64, so it must run over HTTPS.

## Simple letter-shift ciphers (ROT13) and `tr`
- `tr 'SET1' 'SET2'` replaces each character in SET1 with the character in the same position of SET2. Example: `echo "abc" | tr 'a-z' 'b-za'` → `bcd` (shift by 1).
- ROT13 shifts every letter by 13. The alphabet has 26 letters, so applying ROT13 twice returns the original text.
- Spotting it: gibberish that keeps spaces and word lengths, like scrambled English, is a hint for a letter shift rather than base64.
- Security use: ROT13 and other Caesar ciphers have no key and give no protection. Malware and CTFs still use simple shifts or XOR to dodge naive keyword searches.

## Hexdumps and compressed archives
- A **hexdump** shows a file's bytes as hex numbers for humans (`offset | hex bytes | text`). `xxd FILE` makes one; `xxd -r` turns a hexdump back into the original file.
- `file` identifies data by its **magic bytes**, not its extension: gzip starts with `1f 8b`, bzip2 with `BZh`, tar has `ustar` at byte 257.
- Unpacking:
  - gzip → `gzip -d NAME.gz` (it refuses files without the `.gz` suffix, so rename first with `mv`)
  - bzip2 → `bzip2 -d FILE` (output gets `.out` if the name has no `.bz2`)
  - tar → `tar -xf FILE` (tar only bundles files; check the new names with `ls`)
- Workflow for nested archives: check with `file` → unpack with the matching tool → `ls` → repeat until `file` reports text.
- Work in a scratch folder: `cd $(mktemp -d)` creates a random, hard-to-guess directory in `/tmp`.
- Security use: attackers rename malware (`.jpg`, `.pdf`) and nest it inside archives to slip past scanners that only check the outer layer. In forensics, trust magic bytes, not extensions.

## SSH keys, `scp` and file permissions
- A password is something you *know*; an SSH key pair is something you *have*. The **public key** sits on the server, the **private key** stays with you, and whoever holds it can log in without a password.
- `ssh -i KEYFILE user@host -p PORT` logs in with a private key.
- `scp -P PORT user@host:FILE .` copies a file from a remote machine to the current folder. Note the capital `-P` for scp versus lowercase `-p` for ssh.
- SSH refuses a private key other users can read (`UNPROTECTED PRIVATE KEY FILE!`). Fix it with `chmod 600 KEYFILE`.
- `chmod` numbers: each digit is owner / group / others, adding read 4 + write 2 + execute 1. `600` = secret file, `644` = normal file, `755` = program, `777` = everyone can do everything (a red flag).
- Always check the prompt (`user@host`) before typing: running a command on the wrong machine is a common mistake.
- Security use: a leaked private key is as bad as a leaked password and usually never expires. Readable keys such as `~/.ssh/id_rsa` on a compromised host are a classic route for **lateral movement**. Defenders keep keys at `600`, add a passphrase, prune `~/.ssh/authorized_keys` and never commit keys to git.

## Ports, localhost and netcat (`nc`)
- An IP address is the machine; a **port** is the "room number" where a program listens (SSH 22, DNS 53, HTTP 80, HTTPS 443).
- `localhost` (`127.0.0.1`) means "this machine". A service bound to localhost is only reachable from the machine itself.
- `nc HOST PORT` opens a raw TCP connection and sends whatever you type. You can also pipe text in: `echo "hello" | nc HOST PORT`.
- Security use: netcat is the "Swiss army knife" of networking: checking open ports, banner grabbing (reading a service's version), moving files and catching reverse shells.

## Encrypted connections: SSL/TLS with `openssl s_client`
- **SSL/TLS** encrypts a connection so people on the network path cannot read it. It is the "S" in HTTPS.
- `nc` sends plain text, so it cannot talk to a service that only accepts TLS. `openssl s_client -connect HOST:PORT` works like an encrypted `nc`: it does the TLS handshake first, then sends what you type.
- The long output at the start (`CONNECTED`, `Certificate chain`, `SSL handshake`) is the handshake and the server's **certificate** (its digital ID card), not an error.
- In interactive mode, a line starting with `K`, `Q` or `R` is read as an openssl command (key update, quit, renegotiate) instead of being sent. Add `-quiet` to turn that off.
- Security use: plain-text protocols (Telnet, HTTP, raw `nc`) leak passwords to anyone who can sniff the traffic. Pentesters also use `openssl s_client` to check a server's certificate (issuer, expiry, hostname) and which TLS versions it accepts.

## Port scanning and service detection with `nmap`
- `nmap -p START-END HOST` checks a range of ports and reports each as open or closed. `closed (conn-refused)` means nothing is listening there.
- A plain scan only guesses the service name from the port number (`unknown` for unusual ports). `-sV` actually talks to each port and identifies the service from its reply (e.g. `echo`, `ssl/echo`, `ssh`).
- List ports with commas and no spaces: `-p 22,80,443`. Options come before the target: `nmap -sV -p 22,80 HOST`.
- When nmap can't name a service, read its **fingerprint**: it contains the raw replies the service sent (`\x20` = a space). A human-readable reply often tells you exactly what the service is. Reading a service's reply this way is called **banner grabbing**.
- `CN=SnakeOil` with `self-signed certificate` means the server signed its own TLS certificate. It still encrypts, but no trusted authority vouches for it.
- Security use: every pentest starts with recon in this order: port scan → service detection → banner grabbing → exploit. Defenders scan their own servers the same way to find services nobody knew were exposed, and flag self-signed certificates because users can't tell a real server from a man-in-the-middle.

## Comparing files with `diff`
- `diff OLD NEW` prints only the lines that differ. `<` marks a line from the first file, `>` a line from the second.
- Put the old file first so the output reads "changed from → to". A header like `42c42` means line 42 was **c**hanged (`a` = added, `d` = deleted).
- Press **Tab** to auto-complete file names instead of typing them: one missing letter gives `No such file or directory`.
- Security use: defenders compare configs, `/etc/passwd` or web pages against a known-good copy to spot tampering. File-integrity monitoring (AIDE, Tripwire, Wazuh) automates this with hashes, and `git diff` uses the same idea.

## Pipes
- `CMD1 | CMD2` sends the output of CMD1 as the input of CMD2. Read left to right in the order things happen.

## Security takeaways
- Attackers hide tools and backdoors in dot-files and odd names like `...`, so always use `ls -la` when exploring a system.
- Reading file permissions is the foundation of privilege escalation: look for files you should not be able to read or write, but can.
- After gaining a shell, attackers use `find` to hunt for readable files owned by other users or groups (passwords, keys, configs), and `grep` to search logs and configs for secrets.
- Encoding (base64) and simple ciphers (ROT13) are not protection: a secret stored that way should be treated as leaked.
- Identify files by magic bytes, never by extension.
- Protect private keys like passwords: `chmod 600`, a passphrase, and never in a git repository.
- Use encrypted protocols (TLS, SSH) for anything secret: plain-text traffic can be read by anyone on the path.
- Recon comes first: scan ports, identify services and read their banners before attacking anything.

## Command cheat sheet
| Command | Purpose |
|---|---|
| `ssh user@host -p PORT` | Log in to a remote machine |
| `ls -la` | List all files, including hidden ones, with details |
| `cat FILE` | Print file contents |
| `cd DIR` / `cd ..` | Enter a directory / go up one level |
| `./NAME` | Refer to a file in the current directory |
| `"..."` | Keep a name containing spaces together |
| `--` | End of command options |
| `man CMD` | Open a command's manual (`q` to quit) |
| `Ctrl + C` | Cancel a running command |
| `file FILE` | Identify the type of data in a file |
| `find DIR -type f -size Nc` | Find files by type and size in bytes |
| `find / -user U -group G` | Find files by owner and group |
| `2>/dev/null` | Discard error messages |
| `grep PATTERN FILE` | Print lines matching a pattern |
| `CMD1 \| CMD2` | Send output of CMD1 into CMD2 |
| `sort FILE \| uniq -c` | Count how often each line appears |
| `strings FILE` | Extract readable text from a binary file |
| `base64 -d FILE` | Decode base64 text |
| `tr 'SET1' 'SET2'` | Replace characters one-to-one |
| `cd $(mktemp -d)` | Create and enter a random scratch folder in /tmp |
| `xxd FILE` / `xxd -r FILE > OUT` | Show a file as hex / reverse a hexdump |
| `mv OLD NEW` | Rename or move a file |
| `gzip -d FILE.gz` / `bzip2 -d FILE` / `tar -xf FILE` | Unpack gzip / bzip2 / tar |
| `chmod 600 FILE` | Owner read/write only |
| `ssh -i KEY user@host -p PORT` | Log in with a private key |
| `scp -P PORT user@host:FILE .` | Copy a file from a remote host |
| `nc HOST PORT` | Open a raw TCP connection to a port |
| `openssl s_client -connect HOST:PORT` | Open an SSL/TLS-encrypted connection |
| `nmap -p START-END HOST` | Scan a range of ports |
| `nmap -sV -p P1,P2 HOST` | Identify the service on each port |
| `diff OLD NEW` | Show lines that differ between two files |
