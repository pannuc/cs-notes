# Course 4 — Tools of the Trade: Linux and SQL

## Module 1: Introduction to Operating Systems

---

### Overview
Every attack and every defense eventually runs *on* an operating system, so an analyst has to understand how one works. This module covers what an OS is, the common ones you'll run into, how a computer boots, how the OS handles requests and resources, **virtualization**, and the two ways people interact with an OS: the **GUI** and the **CLI**.

---

### What Is an Operating System?
An **operating system (OS)** is the interface between computer **hardware** (the physical components: CPU, RAM, storage) and the user. Without it, you'd have to talk to the hardware directly. The OS translates what you want into instructions the hardware understands, manages the machine's resources, and gives applications a stable platform to run on.

**Why it matters for security:** the OS controls access to everything on the machine, which makes it a prime target. Knowing how it normally behaves is how you spot when something's wrong.

---

### Common Operating Systems

| OS | Made for | Source model |
|----|----------|--------------|
| **Windows** | Desktops and laptops (most common) | Closed-source |
| **macOS** | Apple computers | Partially open-source (its kernel is open, the rest is closed) |
| **Linux** | Servers, security work, and anyone who wants full control | Completely open-source |
| **ChromeOS** | Chromebooks, common in schools | Partially open-source (derived from the fully open Chromium OS) |
| **Android** | Mobile devices | Open-source (built on the Linux kernel) |
| **iOS** | iPhones and iPads | Partially open-source |

**Open vs. closed source:** open-source code is publicly available to inspect and modify. Closed-source code is kept private by the company that owns it. Linux being fully open-source is a big part of why it dominates security work: many security tools are built for it, and it can be customized as needed. That's the focus of the rest of this course.

---

### Legacy Operating Systems & OS Vulnerabilities
A **legacy operating system** is outdated but still in use, often because an organization depends on software that won't run on anything newer. The risk is that once a vendor stops supporting an OS, it stops receiving **patch updates**. Every vulnerability discovered after that point stays open permanently.

Even supported operating systems have vulnerabilities. The defense is the hardening practice from Course 3: keep systems patched, and follow vendor security advisories and vulnerability databases like CVE and NVD to know what's affected.

---

### How a Computer Boots
Before the OS can do anything, it has to be loaded. The sequence:

> **Power on → BIOS / UEFI runs hardware checks → loads the bootloader → bootloader starts the OS**

- **BIOS (Basic Input/Output System)** — a microchip containing the computer's loading instructions. Found in older systems.
- **UEFI (Unified Extensible Firmware Interface)** — a microchip with the same job that replaces BIOS on modern systems. It adds security features like **Secure Boot**, which only lets trusted, signed software load at startup.
- **Bootloader** — the software program that boots the operating system, loading it into memory and handing over control.

**Security note:** BIOS/UEFI firmware runs *before* the OS and before antivirus software loads, so antivirus doesn't scan it. Malware that infects the firmware can be very hard to detect and can even survive a full OS reinstall. This is why firmware protections like Secure Boot matter.

---

### How the OS Completes a Task
An **application** is a program that performs a specific task (a web browser, a text editor, a calculator). Applications never touch the hardware directly. Every request passes through the OS:

> **User → Application → OS → Hardware → back up the chain**

**Example:** typing `2 + 2` into a calculator app. The app sends the request to the OS, the OS passes it to the CPU, the CPU computes 4, and the result travels back through the OS to the app, which displays it.

---

### Resource Allocation
The OS decides how the machine's limited resources get shared among everything running on it:

- **CPU** — processing time, divided among running programs.
- **RAM (Random Access Memory)** — the hardware used for **short-term memory**. It holds whatever is actively in use and is wiped when the computer powers off.
- **Storage** (hard drive / SSD) — **long-term memory** that persists after shutdown.

You can see this allocation in **Task Manager** (Windows) or **Activity Monitor** (macOS). It's useful for analysts too. A process eating unexplained CPU or memory can be a sign of malware, like a hidden cryptominer.

---

### Virtualization
A **virtual machine (VM)** is a virtual version of a physical computer: a full OS running on software instead of its own dedicated hardware. VMs are created and managed by a **hypervisor** (covered in Course 3, Module 4). Several VMs can share one physical host.

| Hypervisor type | Runs on | Example |
|-----------------|---------|---------|
| **Type 1** | The physical hardware directly | VMware ESXi, **KVM** (built into the Linux kernel) |
| **Type 2** | Top of a host operating system | VirtualBox |

**Why VMs matter for security:**
- **Isolation** — each VM is separated from the host and from other VMs. That makes a VM a **sandbox** where you can open suspicious files or analyze malware without risking the real machine.
- **Snapshots** — save a VM's exact state and roll back to it if something breaks or gets infected.
- **Efficiency** — run multiple operating systems on one physical machine (e.g., a Kali Linux VM alongside your main OS for practice).

**Limits:** isolation isn't absolute. A **VM escape** lets an attacker break out to the host. Some malware also detects when it's running in a VM and hides its real behavior to avoid analysis.

---

### The User Interface: GUI vs. CLI
A **user interface** is a program that allows the user to control the functions of the operating system. There are two main types:

- **GUI (graphical user interface)** — uses icons on the screen to manage tasks: windows, menus, a desktop, a taskbar. You point and click.
- **CLI (command-line interface)** — a text-based interface that uses commands to interact with the computer. You type instructions (e.g., Bash on Linux, PowerShell on Windows).

| | **GUI** | **CLI** |
|---|---|---|
| **Display** | Icons, windows, and menus | Text only |
| **How you interact** | Clicking, dragging, tapping | Typing commands |
| **Learning curve** | Intuitive and beginner-friendly | Steeper; you need to know the commands |
| **Efficiency** | Usually one task at a time | Many tasks in one command; scriptable and automatable |
| **Resource use** | Heavier (has to draw graphics) | Lightweight |
| **Record of activity** | No built-in record of actions | Keeps a **command history** |
| **On servers / remote** | Often not available | Standard (e.g., over SSH) |

**Trade-offs in short:** the GUI is easier to pick up but slower for bulk or repetitive work. The CLI is faster, more powerful, and automatable, but it has a learning curve and less margin for error, since one mistyped command can delete the wrong files.

**Why the CLI matters in security:**
- Most security tools are command-line tools, and most Linux servers have no GUI at all.
- The **command history** gives analysts a record of exactly what was run on a system during an investigation. (Attackers know this, which is why clearing the history is a common cover-your-tracks move.)
- Repetitive work like searching thousands of log lines becomes one command instead of hours of clicking.
