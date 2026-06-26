# Intel 8080 Assembler

A two-pass assembler for the Intel 8080 instruction set,
written in C++. Accepts 8080 assembly source files and
outputs the assembled machine code as binary strings.

## How It Works

**Pass 1** scans the source file and builds a symbol table,
recording the address of every label. This allows labels to
be referenced before they are defined.

**Pass 2** encodes each instruction into machine code.
Opcodes are built from a bit pattern table where placeholders
(D = destination register, S = source register, R = register
pair, N = RST target) are filled in from the parsed operands.
Operands are resolved against the symbol table or parsed as
numeric literals and stored in little-endian byte order.

## Features

- Two-pass assembly with forward label reference support
- Symbol table with duplicate label detection
- Table-driven opcode encoding via bit pattern strings
- Multiple numeric literal formats: decimal, `0xFF` hex,
  `0FFh` Intel-style hex, `0b1010` binary prefix
- Little-endian encoding for 16-bit immediates and addresses
- Meaningful error messages with source line numbers

## Usage

```bash
8080Assembler 
```

Each assembled byte is printed to stdout as an 8-bit binary
string, one byte per line. For example, `MVI A, 42h`
produces:
00111110

01000010

## Supported Syntax

```asm
; This is a comment
START:  MVI A, 0x42     ; Load immediate (hex prefix)
        MOV B, A        ; Register to register
        JMP START       ; Jump to label (forward refs work)
        RST 1           ; Restart instruction
```

Numeric literals: `255`, `0FFh`, `0xFF`, `11111111b`, `0b11111111`

## Building

Requires a C++17 compiler.

```bash
g++ -std=c++17 -o 8080Assembler main.cpp i8080InstructionData.h
```
