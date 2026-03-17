# -CECS 478 Assignment 3-

# -Overview- 
This assignment describes an attempt to exploit a buffer overflow vulnerability found in the program vuln.c. The goal was to exploit the vulnerability to run shell code, execute /bin/sh, and gain root privileges. To achieve this, I crafted a payload that included a NOP sled and carefully positioned shell code to overwrite the return address. Furthermore, I adjusted various system settings such as disabling ASLR for successful exploit. In conclusion, I put my best effort but I couldn't successfully execute the exploit or submit the results.

# -Explanation of vuln.c–

In the process of processing user inputs, vuln.c uses a function of strcpy() that does not check the buffer size. This can cause buffer overflow by overwriting other areas of memory if the input exceeds the buffer size. As a result, critical data such as the return address on the stack can be corrupted, allowing an attacker to redirect the program's execution flow.

int bof(char *str)
{
    char buffer[BUF_SIZE];

    // The following statement has a buffer overflow problem 
    strcpy(buffer, str);       

    return 1;
}

Therefore, as mentioned earlier, this overwrites the return address created in the stack and causes the memory area containing the shell code to be executed. If the shell code is executed, the /bin/sh access is successful. And it is possible to obtain the root authority.


# -How I did-

## Lab Environemt: Ubuntu Linux 10.04 version, 32-bits, Run on Windows using Vitrual machine

Reason: Ubuntu 10.04 (32-bit) is an older operating system, suitable as a hands-on environment for learning patched vulnerabilities in modern systems. The 32-bit architecture is ideal for classical vulnerability practice, such as buffer overflow and ACE, due to limited memory space. Virtual machine environments allow for safe vulnerability experiments without affecting real systems. I could understand how past vulnerabilities work and learn defensive strategies to apply to modern systems. Furthermore, it helped me learn security policies.

#### Calculate buffer size and OFFSET:

Use GDB to calculate the distance between buffer start and return addresses in stack memory. The calculated OFFSET is 240 bytes (hex of buffer and ebp + 4 bytes = OFFSET), indicating the exact location required to overwrite the return address. To determine the OFFSET, I utilized GDB by setting a breakpoint at the beginning of the bof function using the command break bof. This allowed me to pause the program execution right before the buffer overflow occurs. Once the breakpoint was hit, I inspected the memory addresses of both the buffer and the EBP (base pointer) using the following gdb commends.

my buffer and ebp was this :

*This is the address that where the stack address starts
(gdb) x &buffer
0xbfffe95c: 0xb7fd54a0 

*This is the address that where the stack frame ends.
(gdb) x $ebp
0xbfffe9c8: 0xbfffedd8

By calculating the difference between these two addresses, I determined that the OFFSET required to overwrite the return address was 240 bytes. This calculation was a crucial part for generating an effective payload to exploit the buffer overflow vulnerability.

#### Shell code:

Run /bin/sh using a shell code that operates in a 32-bit environment.
The shell code size is about 45 bytes. The code was given article.

char shellcode[] =
  "\xeb\x1f\x5e\x89\x76\x08\x31\xc0\x88\x46\x07\x89\x46\x0c\xb0\x0b"
  "\x89\xf3\x8d\x4e\x08\x8d\x56\x0c\xcd\x80\x31\xdb\x89\xd8\x40\xcd"
  "\x80\xe8\xdc\xff\xff\xff/bin/sh";

#### Payload:
Designed payload consisting of NOP Sled(0x90) + shell code + return address.

The return address jumps to the NOP Sled or Shellcode start position.

#### Write the exploit.c:

Even though I didn’t return the result, however, I am very sure my RET_ADDR is suppose to be correct. Every time when I run the code, I got the segmentation error. However, I realized that that error could be occurred when the return address is incorrect, wrong of OFFSET, and pointing to NULL memory block. You can check the code in the github.

# -Commend terminal execution process-

 ###### 1.	ASLR(Address Space Layout Randomization):
echo 0 | sudo tee /proc/sys/kernel/randomize_va_space

 ###### 2.	Disable modern security and compilation of vuln.c:
gcc -fno-stack-protector -z execstack -o vuln vuln.c

 ###### 3.	Compile the exploit:
gcc -o exploit exploit.c

 ###### 4.	Generate payload:
./exploit

 ###### 5.	Run the vulnerable program:
./vuln

###### Results:

The program crashes with Segmentation Fault and fails to execute shell code.
As a result of GDB analysis, it is highly likely that the return address did not correctly point to the NOPSled or shell code. Also, I could think that my offset calculation might be wrong.


# -What I learned- 

Buffer overflow exploit structure:
Learn how to design payloads consisting of NOP sled, shell code, and return addresses.

Developing debugging skills:
You are accustomed to using GDB to analyze stack status, memory block status and calculate OFFSET.

Important of security mechanism:
Experience the impact of ASLR and Stack Canary security features on the exploit.

# -Conclusion–

In this exercise, I analyzed the buffer overflow vulnerability and designed the exploit, but failed to execute the shell code due to Segmentation Fault.
The main reason seems to be the security mechanism and the fine setting of the return address. Next time, I will analyze the shell code execution environment more thoroughly.

