## 1. Variables

 Named storage for strings (Bash has no native numeric type — everything is a string until arithmetic is applied).

**Declaration and assignment:**
```Bash
#!/usr/bin/env bash

name="alice"            # NO spaces around =
count=42
path="/var/log/nginx"
readonly MAX=100        # cannot be reassigned
declare -i n=5          # integer attribute (arithmetic on assignment)
declare -a arr=(a b c)  # indexed array
declare -A map=([k1]=v1 [k2]=v2)   # associative array (Bash 4+)
```

`name = "alice"` is **wrong** — Bash parses `name` as a command with args `=` and `"alice"`. Always `name="alice"`.

**Using variables:**
```Bash
echo "$name"            # ALWAYS quote: "$name"
echo "${name}"          # braces disambiguate: "${name}s" -> "alices"
echo "${#name}"         # length
echo "${name:0:3}"      # substring -> "ali"
echo "${name^^}"        # uppercase -> "ALICE"
echo "${name,,}"        # lowercase
echo "${name:-default}" # use default if unset/empty
echo "${name:=default}" # assign default if unset/empty
echo "${name:?error msg}" # error out if unset/empty
echo "${name#prefix}"   # strip shortest prefix match
echo "${name%suffix}"   # strip shortest suffix match
echo "${path##*/}"      # basename-style -> "nginx"
echo "${path%/*}"       # dirname-style  -> "/var/log"
```

**Arrays:**
```Bash
arr=(one two three)
echo "${arr[0]}"        # one
echo "${arr[@]}"        # all elements
echo "${#arr[@]}"       # count
arr+=(four)             # append
for x in "${arr[@]}"; do echo "$x"; done   # NOTE the quotes
```

**Environment vs. shell variables:**
```Bash
MYVAR=local              # shell variable — not inherited by child processes
export MYVAR             # now children see it
export MYVAR=value       # export + assign
env | grep MYVAR         # inspect environment
unset MYVAR              # remove
```
Config variables often live in `~/.bashrc`

---
## 2. Conditional Statements

Branching based on command exit status, string comparison, numeric comparison, or file tests.

`if`—**the structure:**
```Bash
if [[ condition ]]; then
  echo "yes"
elif [[ other ]]; then
  echo "maybe"
else
  echo "no"
fi
```

**The three test forms

| Form        | Notes                                                                        |
| ----------- | ---------------------------------------------------------------------------- |
| `[...]`     | POSIX `test`; needs spaces; use for `sh` compatibility                       |
| `[[ ... ]]` | Bash-only; safer (no word splitting/globbing), supports regex and `&&`/ \|\| |
| `(( ... ))` | Arithmetic evaluation; exit status 0 if result ≠ 0                           |
> **Prefer `[[ ]]` in Bash scripts.** Use `[ ]` only when targeting POSIX `sh`.

**String comparisons:**
```Bash
[[ "$a" == "$b" ]]      # equal
[[ "$a" != "$b" ]]      # not equal
[[ -z "$a" ]]           # empty
[[ -n "$a" ]]           # non-empty
[[ "$a" == prefix* ]]   # glob match
[[ "$a" =~ ^[0-9]+$ ]]  # regex match (Bash 3+)
```

---
## 3. Loops

Repeating commands over lists, ranges, files, lines, or until a condition changes.

**`for` — iterate over items:**
```Bash
for color in red green blue; do
  echo "$color"
done

for f in *.txt; do            # glob expansion
  echo "processing $f"
done

for i in {1..10}; do          # brace expansion (Bash)
  echo "$i"
done

for ((i=0; i<10; i++)); do    # C-style
  echo "$i"
done

for arg in "$@"; do           # script arguments — QUOTE
  echo "arg: $arg"
done
```

**`while` — loop while condition true:**
```Bash
while [[ $n -lt 5 ]]; do
  echo "$n"
  ((n++))
done

# Read a file line by line — the canonical form
while IFS= read -r line; do
  echo "$line"
done < file.txt
```
`IFS= read -r` preserves leading/trailing whitespace and backslashes — use it unless you have a reason not to.

**Loop control:**
```Bash
break          # exit the innermost loop
break 2        # exit two levels
continue       # next iteration
```

---
## 4. Functions

Named, reusable blocks of code with their own positional parameters and return status.

**Definition and calling:**
```Bash
greet() {
  local name="$1"          # LOCAL is important
  echo "Hello, $name"
}

greet "alice"              # call with args — no parentheses
```
Both `name() { ... }` and `function name { ... }` work; the former is portable.

---
## 5. Script Execution

How a script is started, interpreted, passed arguments, and controlled — and how it interacts with the shell environment.

**The shebang - first line, always:**
```Bash
#!/usr/bin/env bash      # portable: finds bash in PATH
#!/bin/bash              # hard-coded path (fine on most systems)
#!/bin/sh                # POSIX mode — no bashisms
#!/usr/bin/env python3   # other interpreters work too
```
Without a shebang, the kernel may run the script under `/bin/sh` or refuse it, and `env` finds the interpreter even if it's not in `/usr/bin`.

**Making it executable and running:**
```Bash
chmod +x script.sh
./script.sh              # run via shebang
bash script.sh           # explicit interpreter (ignores shebang, no +x needed)
sh script.sh             # POSIX mode — bashisms may fail
source script.sh         # run in current shell (env changes persist)
```
`./script.sh` needs execute permission and the shebang; `bash script.sh` just needs read permission.

**Exit codes — control the caller:**
```Bash
exit 0       # success
exit 1       # generic failure
exit 2       # usage error (convention)
```

---
## Quick Reference

```Bash
# Skeleton
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

# Variables
name="alice"; echo "${name:-default}"; ((n++)); arr=(a b c)
readonly X=1; export VAR=val

# Conditionals
if [[ -f "$f" && "$a" == "$b" ]]; then ...; fi
if (( n > 10 )); then ...; fi
[[ "$s" =~ ^[0-9]+$ ]] && echo numeric
case "$1" in start) ...;; stop) ...;; *) ...;; esac

# Loops
for f in *.txt; do ...; done
for ((i=0;i<5;i++)); do ...; done
while IFS= read -r line; do ...; done < file
while ...; do ...; done < <(cmd)     # avoid subshell loss

# Functions
f() { local x="$1"; echo "$x"; return 0; }
val=$(f arg); [[ $? -eq 0 ]] && echo ok

# Execution
chmod +x s.sh; ./s.sh -v -o out file
bash -n s.sh        # syntax check
bash -x s.sh        # trace
shellcheck s.sh     # lint
trap 'rm -f "$tmp"' EXIT
exit 0
```




