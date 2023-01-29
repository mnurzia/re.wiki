# `re_prog.c`: program bytecode / instruction format

This regex engine, like most other non-backtracking ones, uses a bytecode representation to run regular expressions.

The program is a flat array of instructions (`re__prog_inst`) stored in the `re__prog` structure.

Also like many VMs out there, the instructions are not really stored as bytecode, rather they are stored as "wordcode", because each instruction takes 64 bits.

Here is a (heavily transformed) sample of the code for matching `ABC|D*`:

```assembly
start:
  split .abc, .dstar
.abc
  byte 'A'
  byte 'B'
  byte 'C'
  jmp .end
.dstar
  split .d, .end
  byte 'D'
.end:
  match
```

Let's step through it to understand it. The input regex is asking to match either the three characters "ABC", or any number of the character "D". This choice is made by the `split` instruction directly following the `start` label. The split instruction causes execution to fork into two threads, so after this instruction is executed, the engine is executing instructions at _both_ labels `.abc` and `.dstar`. (For a more in-depth explanation on how this gets executed efficiently, see discussion on the NFA.) The `byte` instructions are self-explanatory, they simply cause the current thread to continue if the byte at its current position is equal, otherwise the thread is dropped. The `match` instruction signals that a thread has matched.

The actual bytecode, as seen by the engine, looks more like this:

```assembly
00 FAIL
01 SPLIT 02, 05
02 BYTE 'A', 03
03 BYTE 'B', 04
04 BYTE 'C', 07
05 SPLIT 06, 07
06 BYTE 'D'
07 MATCH 1
```

Notice that each instruction explicitly specifies the next instruction to be executed.

## Instruction types

| Type | Description |
| ---- | ----------- |
| `BYTE x, t` | If the current character is `x`, continue execution at `t`. |
| `BYTE_RANGE x, y, t` | If the current character is in `[x,y]`, continue execution at `t`. |
| `SPLIT t1, t2` | Fork execution at `t1` and `t2`. |
| `MATCH n` | Match the regex with index `n`. |
| `FAIL` | Suspend execution. Should never be encountered, used for debug. |
| `SAVE n` | Save the text position into save slot `n`, used for recording group boundaries. |
| `ASSERT ctx, t` | If the assert context `ctx` matches asserts about the text, continue execution at `t`. |

Most instructions have a parameter `t`. This parameter is known as the primary branch target, i.e., the location of the next instruction to execute after this one.

The `SPLIT` instruction has two targets, `t1` and `t2`. In addition to the primary branch target, this instruction has a secondary one as well.

## Instruction format

Instructions are represented using two 32-bit words. The first word holds the instruction type and the primary branch target. The second word holds data specific to the instruction type.

### BYTE

```
32      24      16       8       0
  PPPPPPPPPPPPPPPPPPPPPPPPPPPPP000
  000000000000000000000000BBBBBBBB
```

where `B` is the byte to match.

### BYTE_RANGE

```
32      24      16       8       0
  PPPPPPPPPPPPPPPPPPPPPPPPPPPPP001
  0000000000000000HHHHHHHHLLLLLLLL
```

where `L` is the minimum of the range, and `H` is the maximum.

### SPLIT

```
32      24      16       8       0
  PPPPPPPPPPPPPPPPPPPPPPPPPPPPP010
  000SSSSSSSSSSSSSSSSSSSSSSSSSSSSS
```

where `S` is the secondary branch target.

### MATCH

```
32      24      16       8       0
  00000000000000000000000000000011
  IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII
```

where `I` is the index of the match.

### FAIL

```
32      24      16       8       0
  00000000000000000000000000000100
  00000000000000000000000000000000
```

### SAVE

```
32      24      16       8       0
  PPPPPPPPPPPPPPPPPPPPPPPPPPPPP110
  SSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSS
```

where `S` is the save slot.
