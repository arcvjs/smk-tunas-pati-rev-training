# Reverse engineering practice · SMK Tunas Harapan Pati

[Download all three beginner programs](https://raw.githubusercontent.com/arcvjs/smk-tunas-pati-rev-training/main/Latihan-IDA.zip) or choose the one your teacher is showing. The programs are x86-64 Linux ELF files. IDA on Windows can open them for inspection. To run them, use Linux or WSL.

| Lesson | Download | First task |
| --- | --- | --- |
| C · Station map | [stasiun.elf](https://raw.githubusercontent.com/arcvjs/smk-tunas-pati-rev-training/main/demo/stasiun.elf) | Find `Rute salah.` in Strings. Which check rejects a four-letter route? |
| Go · Ticket | [tiket.elf](https://raw.githubusercontent.com/arcvjs/smk-tunas-pati-rev-training/main/demo/tiket.elf) | Find `TOPAKATI`. Which input position does the loop read first? |
| Rust · Cargo | [muatan.elf](https://raw.githubusercontent.com/arcvjs/smk-tunas-pati-rev-training/main/demo/muatan.elf) | Compare `KA-123` with `AK-123`. Which first two bytes does the program expect? |
| Optional · A7 records | [RE-Lab.zip](https://raw.githubusercontent.com/arcvjs/smk-tunas-pati-rev-training/main/RE-Lab.zip) | Extract the whole archive. Open `A7/lab.html` and compare R0 with R1. |

## First round: fill one blank

Choose a candidate before running the file. Replace `?` with one character. The question mark marks the blank and is not part of the input.

- **Station:** `TUBS?` reaches station 8 before the last step. The columns U, T, S, B lead to 7, 9, 1, 0 respectively. Pick the direction that reaches station 9.
- **Ticket:** `PATIKOT?` is missing the last character. The checker compares it with index 3 of `TOPAKATI`. Count from zero.
- **Cargo:** `KA-47?` needs one digit. The last two digits must add up to 9 and all three must add up to 13.

## Start in IDA

Open the file you downloaded and wait for analysis. Use **Shift+F12** to open Strings, **X** on a string to find its references, and **Enter** to follow one. Use **F5** for pseudocode if a decompiler is available. The screenshots in class use the supplied binaries.

## Run one example

Open a Linux or WSL terminal in the extracted directory. Use the lines for your file. These are trial inputs, so a rejection is expected.

```sh
chmod +x stasiun.elf
./stasiun.elf TUBS
./stasiun.elf UUUUU

chmod +x tiket.elf
./tiket.elf TOPAKATI

chmod +x muatan.elf
./muatan.elf KA-123
./muatan.elf AK-123
```

`Rute salah` means wrong route. `Tiket tidak cocok` means the ticket does not match. `Muatan tidak seimbang` means the cargo is unbalanced.

For each task, write down the input, the address or line that decides the result, and what you expect to happen if you change one character. Full solutions are optional.
