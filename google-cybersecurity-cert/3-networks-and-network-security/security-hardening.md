# Course 3 — Connect and Protect: Networks and Network Security

## Module 4: Security Hardening

---

### Overview
Modules 1–3 covered how networks work and how they get attacked; this module covers how to make them harder to attack in the first place. **Security hardening** is the process of strengthening a system to reduce its vulnerabilities and **attack surface** (every potential weakness a threat actor could exploit). Attackers keep evolving their methods, so hardening is proactive and ongoing rather than a one-time setup. The point is to stay a step ahead and lower both the odds and the impact of future attacks.

Hardening happens at every layer, and this module works through them in order: the **operating system**, the **network**, and the **cloud**. It covers the physical side too, like removing unused hardware and securing devices against physical access.

**Penetration testing** checks whether all of it actually works. It's a simulated attack that identifies vulnerabilities in systems, networks, websites, applications, and processes before a real attacker finds them.

---

### OS Hardening
The **operating system (OS)** is the interface between computer **hardware** (the physical components) and the user. Every application runs on top of it, so a compromised OS puts everything on the machine at risk. That makes it one of the first things to harden.

| Practice | What it involves |
|----------|------------------|
| **Patch updates** | Install software and OS updates that fix security vulnerabilities as soon as they're released. A published patch also tells attackers exactly what's broken on unpatched systems, so delays are dangerous. |
| **Baseline configuration** | A documented set of specifications used as the basis for future builds, releases, and updates. Comparing a system against its baseline reveals unauthorized or unexpected changes. |
| **Hardware & software disposal** | Remove unused software and hardware, since each is extra attack surface. Wipe or destroy old drives so data doesn't leave with them. |
| **Strong password policies** | Length and complexity requirements, plus account lockouts after repeated failed logins. |
| **Multi-factor authentication (MFA)** | Users verify their identity in two or more ways: something they know (password), have (phone or token), or are (biometrics). |
| **Least privilege** | Users and programs get only the access they need to do their job. |

#### Brute Force Attacks
A **brute force attack** is trial and error: guessing login credentials until one works.
- **Simple brute force** — systematically guessing username and password combinations.
- **Dictionary attack** — trying lists of common or previously leaked passwords.

**Assessing vulnerabilities safely:** **virtual machines** and **sandbox** environments let you test suspicious files and attack scenarios in isolation, without risking real systems.

**Prevention:**
- **Hashing and salting** — store passwords as **hashes** (a one-way transformation that can't be reversed). **Salt** them first by adding random characters, so identical passwords produce different hashes and precomputed cracking tables become useless.
- **MFA / 2FA** — a guessed password alone isn't enough to get in.
- **CAPTCHA and reCAPTCHA** — tell humans and automated bots apart, which slows down automated guessing.
- **Password policies** — lockouts and complexity requirements make guessing impractical.

---

### Network Hardening
Network hardening reduces vulnerabilities across the network as a whole. Some tasks are performed regularly; others are set up once and then updated as needs change:

| Performed regularly | Set up once, then maintained |
|---------------------|------------------------------|
| **Firewall rules maintenance** — review the rules and remove outdated ones | **Port filtering** — block the ports nothing legitimate should be using |
| **Network log analysis** — examine network logs to identify events of interest | **Network access privileges** — control who can reach what |
| **Patch updates** | **Encryption for communications** — current standards like WPA3 for Wi-Fi and TLS for traffic |
| **Server backups** — so the organization can recover from an attack or failure | |

**Also part of network hardening:**
- **Network segmentation** (Module 2) — keeps an intrusion contained to one segment.
- **Disable what isn't needed** — every enabled service adds attack surface. Retire plaintext protocols like **FTP** (file transfer between devices) in favor of SFTP, and turn off **Bluetooth** (wireless communication with nearby devices) wherever it isn't used.

#### Network Security Tools

| Tool | What it does | Limitation |
|------|--------------|------------|
| **Firewall** | Allows or blocks traffic based on rules | Basic firewalls only judge packets by their header information (next-gen firewalls go deeper — Module 2) |
| **IDS** (intrusion detection system) | Monitors activity and **alerts** on possible intrusions | Detects only. It doesn't stop the traffic, and it can miss attacks it doesn't recognize. |
| **IPS** (intrusion prevention system) | Monitors activity and **takes action** to stop it, such as dropping packets or blocking IPs | Sits inline, so a false positive blocks legitimate traffic, and an outage can cut the connection |
| **SIEM** (Course 2, Module 3) | Collects and analyzes log data from across the network, with dashboards and alerts | Reports on issues but doesn't stop them on its own |

The key distinction: **an IDS detects and alerts; an IPS detects and blocks.** Most detection works by **signature** or **anomaly**. Signature-based detection matches known attack patterns, so it misses brand-new attacks. Anomaly-based detection flags deviations from normal behavior, so it can catch new attacks but produces more false positives.

---

### Cloud Hardening
The cloud brings its own security challenges, starting with the question of who is responsible for what.

**Shared responsibility model:**
- The **cloud service provider (CSP)** secures the cloud itself: physical data centers, hardware, the hypervisor, and host operating systems.
- The **customer** secures what they put *in* the cloud: their data, identities, configurations, and applications.

In practice, most cloud security failures happen on the customer's side of that line, usually through misconfiguration.

**Cloud security considerations:**
- **Identity and access management (IAM)** — the processes and technologies that manage digital identities. Overly broad or misconfigured permissions are among the biggest cloud risks.
- **Configuration** — every service has to be set up correctly. One misconfigured storage bucket or service can expose everything in it.
- **Attack surface** — each service or application added is another potential entry point.
- **Zero-day attacks** — exploits of previously unknown vulnerabilities. CSPs typically patch their own infrastructure quickly.
- **Visibility and tracking** — you can't inspect traffic on the CSP's servers the way you could on your own network, so you rely on provider tools like **flow logs** and **packet mirroring**.
- **Constant change** — new services and features roll out quickly, and security has to keep pace.

**Cloud hardening techniques:**
- **IAM** — least privilege, MFA, and regular reviews of who has access.
- **Hypervisors** — software that abstracts a host's hardware from the virtual machines running on it. **Type 1** runs directly on the hardware (e.g., VMware ESXi) and is the type CSPs commonly use. **Type 2** runs on top of a host OS (e.g., VirtualBox). A hypervisor flaw can allow a **VM escape**, where an attacker breaks out of a VM to reach the host or other VMs. The CSP manages hypervisor security.
- **Baselining** — a fixed reference point for how the cloud environment is configured, used to spot unauthorized changes. Examples: restricting access to the admin portal, enabling password management, enabling file encryption, and enabling threat detection for databases.
- **Cryptography** — encrypt data at rest and in transit. **Cryptographic erasure** destroys the encryption key, leaving the data unreadable. It's how you "destroy" data stored on hardware you don't own.
- **Key management** — keys are stored in a **TPM** (trusted platform module, a chip that securely stores keys, passwords, and certificates) or a **CloudHSM** (cloud hardware security module, a dedicated device for storing keys and running cryptographic operations).
