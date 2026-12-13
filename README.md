# Two-Pass Assembler

> **Note on Source Code Availability:** In accordance with the academic integrity policy of **The Open University of Israel**, the C source files (`.c`, `.h`, and `Makefile`) are kept in a private repository. Source code can be discussed and reviewed upon request in accordance with academic integrity requirements. The implementation details presented here are sufficient to understand the assembler's architecture, translation pipeline, and output generation process.

A complete two-pass assembler implementation for a hypothetical 12-bit CPU architecture, written in ANSI C (C89/C90). Developed and tested on **Ubuntu Linux** with **GCC** as the capstone project for the **Systems Programming Laboratory (20465)** course, the assembler translates assembly source files (`.as`) into machine code with full support for macro preprocessing, two-pass symbol resolution, and detailed syntax and logical error reporting.

## Project Overview

This assembler processes assembly language source files and generates machine code formatted for subsequent linking and loading stages starting at memory address `100`.

### At a Glance
- **Language & Standard:** ANSI C (`C89/C90`), compiled strictly with `-Wall -ansi -pedantic`.
- **Pipeline:** `.as` (Source) → Pre-Assembler (`.am`) → First Pass (Symbol Table & Encoding) → Second Pass (Address Resolution) → `.ob`, `.ent`, `.ext`.
- **Sample Verification:** Explore the `examples/` directory to inspect real assembly inputs alongside their generated object, entry, and external output files.

### Target Architecture Specifications
- **Memory Model:** 4,096 words of RAM (`0`–`4095`), 12-bit word size, two's complement arithmetic, and ASCII character encoding.
- **Registers:** 8 general-purpose 12-bit registers (`r0`–`r7`), a Program Counter (`PC`), and a Program Status Word (`PSW`) status register.
- **Instruction Set & Addressing:** 16 opcodes supporting 0 to 2 operands across four addressing modes: Immediate (`#`), Direct (label), Relative (`%label`), and Direct Register (`r0`–`r7`).
- **Relocatable Output:** Separates code and data images in memory and tags each machine word with `A,R,E` (Absolute, Relocatable, External) attributes.

## Key Features

### Macro Preprocessor
- Parses and expands macro definitions (`mcro` ... `mcroend`) in-place before the first pass.
- Validates macro names against reserved instructions, directives, and register names.
- Strips comments (`;`) and blank lines, generating clean `.am` preprocessed files.

### Two-Pass Translation
- **First Pass:** Scans the `.am` file, assigns code addresses (`IC` starting at `100`), and encodes instructions and data directives (`.data`, `.string`). Data symbols are initially assigned `DC` addresses (`0` onwards), then offset by `ICF` (final instruction count) after the first pass completes to separate code and data segments in memory.
- **Second Pass:** Resolves deferred label references (direct and relative addressing), updates `.entry` attributes, records `.extern` reference addresses, and finalizes the machine code image.

### Dynamic Memory Management
- Uses dynamically allocated linked lists for the symbol table, macro table, entry/extern lists, and unresolved label references, ensuring full deallocation upon completion or error.

### Comprehensive Error Reporting
- **Syntax & Logical Validation:** Detects invalid opcodes, illegal addressing modes, operand count mismatches, duplicate or undefined labels, conflicting `.entry`/`.extern` declarations, and lines exceeding the 80-character limit.
- **Non-Blocking Diagnostics:** Reports all errors with exact source line numbers to `stdout` without halting on the first error, suppressing output file generation if any error is found.

## System Architecture

The implementation is modularized into decoupled translation stages and data-structure managers:

- **Driver (`assembler.c`):** Orchestrates the sequential execution pipeline across input files (Pre-assembler → First Pass → Second Pass → Output Generation) and manages memory cleanup.
- **Pre-Assembler (`pre_assembler` & `macro_table`):** Reads `.as` files, stores macro definitions in a linked list, validates macro syntax, expands macro calls, and outputs `.am` files.
- **First Pass (`first_pass`):** Parses labels, instructions, and directives; builds the symbol table; populates initial code and data memory images; and records unresolved symbol references as label holes.
- **Second Pass (`second_pass`):** Resolves all label holes using the completed symbol table, calculates relative jump offsets, sets `A,R,E` bits, and logs external symbol usage addresses.
- **Symbol & Encoding Modules (`symbols`, `instructions`, `directives`):** Encapsulate symbol table operations (`+ ICF` offsetting), opcode/funct lookup tables, addressing mode validation, and 12-bit binary encoding.
- **Output Writers (`print_files`) & Utilities (`utils`, `globals`):** Format and write `.ob`, `.ent`, and `.ext` files, and provide shared data structures (`AsmContext`), string parsing, and safe allocation wrappers.

### Data Flow

```text
Input .as file
  └── Pre-assembler (macro expansion) ──▶ .am file (preprocessed)
        └── First Pass (builds symbol table, encodes instructions & data)
              ├── Symbol Table (code & data addresses)
              ├── Code Image & Data Image
              └── Label Holes (unresolved references)
                    └── Second Pass (resolves label references)
                          ├── Completes code image with symbol addresses & A,R,E flags
                          ├── Records external symbol reference addresses
                          └── Output Generation ──▶ .ob, .ent, .ext files
```

### Repository Contents

```text
├── README.md                # Project architecture, design, and implementation details
└── examples/
    ├── input/               # Sample .as assembly source files (file1.as, file2.as)
    └── expected_output/     # Generated .am, .ob, .ent, and .ext outputs
```

## Build & Run Specifications

### Environment & Prerequisites
- **OS:** Ubuntu Linux (developed and tested on Ubuntu)
- **Compiler:** GCC supporting ANSI C (`-ansi`, C89/C90 standard)
- **Build Tool:** GNU Make

### Build Commands
During development and testing, the project was built using the following `Makefile`-driven workflow:
```bash
make          # Compiles all source modules into the 'assembler' executable
make clean    # Removes compiled object files and executable
```

### Compiler Flags
```text
gcc -Wall -ansi -pedantic -g
```
- `-ansi`: Enforces ANSI C89/C90 standard compliance.
- `-Wall`: Enables all standard compiler warnings.
- `-pedantic`: Enforces strict ISO C compliance.
- `-g`: Includes debugging symbols.

### Execution Format
The assembler accepts one or more assembly source file paths **without the `.as` extension** via command-line arguments:
```bash
./assembler file1 file2
```
Each `<filename>.as` file is processed independently, generating `<filename>.am`, `<filename>.ob`, and (when applicable) `<filename>.ent` and `<filename>.ext`.

## Common Errors Detected

The assembler validates input across all stages and prints descriptive diagnostics to `stdout` with exact line numbers:
- **Line & Macro Errors:** Source lines exceeding 80 characters; macro names matching reserved instructions, directives, or registers; extraneous text on `mcro` or `mcroend` lines.
- **Syntax Errors:** Unrecognized instruction names, invalid operand counts, illegal addressing modes for a given opcode (e.g., immediate destination operand on `mov`), malformed `.data` comma placement, or unterminated `.string` literals.
- **Symbol & Linking Errors:** Duplicate label definitions, labels exceeding 31 characters or starting with non-alphabetic characters, references to undefined labels, using relative addressing (`%`) on an `.extern` symbol, or declaring the same symbol as both `.entry` and `.extern`.

## Usage Example

Sample input files (`file1.as`, `file2.as`) and their generated outputs are included in `examples/input/` and `examples/expected_output/`.

### Input Assembly File (`examples/input/file2.as`)
```assembly
.entry LIST
.extern W
MAIN: add r3, LIST
mcro GEN_MC
 lea STR, r6
 inc r6
 mov r3, K
mcroend
LOOP: prn #48
GEN_MC
 sub r1, r4
 bne END
 mcro GEN_MC2
 lea STR, r3
 inc r3
 mov r4, K
mcroend
 GEN_MC
 cmp val, #-6
 bne %END
 dec K
 jmp %LOOP
 GEN_MC
 GEN_MC2
 GEN_MC2
END: stop
STR: .string "abcd"
LIST: .data 6, -9
 .data -100
.entry K
K: .data 31
.extern val
```

### Execution Command
```bash
./assembler examples/input/file2
```

### Generated Output Files (`examples/expected_output/`)
- **`file2.am`**: Preprocessed source file with `GEN_MC` (3 occurrences) and `GEN_MC2` (2 occurrences) expanded in-place.
- **`file2.ob`**: Object file starting with header `60 9` (60 code words, 9 data words), followed by 4-digit decimal addresses (`0100`–`0168`), 3-digit hexadecimal machine words, and `A`/`R`/`E` flags.
- **`file2.ent`**: Entry symbols and their resolved decimal addresses:
  ```text
  K 0168
  LIST 0165
  ```
- **`file2.ext`**: External symbol references and usage addresses:
  ```text
  val 0127
  ```