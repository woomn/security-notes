# OverTheWire: Bandit — Linux commands I learned

Concepts and commands I practised while playing the [Bandit](https://overthewire.org/wargames/bandit/) wargame, a beginner Linux command-line challenge played over SSH.

**Progress:** Level 0 → 8 (started Dec 2026)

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

## Security takeaways
- Attackers hide tools and backdoors in dot-files and odd names like `...`, so always use `ls -la` when exploring a system.
- Reading file permissions is the foundation of privilege escalation: look for files you should not be able to read or write, but can.
- After gaining a shell, attackers use `find` to hunt for readable files owned by other users or groups (passwords, keys, configs), and `grep` to search logs and configs for secrets.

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
