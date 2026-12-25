# PDP-11 Autocomplete

A time-limited, interrupt-driven autocomplete typing program written in PDP-11 assembly.

## How it works
Enter the number of words and the time limit, then type a sentence word by word.

| Key | Action |
|---|---|
| Space | Finish the current word and add it to the sentence |
| `!` | Ask for suggestions for the typed prefix |
| Space / Enter | Accept an exact suggestion / show the next one |
| `y` / `n` | Accept or skip an error-tolerant suggestion |
| Backspace | Delete a character |
| `.` | Finish the sentence |

The program also ends when all words are typed or the time runs out.

## Features
- Keyboard and clock interrupt handlers
- Linked-list dictionary that stores new words while there are free slots
- Recursive prefix matching: exact matches first, then one error, two errors and so on
- The dictionary is sorted during clock interrupts

## File
`auto_complete.s11` contains the program, followed by the sample dictionary and settings (`Dict`, `X` maximum errors, `rate` clock ticks per second).

## Run
Requires a PDP-11 assembler (`as11`) and simulator. They are not included.

```
as11 auto_complete.s11
```
Open the resulting object file in the simulator, open its terminal and continue execution.

The word count and time limit are read as **octal** numbers (`10` means 8).

## Note
The assembler recognises only the first 8 characters of a name, so names are kept to 8 characters or fewer.

## Background
Technion course project.
