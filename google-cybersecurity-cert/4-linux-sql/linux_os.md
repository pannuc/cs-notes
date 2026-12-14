# Course 4 — Tools of the Trade: Linux and SQL

## Module 2: The Linux Operating System

---

### Overview
Module 1 covered operating systems in general; this module zooms in on **Linux**, the OS security professionals use most. It covers how Linux is built (its **architecture**), the different versions of it (**distributions**), how software gets installed (**package managers**), and the **shell**, where most hands-on work happens, along with how input and output move through it.

---

### What Is Linux?
**Linux** is an open-source operating system. Two efforts came together to create it:
- **The GNU project** — started by Richard Stallman in 1983 to build a free, Unix-like operating system.
- **The Linux kernel** — created by Linus Torvalds in 1991.

GNU's tools combined with Torvalds' kernel made a complete, free OS, which is why it's sometimes called **GNU/Linux**. Because the source code is open, anyone can inspect, modify, and build on it, and a huge community has done exactly that.

**Why security professionals use Linux:**
- **Open source** — the code can be inspected and customized, so you can see exactly what the system is doing.
- **Built for security tools** — many important security tools are made for Linux first, and some distributions ship with them preinstalled.
- **It's what you'll be defending** — Linux runs a large share of the world's servers and cloud infrastructure.
- **The command line** — the CLI (Module 1) is central to Linux, which makes searching logs and automating repetitive work fast.

---

### Linux Architecture
Linux is organized in layers, from the person at the keyboard down to the physical machine. It's the same **user → application → OS → hardware** chain from Module 1, with the OS broken into its parts. Requests travel down the stack, and results travel back up.

| Layer | Role |
|-------|------|
| **User** | The person interacting with the computer, who starts and manages tasks. Linux is **multi-user**: several users can share the same system's resources at the same time. |
| **Applications** | Programs that perform specific tasks. Some come preinstalled; others you add with a package manager. |
| **Shell** | The **command-line interpreter**. It processes the commands you enter, passes them to the OS, and sends the output back to you. |
| **Filesystem Hierarchy Standard (FHS)** | The component that **organizes data**. It defines where data is stored, so the OS knows where to find what it needs. |
| **Kernel** | The core of the OS. It **manages processes and memory**, allocates resources, and controls the hardware, routing commands from applications to it. |
| **Hardware** | The physical components of the computer. |

**Security notes:**
- Because Linux is multi-user, **user accounts and permissions** are central to Linux security. They decide who can touch what.
- The kernel controls everything, so a **kernel vulnerability** is especially serious: exploiting one can give an attacker full control of the system.

#### The Filesystem
The FHS is built from **directories**: files that organize where other files are stored. Directories are often called folders. The glossary calls them files because Linux treats nearly everything as a file, directories and devices included. Directories can hold files and other directories, forming a tree that starts at the **root**, written as a single `/`.

A **file path** is the location of a file or directory, written by tracing the tree down from the root:

```
/home/analyst/logs/access.log
```

Each `/` steps one level deeper. Linux paths use forward slashes; Windows uses backslashes (`C:\Users\analyst\...`).

#### Hardware

| Category | What it is | Examples |
|----------|------------|----------|
| **Peripheral devices** | Hardware attached to and controlled by the computer system. Not needed to run it; can be added or removed freely. | Monitors, printers, keyboards, mice |
| **Internal hardware** | The components required to run the computer: the main circuit board (**motherboard**) and everything attached to it. | CPU, RAM, hard drive |

The internal components:
- **CPU (central processing unit)** — the computer's main processor, which performs general computing tasks.
- **RAM** — short-term memory (Module 1).
- **Hard drive** — long-term memory; data stays when the computer powers off.

**Security note:** peripherals are an attack vector too. A malicious USB device can pose as a keyboard and type commands the instant it's plugged in.

---

### Linux Distributions
Because Linux is open source, anyone can build on it, so there are many versions called **distributions** (distros). Think of the kernel as an engine: each distro is a different vehicle built around it, packaging the kernel with its own selection of tools, applications, a package manager, and often a GUI.

Many distros are **derived** from a parent distro and inherit its core components, including its package manager:
- **Debian** → Ubuntu, Kali Linux, Parrot
- **Red Hat** → CentOS

| Distro | Based on | Cost | Known for |
|--------|----------|------|-----------|
| **Kali Linux** | Debian | Free, open source | The security industry standard; ships with pen testing and digital forensics tools; maintained by OffSec |
| **Parrot** | Debian | Free, open source | A security distro like Kali, with pen testing and forensics tools and a user-friendly GUI |
| **Ubuntu** | Debian | Free, open source | User-friendly with both a CLI and GUI; widely used in security and other industries; huge community |
| **Red Hat Enterprise Linux (RHEL)** | — (parent) | Subscription | Built for enterprise use, with a dedicated support team |
| **CentOS** | Red Hat | Free, open source | Built from Red Hat's published source code for a similar platform, with community support instead of paid support |

**Update on CentOS:** the course describes CentOS as Red Hat's free counterpart, and that's how it worked for years, but **CentOS Linux has reached end of life**. Its last version, CentOS 7, stopped receiving updates on June 30, 2024. The project continues as **CentOS Stream**, a preview of upcoming Red Hat releases, and **Rocky Linux** and **AlmaLinux** took over as free Red Hat-compatible replacements. Servers still running CentOS Linux are now **legacy systems** (Module 1): every newly discovered vulnerability stays unpatched.

#### Kali Linux
**Kali Linux** is an open-source, Debian-based distro and the most widely used in the security industry. It comes preloaded with tools for **penetration testing** (simulated attacks that find vulnerabilities; Course 3, Module 4) and **digital forensics** (collecting and analyzing data to determine what happened after an attack):

| Tool | Category | What it does |
|------|----------|--------------|
| **Metasploit** | Pen testing | Finds and exploits vulnerabilities on machines |
| **Burp Suite** | Pen testing | Tests web applications for weaknesses |
| **John the Ripper** | Pen testing | Cracks passwords |
| **tcpdump** | Digital forensics | Captures and analyzes network traffic from the command line (Course 3, Module 3) |
| **Wireshark** | Digital forensics | Analyzes network traffic through a GUI |
| **Autopsy** | Digital forensics | Analyzes data on hard drives and smartphones |

Kali is meant to run inside a **virtual machine** rather than as an everyday OS. Its tools can damage a system if misused, and a VM keeps that contained, with snapshots to roll back to a clean state (Module 1).

---

### Package Managers & Installing Software
A **package** is a piece of software that can be combined with other packages to form an application; some packages are big enough to be applications on their own. A package contains the files needed to install the software, including its **dependencies**: supplemental files the application needs in order to run.

A **package manager** is a tool that helps users install, manage, and remove packages or applications, and it keeps track of all those dependencies so you don't have to.

| | **Debian-based** (Ubuntu, Kali, Parrot) | **Red Hat-based** (RHEL, CentOS) |
|---|---|---|
| Package file format | `.deb` | `.rpm` |
| Package manager | `dpkg` | `rpm` (Red Hat Package Manager) |
| Package management tool | **APT** (Advanced Package Tool) | **YUM** (Yellowdog Updater Modified); replaced by **DNF** on newer versions |

**Package manager vs. package management tool:** the package managers (`dpkg`, `rpm`) install individual package files, but they won't go find missing dependencies for you. The package management tools (APT, YUM) work on top of them: they download packages from the distro's online **repositories**, resolve dependencies automatically, and are what you'll use day to day.

Not sure which family a system belongs to? `cat /etc/os-release` shows the distro.

#### Installing Software with APT

```bash
sudo apt update             # refresh the list of available packages and versions
sudo apt upgrade            # update everything already installed
sudo apt install suricata   # install a package and its dependencies
sudo apt remove suricata    # uninstall it
apt list --installed        # see what's installed
```

(Suricata is an open-source IDS; Course 3, Module 4.) **`sudo`** runs a command with administrator (root) privileges, which installing or removing software requires. On Red Hat-based systems the pattern is the same: `sudo yum install <package>` and `sudo yum remove <package>`.

**Security notes:**
- **Use the most recent version of a package when possible.** Newer versions carry the latest bug fixes and security patches. Running `sudo apt update && sudo apt upgrade` is the patch-update habit from Course 3 in practice.
- **Stick to the official repositories.** Packages there are cryptographically signed and verified; a random `.deb` or `.rpm` file from the internet can carry malware.

---

### The Shell
The **shell** is the command-line interpreter: the program that lets you communicate with the OS through the command line. You give it a **command** (an instruction telling the computer to do something), it passes the request to the OS, and it returns the result.

**Bash** (Bourne-Again Shell) is the default shell in most Linux distributions and is considered user-friendly. Other shells include:
- **C shell** (`csh`)
- **Z shell** (`zsh`)
- **Korn shell** (`ksh`)
- **Enhanced C shell** (`tcsh`)

All Linux shells use the common Linux commands but differ in other features, like scripting syntax and customization. One visible difference is the prompt: Bash and ksh use `$` to show where you type, while zsh uses `%`. A `#` prompt means you're working as **root**, with full control of the system, so one wrong command can do real damage.

Check your default shell with `echo $SHELL`. Heads-up for later: Kali has used zsh as its default shell since 2020. The basic commands work the same.

---

### Input and Output in the Shell
Every command involves the same three **standard streams**:

| Stream | What it is | Example | Stream number |
|--------|------------|---------|---------------|
| **Standard input** (stdin) | Information received by the OS via the command line | Typing `echo hello` | 0 |
| **Standard output** (stdout) | Information returned by the OS through the shell | `hello` | 1 |
| **Standard error** (stderr) | An error message returned by the OS through the shell | `bash: eco: command not found` | 2 |

Output and errors both appear on your screen by default, but they're separate streams. The numbers matter once you start redirecting output: `2>` sends only the errors somewhere else and leaves regular output alone.

#### echo
`echo` outputs a specified string of text. The text you give it is **string data**: an ordered sequence of characters.

```bash
echo hello              # hello
echo "hello world"      # hello world
```

Quotation marks keep a string together as one unit. Use them for anything with spaces or special characters.

#### expr
`expr` evaluates an expression, which makes it handy for quick math on the command line:

```bash
expr 3500 - 2000        # 1500
expr 32 \* 6            # 192
```

**Gotchas:**
- **Spaces matter.** `expr 3500-2000` doesn't calculate anything; it prints `3500-2000` back as a string.
- **Escape `*` as `\*`.** On its own, the shell treats `*` as a wildcard before `expr` ever sees it.
- **Whole numbers only.** `expr 7 / 2` returns `3`.

#### Other Basics
- **Linux is case-sensitive.** `echo` works, but `Echo` or `ECHO` returns `command not found`.
- **`clear`** wipes the terminal window when it gets cluttered.
