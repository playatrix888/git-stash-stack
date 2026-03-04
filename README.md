# git-stash-stack

Stack-based management for git stash. View, pop, apply, and drop stashes by index, name them for easy reference, and visualize your stash stack.

## Problem

Git's built-in `git stash` commands are powerful but cumbersome:
- Referencing stashes by `stash@{3}` is error-prone
- No easy way to remember what each stash contains
- Managing multiple stashes requires mental index tracking

## Solution

`stash-stack` adds numbered indices and custom names to your git stashes, making them as easy to work with as a list.

## Features

- 🔢 **Numbered List** - View all stashes with simple 1, 2, 3... indices
- 🏷️ **Custom Names** - Name any stash for easy reference
- 📤 **Selective Pop** - Pop any stash by index (not just top)
- 🗑️ **Selective Drop** - Drop any stash by index
- 👁️ **View Diff** - Show what's in any stash
- 🔄 **Apply Without Remove** - Apply a stash without dropping it
- 🎨 **Color-Coded Output** - Easy-to-read terminal output

## Installation

### Option 1: System-wide (recommended)

```bash
# Clone or download the script
sudo cp stash-stack /usr/local/bin/
sudo chmod +x /usr/local/bin/stash-stack
```

### Option 2: Local PATH

```bash
# Add to your PATH
cp stash-stack ~/.local/bin/
chmod +x ~/.local/bin/stash-stack

# Make sure ~/.local/bin is in your PATH
export PATH="$HOME/.local/bin:$PATH"
```

### Option 3: Git Alias

Add to `~/.gitconfig`:

```ini
[alias]
    ss = "!f() { stash-stack \"$@\"; }; f"
```

Now use `git ss list` instead of `stash-stack list`.

## Usage

```bash
stash-stack <command> [args]
```

### Commands

| Command | Description |
|---------|-------------|
| `list` | List all stashes with indices and names |
| `name <index> <name>` | Name a stash for easy reference |
| `pop <index>` | Pop (remove and apply) a specific stash |
| `drop <index>` | Drop a specific stash |
| `show <index>` | Show the diff of a specific stash |
| `apply <index>` | Apply a stash without removing it |
| `help` | Show help message |

## Examples

### List all stashes

```bash
$ stash-stack list

Stash Stack (3 entries)

   1. stash@{0}: WIP on main: feature/new-auth
   2. stash@{1}: [hotfix login] WIP on main: hotfix/critical
   3. stash@{2}: [api refactor] WIP on main: refactor/api
```

### Name a stash

```bash
$ stash-stack name 2 "hotfix for login bug"
Named stash 2 as: hotfix for login bug
```

### Pop a specific stash

```bash
$ stash-stack pop 2
Popping stash 2 (stash@{1})
```

### Show what's in a stash

```bash
$ stash-stack show 1
Showing stash 1 (stash@{0})

diff --git a/src/auth.js b/src/auth.js
index 1234567..abcdefg 100644
--- a/src/auth.js
+++ b/src/auth.js
@@ -10,7 +10,7 @@
 function login(user, pass) {
-    return authenticate(user, pass);
+    return authenticate(user, pass, true);
 }
```

### Drop a stash

```bash
$ stash-stack drop 3
Dropping stash 3 (stash@{2})
```

### Apply without removing

```bash
$ stash-stack apply 1
Applying stash 1 (stash@{0})
```

## How It Works

- Indices start at 1 (top of stack, `stash@{0}`)
- Stash names are stored in `.git/stash-stack-names` in your repo
- When you pop or drop a stash, all indices shift automatically
- Names are preserved during index shifts

## Comparison with Git Stash

| Task | Git Stash | stash-stack |
|------|-----------|-------------|
| List stashes | `git stash list` | `stash-stack list` |
| Pop top stash | `git stash pop` | `stash-stack pop 1` |
| Pop 3rd stash | *(complex)* | `stash-stack pop 3` |
| Name a stash | *(impossible)* | `stash-stack name 1 "my work"` |
| View 2nd stash | `git stash show stash@{1}` | `stash-stack show 2` |

## Requirements

- Git (any version)
- Bash (any common version)

## License

MIT

## Author

Built by PLAYALEGION - Shipping 11 projects every day.
