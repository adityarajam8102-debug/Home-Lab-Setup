# Active Directory & Windows Enterprise Security Home Lab

A hands-on virtual cybersecurity lab built to learn Windows Server
administration, Active Directory fundamentals, Windows enterprise
environments, Linux networking, and security testing in a controlled
environment.

> **Project status:** Personal learning lab\
> **Environment:** Oracle VirtualBox\
> **Systems:** Windows Server 2019, Windows 11 Enterprise, Kali Linux

------------------------------------------------------------------------

## 1. Project Overview

This repository documents the design, setup, configuration, and
practical exercises performed in my home cybersecurity lab.

The goal is to build practical knowledge of enterprise Windows
environments and understand how systems communicate, how identity and
access are managed, and how common security weaknesses can be identified
and documented.

All testing is performed on virtual machines and systems that I own or
am explicitly authorized to test.

## 2. Lab Objectives

-   Understand Windows Server installation and basic administration.
-   Learn Active Directory concepts, including domains, users, groups,
    and organizational units.
-   Explore Windows 11 Enterprise in a domain or standalone lab
    environment.
-   Configure and troubleshoot virtual networking between Windows and
    Linux systems.
-   Practice network discovery and service enumeration using Kali Linux
    tools.
-   Document security observations, risks, and remediation
    recommendations.
-   Build repeatable lab notes and evidence for future learning.

## 3. Lab Architecture

### Virtual Machines

  -----------------------------------------------------------------------
  Machine                 Operating system        Intended role
  ----------------------- ----------------------- -----------------------
  Server VM               Windows Server 2019     Server administration
                                                  and Active Directory
                                                  practice

  Client VM               Windows 11 Enterprise   Windows client and
                                                  enterprise-policy
                                                  practice

  Security VM             Kali Linux              Network diagnostics and
                                                  authorized security
                                                  testing
  -----------------------------------------------------------------------

### Network Topology

Add your actual network diagram here.

Suggested file location:

``` text
screenshots/
└── network-topology.png
```

**Important:** Replace this section with your real network mode (for
example, Internal Network, Host-only, or NAT Network), IP addressing
plan, and domain name if configured. Do not publish public IPs,
passwords, license keys, or other secrets.

## 4. Technologies and Tools

-   Oracle VirtualBox
-   Windows Server 2019
-   Windows 11 Enterprise
-   Kali Linux
-   Active Directory Domain Services (when configured)
-   Group Policy Management (when configured)
-   Nmap
-   PowerShell
-   Linux networking utilities

Only list tools and components that you have actually used in the lab.

## 5. Setup Documentation

Document your actual setup steps below. Keep this section accurate to
your environment.

### Step 1 --- Virtualization

-   Installed and configured Oracle VirtualBox.
-   Created virtual machines for the operating systems listed above.
-   Assigned CPU, RAM, and storage resources based on host capacity.
-   Configured virtual network adapters.

**Evidence:** `screenshots/virtualbox-vms.png`

### Step 2 --- Windows Server 2019

Record the server installation and configuration details:

-   Installation date: `TODO`
-   Server hostname: `TODO`
-   Server IP address (private lab address only): `TODO`
-   Installed roles and features: `TODO`
-   Domain Controller status: `TODO — configured / not configured`

**Evidence:** `screenshots/windows-server.png`

### Step 3 --- Windows 11 Enterprise

Record the client setup:

-   Hostname: `TODO`
-   Network configuration: `TODO`
-   Domain joined: `TODO — yes / no`
-   Connectivity verified: `TODO — yes / no`

**Evidence:** `screenshots/windows-enterprise.png`

### Step 4 --- Kali Linux

Record the Kali setup:

-   Hostname: `TODO`
-   Network configuration: `TODO`
-   Connectivity checks performed: `TODO`
-   Tools used: `TODO`

**Evidence:** `screenshots/kali-linux.png`

## 6. Practical Exercises

Add an entry only after completing and verifying the exercise. Include
the date, objective, steps at a high level, result, evidence, and what
you learned.

  Exercise                           Status   Evidence
  ---------------------------------- -------- ------------------
  Virtual machine setup              TODO     `screenshots/`
  Windows Server configuration       TODO     `screenshots/`
  Active Directory domain setup      TODO     `screenshots/`
  Domain users and groups            TODO     `screenshots/`
  Group Policy practice              TODO     `screenshots/`
  Windows--Linux connectivity        TODO     `screenshots/`
  Nmap network discovery             TODO     `screenshots/`
  Service enumeration                TODO     `screenshots/`
  Security finding and remediation   TODO     `documentation/`

### Exercise Report Template

For each completed exercise, create a Markdown file in `documentation/`.

``` markdown
# Exercise: [Name]

- Date:
- Objective:
- Lab machines:
- Tools used:

## Procedure
Summarize the steps you performed. Do not include passwords or secrets.

## Result
Describe the verified result and attach relevant evidence.

## Security relevance
Explain why this matters in an enterprise environment.

## Remediation / best practice
Describe how the configuration can be secured.

## What I learned
Summarize the practical learning outcome.
```

## 7. Repository Structure

``` text
Active-Directory-Home-Lab/
├── README.md
├── screenshots/
│   ├── virtualbox-vms.png
│   ├── windows-server.png
│   ├── windows-enterprise.png
│   ├── kali-linux.png
│   ├── active-directory.png
│   └── network-topology.png
├── documentation/
│   ├── lab-setup.md
│   ├── active-directory.md
│   ├── network-enumeration.md
│   └── security-findings.md
└── LICENSE
```

Remove example filenames that you do not use, and add only genuine
screenshots and notes from your lab.

## 8. Evidence and Reporting Standards

For every practical task:

1.  Capture a screenshot that clearly shows the relevant configuration
    or output.
2.  Add a short explanation of what the screenshot proves.
3.  Record the date and the lab machine used.
4.  Explain the result in your own words.
5.  Where a weakness is identified, document its impact and a safe
    remediation.
6.  Redact usernames, email addresses, public IPs, tokens, keys,
    passwords, and other sensitive information before publishing.

Screenshots should be genuine and should not be edited in a way that
changes the technical result.

## 9. Key Learnings

Update this section as the lab develops. Examples of learning areas
include:

-   Virtual machine deployment and resource allocation.
-   Windows and Linux network configuration.
-   Windows Server administration.
-   Active Directory identity and access management.
-   Network discovery and service enumeration.
-   Security documentation and remediation thinking.

## 10. Safety and Responsible Use

This is an isolated, self-managed learning environment. Security tools
and techniques are used only against systems owned by me or where
explicit authorization has been granted.

Do not use this repository to publish: - Passwords, hashes, private
keys, access tokens, or license keys. - Sensitive personal or
institutional information. - Real organization IP addresses or internal
network diagrams without permission. - Exploit data that could expose an
unpatched third-party system.

## 11. Project Roadmap

-   [ ] Complete and document the virtual machine setup.
-   [ ] Record the network topology and IP addressing plan.
-   [ ] Configure and document Active Directory, if part of the lab.
-   [ ] Practice users, groups, organizational units, and Group Policy.
-   [ ] Verify Windows and Kali connectivity.
-   [ ] Perform authorized network discovery and service enumeration.
-   [ ] Write practical exercise reports with evidence.
-   [ ] Document security findings and remediation.
-   [ ] Update this README as the lab evolves.

## 12. About

This is an ongoing self-directed cybersecurity learning project focused
on Windows enterprise environments, Active Directory fundamentals, Linux
networking, and authorized security testing.

**Author:** `Aditya Raj`
**Last updated:** `2026-11-05`

------------------------------------------------------------------------

*This documentation reflects only the work completed and verified in the
lab. Update all TODO fields and exercise statuses before presenting this
repository as portfolio evidence.*
