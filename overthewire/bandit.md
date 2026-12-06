# OverTheWire: Bandit

Notes from the [Bandit](https://overthewire.org/wargames/bandit/) wargame, a beginner Linux command-line challenge played over SSH.

**Progress:** Level 0 → 8 (started Dec 2026)

> Passwords are intentionally left out, as OverTheWire asks players not to publish them.

## Connecting
```bash
ssh bandit<N>@bandit.labs.overthewire.org -p 2220
```
- `-p 2220` connects on port 2220 instead of SSH's default port 22.
- On first connect, SSH asks to trust the server's key fingerprint and stores it in `~/.ssh/known_hosts`. If that fingerprint ever changes unexpectedly, stop: it may be a man-in-the-middle attack.

## Level 0 → 1: Reading a file
```bash
ls
cat readme
```
**Why:** `ls` lists the files in the current directory and `cat` prints a file's contents.

## Level 1 → 2: A file named `-`
```bash
cat ./-
```
**Why:** Many commands treat a lone `-` as "read from standard input", so `cat -` just waits for keyboard input. Prefixing `./` makes it an explicit path to the file in the current directory.

## Level 2 → 3: Spaces and leading dashes
```bash
cat ./"--spaces in this filename--"
```
**Why:** The shell splits arguments on spaces, so quotes keep the name together. The name also starts with `--`, which would be parsed as an option, so `./` is needed too.
**Alternatives:** `cat -- "--spaces in this filename--"` (`--` marks the end of options), or type part of the name and press Tab to auto-complete with escaped spaces.

## Level 3 → 4: Hidden files
```bash
cd inhere
ls -la
cat ...Hiding-From-You
```
**Why:** Names starting with `.` are hidden from a plain `ls`. `-a` shows all files and `-l` shows details.

Reading the permissions from `ls -l`:
```
-rw-r-----  1  bandit4  bandit3  33  ...Hiding-From-You
```
| Field | Meaning |
|---|---|
| `-` | Regular file (`d` = directory) |
| `rw-` | Owner (`bandit4`) can read and write |
| `r--` | Group (`bandit3`) can read, which is why we can open it |
| `---` | Everyone else has no access |
| `33` | Size in bytes (32-character password + newline) |

## Level 4 → 5: The only human-readable file
```bash
cd inhere
file ./*
cat ./-file07
```
**Why:** Most of the ten `-fileNN` files contain binary data. `file` inspects a file's contents (not its extension) and reports its type; only one is `ASCII text`. `./*` expands to every file in the folder, and `./` stops the leading `-` being read as an option.

## Level 5 → 6: Finding a file by its properties
```bash
find inhere -type f -size 1033c ! -executable
```
**Why:** `find` searches a folder and all sub-folders. `-type f` = regular files, `-size 1033c` = exactly 1033 bytes (`c` = bytes; `b` would mean 512-byte blocks), `! -executable` = not executable.
**Mistakes I made:** `-size c` without a number, and running `find inhere` while already inside `inhere` (use `.` for the current folder).

## Level 6 → 7: Searching the whole server
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```
**Why:** `/` is the root directory, so the search covers the whole system. `-user`/`-group` filter by owner and group. Searching as a low-privilege user produces many `Permission denied` errors; `2>/dev/null` sends stderr (stream 2) to `/dev/null`, which discards it. The file was hidden in `/var/lib/dpkg/info/`.

## Level 7 → 8: Finding a line in a large file
```bash
grep millionth data.txt
```
**Why:** `grep PATTERN FILE` prints only matching lines. Useful options: `-i` (ignore case), `-n` (line numbers), `-r` (recursive), `-v` (invert match).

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
