<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:1E3A8A&height=150&section=header&text=Buffer_Overflow&fontSize=36&fontColor=E2E8F0&animation=fadeIn&fontAlignY=38)

**University security lab (CECS 478) — classic stack buffer overflow reproduced in an isolated VM, for defensive study only**

[![C](https://img.shields.io/badge/C-0F172A?style=for-the-badge&logo=c&logoColor=A8B9CC)](#)
[![GDB](https://img.shields.io/badge/GDB-0F172A?style=for-the-badge&logo=gnu&logoColor=A42E2B)](#)
[![Security](https://img.shields.io/badge/Security-Educational-0F172A?style=for-the-badge&color=1E3A8A)](#)

</div>

<br>

> **Disclaimer.** This repository is coursework for a university computer-security class (CECS 478). All work was performed in an isolated virtual machine for the sole purpose of understanding memory-safety vulnerabilities and how to defend against them. It is not intended for, and must not be used for, unauthorized activity.

<br>

## Overview

Stack buffer overflows are one of the most historically important classes of memory-safety bugs. This lab reproduces the classic case in a controlled VM to understand — from a defender's perspective — why it happens: how a fixed-size buffer, an unchecked copy, and the layout of the call stack combine to let data overwrite control information.

<br>

<details>
<summary><b>🛡️ Lab Details</b></summary>
<br>

| Category | Detail |
|:---|:---|
| **Environment** | Isolated virtual machine |
| **Tools** | C, GDB |
| **Course** | CECS 478 — Computer Security, CSULB |
| **Focus** | Root-cause understanding, not exploit development |

**What Was Studied**
- Stack frame layout — local buffers, saved registers, return addresses
- Offset analysis with GDB
- Why bounds checking matters — the direct link between an unchecked copy and memory corruption
- Payload structure at a conceptual level, framed for defense

</details>

<br>

## What I Learned (Defensive Takeaways)

| Concept | Defensive Relevance |
|:---|:---|
| Missing bounds checks | Primary root cause of stack corruption |
| Stack canaries | Detect return-address tampering |
| ASLR | Randomizes memory layout, raises exploit difficulty |
| DEP / NX | Prevents execution of injected code on the stack |
| Safe APIs | Bounds-checked functions reduce this class of bug entirely |

<br>

<div align="center">

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:1E3A8A,100:0F172A&height=90&section=footer)

</div>
