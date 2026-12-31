# Symphony ISA

## Registers and memory
- 16 × 32-bit registers. Register 0 (`zr`) always reads zero, 1–13 are `r1`–`r13`, 14 is `sp` and 15 is `flags`.
- The program counter (PC) starts at byte address 0 and advances by 4 unless a jump is taken.
- Program memory, RAM and persistent storage have separate address spaces.
- RAM and persistent storage use big-endian byte addressing. The campaign masks RAM addresses to 24 bits.

## Instruction format
Every instruction is 32 bits. The tables give the first byte (bits 31–24) in hex. Paired values show the register form first and the immediate form second.

| Bits | Field |
|---|---|
| 31 | Zero |
| 30–29 | Group: 00 I/O, 01 ALU, 10 jump, 11 memory |
| 28 | Immediate select |
| 27–24 | Operation within the group |
| 23–20 | Destination register `D` |
| 19–16 | Source register `A` |
| 15–0 | Operand `B`: register index in bits 11–8 or a zero-extended 16-bit immediate |

Unused fields are zero. For example, `add r1, r2, r3` encodes as `0x24120300` and `add r1, r2, 3` as `0x34120003`.

## I/O and control

| First byte | Instruction | Effect |
|---|---|---|
| 00 | `nop` | Advance the PC |
| 01 | `in D` | Read the input port |
| 02 / 12 | `out B` | Write the output port |
| 03 / 13 | `screen A, B` | Write B to the screen setting selected by A |
| 04 | `read_event D` | Consume the next event, or return zero if empty |
| 05 / 15 | `set_events B` | Configure input events |
| 06 | `time_0 D` | Capture the 64-bit time and read its low word |
| 07 | `time_1 D` | Read the high word of the same snapshot |
| 08 | `counter D` | Read the address of this instruction |


## ALU
Arithmetic wraps to 32 bits. Only `cmp` implicitly selects `flags` as its destination.

| First byte | Instruction | Operation |
|---|---|---|
| 20 / 30 | `nand D, A, B` | Bitwise NAND |
| 21 / 31 | `or D, A, B` | Bitwise OR |
| 22 / 32 | `and D, A, B` | Bitwise AND |
| 23 / 33 | `nor D, A, B` | Bitwise NOR |
| 24 / 34 | `add D, A, B` | A + B |
| 25 / 35 | `sub D, A, B` | A − B |
| 26 / 36 | `xor D, A, B` | Bitwise XOR |
| 27 / 37 | `lsl D, A, B` | Logical left shift |
| 28 / 38 | `lsr D, A, B` | Logical right shift |
| 29 / 39 | `asr D, A, B` | Arithmetic right shift |
| 2A / 3A | `cmp A, B` | Write comparison bits to `flags` (D = 15) |

`cmp` sets bit 0 for equality, bit 1 for unsigned A < B and bit 2 for signed A < B. All other bits are zero.

## Jumps
All targets are absolute byte addresses in B. A selects `flags` (15). Only `jmp` accepts a register target. Conditions refer to the operands of the last comparison while its flags are intact.

| First byte | Instruction | Condition |
|---|---|---|
| 48 / 58 | `jmp B` | Always |
| 51 | `je B` | Equal |
| 59 | `jne B` | Unequal |
| 52 | `jb B` | Unsigned below |
| 5A | `jae B` | Unsigned above or equal |
| 53 | `jbe B` | Unsigned below or equal |
| 5B | `ja B` | Unsigned above |
| 54 | `jl B` | Signed less |
| 5C | `jge B` | Signed greater or equal |
| 55 | `jle B` | Signed less or equal |
| 5D | `jg B` | Signed greater |

## Memory
B holds the byte address. Narrow loads zero-extend to 32 bits. Narrow stores use the low bits of A.

| First byte | Instruction | Access |
|---|---|---|
| 60 / 70 | `load_8 D, [B]` | Read 8 bits from RAM |
| 61 / 71 | `load_16 D, [B]` | Read 16 bits from RAM |
| 62 / 72 | `load_32 D, [B]` | Read 32 bits from RAM |
| 63 / 73 | `pload D, [B]` | Read 32 bits from persistent storage |
| 64 / 74 | `store_8 [B], A` | Write 8 bits to RAM |
| 65 / 75 | `store_16 [B], A` | Write 16 bits to RAM |
| 66 / 76 | `store_32 [B], A` | Write 32 bits to RAM |
| 67 / 77 | `pstore [B], A` | Write 32 bits to persistent storage |


## Assembler aliases
The Functions level adds these expansions. They require no extra hardware opcodes.

| Alias | Expansion in execution order |
|---|---|
| `mov D, B` | `or D, zr, B` |
| `neg D, B` | `sub D, zr, B` |
| `not D, B` | `nor D, zr, B` |
| `push A` | `sub sp, sp, 4` → `store_32 [sp], A` |
| `pop D` | `load_32 D, [sp]` → `add sp, sp, 4` |
| `call label` | `counter flags` → `add flags, flags, 20` → `push flags` → `jmp label` |
| `ret` | `pop flags` → `jmp flags` |

The stack grows downward. Both `call` and `ret` overwrite `flags`. A call expands to five instructions, so its return address is PC + 20.
