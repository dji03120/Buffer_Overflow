# Buffer Overflow

A university coursework lab (CECS 478, Assignment 3) exploring how a classic stack buffer overflow works. The exercise reproduces the vulnerability in a **controlled, isolated virtual machine** for educational purposes — understanding the attack helps in learning how to defend against it.

> ⚠️ For learning and defensive study only. All work was done in a disposable VM with modern protections deliberately disabled.

## Overview

The target program `vuln.c` copies user input into a fixed-size stack buffer with `strcpy()`, which performs no bounds checking. Feeding it oversized input overwrites the saved return address, letting execution be redirected into attacker-supplied code. This lab walks through crafting a payload (NOP sled + shellcode + return address) that attempts to spawn `/bin/sh`.

## Lab Environment

- Ubuntu 10.04, 32-bit, running inside a virtual machine
- A deliberately dated 32-bit target — ideal for studying classic memory-corruption bugs in a safe sandbox

## What I Did

1. **Found the offset** — used GDB (breakpoint at `bof`, inspected `&buffer` and `$ebp`) to measure the distance to the return address (~240 bytes).
2. **Prepared the payload** — NOP sled (`0x90`) + 32-bit shellcode + return address pointing back into the sled.
3. **Disabled modern protections** for the experiment:
   ```bash
      echo 0 | sudo tee /proc/sys/kernel/randomize_va_space   # turn off ASLR
         gcc -fno-stack-protector -z execstack -o vuln vuln.c     # no stack canary, executable stack
            gcc -o exploit exploit.c
               ./exploit        # generate payload -> badfile
                  ./vuln           # run the vulnerable target
                     ```

                     ## Result

                     The exploit did not fully succeed — the program crashed with a segmentation fault, most likely due to a slightly incorrect return address or offset. The write-up documents the analysis of why.

                     ## What I Learned

                     - The structure of a buffer overflow payload (NOP sled, shellcode, return address)
                     - Using GDB to inspect the stack and calculate offsets
                     - How ASLR and stack canaries defend against this class of attack, and why disabling them was necessary for the lab

                     ## Files

                     - `vuln.c` — the vulnerable target program
                     - `exploit.c` — payload generator
                     - `CECS 478 write up.md` — full write-up and analysis
                     - `badfile` — generated payload input
                     
