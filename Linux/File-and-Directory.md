# Linux — Files & Directories

Reading, searching, and fingerprinting files. Core enumeration skills: before you attack or
defend a box, you look at what is on it.

### ls
```text
ls -al <dir>
ls -alR <dir>
```
**What it does:** lists files, including hidden dotfiles (`-a`) and recursively (`-R`).
**Security use:** dotfiles (`.bash_history`, `.ssh/`, cron artefacts) often hold the
interesting evidence of what a user or attacker has done.

### pwd
```text
pwd
```
**What it does:** prints the current working directory.
**Security use:** know where you are before running relative-path commands.

### file
```text
file <file>
```
**What it does:** identifies a file's type by content, not extension.
**Security use:** spot mislabelled payloads (a "`.jpg`" that is really an ELF/script).

### stat
```text
stat <file>
```
**What it does:** detailed metadata — permissions, owner, and access/modify/change times.
**Security use:** timeline analysis; detect recently altered or planted files.

### grep
```text
grep -r "<pattern>" <dir>
```
**What it does:** searches file contents for a pattern (recursively with `-r`).
**Security use:** hunt for hardcoded creds, IOCs, suspicious strings in logs or source.

### find
```text
find <dir> -type f -name "<pattern>"
```
**What it does:** locates files by name, type, time, permission, etc.
**Security use:** find SUID binaries, world-writable files, recently modified files (persistence hunting).

### head / tail / more
```text
tail -f <file>
```
**What it does:** shows the start/end of a file; `-f` follows new lines live.
**Security use:** watch a log in real time during an attack or investigation.

### strings
```text
strings <file>
```
**What it does:** prints human-readable text embedded in a binary.
**Security use:** quick, safe triage of an unknown executable without running it.

### od
```text
od -A x -t x1z -v <file>
```
**What it does:** dumps a file in hex with an ASCII column.
**Security use:** inspect binary/malformed files and file headers (magic bytes).

### wc
```text
wc <file>
```
**What it does:** counts lines, words, characters.
**Security use:** size up log volume or wordlists quickly.

### touch
```text
touch <file>
```
**What it does:** creates an empty file or updates its timestamps.
**Security use:** attackers use it for **timestomping** (faking modify times); defenders watch for it.

## Static analysis of unknown binaries
Assess an executable's capability **from its imported symbols, without running it**.

### nm -D
```text
nm -D <file>
```
**What it does:** lists dynamic (imported) symbols.
**Security use:** no functional imports → likely a do-nothing/stub program; imports like
`ofstream`, `getcwd`, `opendir` reveal it writes files / reads directories.

### objdump -T
```text
objdump -T <file>
```
**What it does:** dumps the dynamic symbol table (another view of imports).
**Security use:** cross-check `nm -D`; infer file, directory, and network behaviour before executing.
