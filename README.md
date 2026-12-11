# Lobby Badge Scanner — Reverse Engineering

## Challenge Information

| Property | Details |
|---|---|
| Platform | PKCERT CTF |
| Challenge | Lobby Badge Scanner |
| Category | Reverse Engineering |
| Difficulty | Beginner |
| Points | 100 |
| Environment | Kali Linux |
| Approach | Static Analysis |

## Overview

The challenge involves analyzing an ELF binary containing a hardcoded access code. The objective is to understand the program's verification logic and recover the flag.

During analysis, I encountered a corrupted ELF header that prevented standard disassembly. Instead of relying on a single tool, I investigated the raw hexadecimal data.

## Tools Used

- Kali Linux
- file
- readelf
- objdump
- strings
- grep
- xxd

## Methodology

### 1. File Identification

I started by identifying the file format and architecture.

The file was recognized as a 64-bit little-endian ELF binary, but its architecture identifier was invalid.

### 2. ELF Header Analysis

Using readelf, I identified several invalid header fields.

The expected x86-64 architecture identifier was 0x003e, whereas the supplied file contained 0x203e.

This suggested that the binary had undergone data corruption or text encoding conversion.

### 3. Disassembly Attempt

I attempted to analyze the executable using objdump. However, the tool failed to recognize the corrupted file format.

This required an alternative static analysis approach.

### 4. String Analysis

I inspected printable strings and identified several important functions and program messages.

The presence of strcmp suggested that the program used direct string comparison to validate user input.

### 5. Hexadecimal Analysis

I examined the raw bytes to distinguish embedded data from machine instructions.

The analysis indicated that the compiler had stored the hardcoded string in multiple immediate-value instructions.

### 6. Flag Recovery

The flag was reconstructed from the embedded string fragments, accounting for overlapping data.

The recovered value was supported by the hexadecimal evidence, although successful platform submission was not independently verified.

## Technical Concepts

- ELF file structure
- x86-64 architecture
- Little-endian byte ordering
- Static reverse engineering
- ASCII and hexadecimal representation
- CPU registers
- Assembly instructions
- Hardcoded credentials
- Binary corruption
- String comparison

## Security Findings

The primary weakness was the use of a hardcoded access code inside the executable.

This weakness is associated with CWE-798: Use of Hard-coded Credentials.

Sensitive credentials should not be embedded directly into production applications.

## Key Takeaways

- Standard reverse engineering tools may fail when a binary is corrupted.
- Raw hexadecimal analysis can provide valuable information.
- Compiler-generated instructions may contain readable data.
- Understanding file formats and computer architecture is essential for reverse engineering.

## Disclaimer

This analysis was conducted for educational purposes within a CTF challenge environment.

## Author

Saad Naveed

Cybersecurity | Reverse Engineering | CTF Enthusiast
