# Reverse engineering practice · SMK Tunas Harapan Pati

[Download all three beginner programs](https://raw.githubusercontent.com/arcvjs/smk-tunas-pati-rev-training/main/Latihan-IDA.zip) or choose the one your teacher is showing. The programs are x86-64 Linux ELF files. IDA on Windows can open them for inspection. To run them, use Linux or WSL.

| Lesson | Download | First task |
| --- | --- | --- |
| C · Station map | [stasiun.elf](https://raw.githubusercontent.com/arcvjs/smk-tunas-pati-rev-training/main/demo/stasiun.elf) | Find `Rute salah.` in Strings. Which check rejects a four-letter route? |
| Go · Ticket | [tiket.elf](https://raw.githubusercontent.com/arcvjs/smk-tunas-pati-rev-training/main/demo/tiket.elf) | Find `TOPAKATI`. Which input position does the loop read first? |
| Rust · Password | [muatan.elf](https://raw.githubusercontent.com/arcvjs/smk-tunas-pati-rev-training/main/demo/muatan.elf) | Run it without a password. Which source file and line does the crash name? |
| Rust · Named build | [muatan-names.elf](https://raw.githubusercontent.com/arcvjs/smk-tunas-pati-rev-training/main/demo/muatan-names.elf) | Compare `nm` output with the stripped Rust build. |
| Android · Pati Pass | [PatiPass.apk](https://raw.githubusercontent.com/arcvjs/smk-tunas-pati-rev-training/main/demo/PatiPass.apk) | Find the exact stamp count in JADX and predict the next stamp. |
| Frida · Pati Pass | [Pati-Lab.zip](https://raw.githubusercontent.com/arcvjs/smk-tunas-pati-rev-training/main/Pati-Lab.zip) | Extract the APK, `observe.js` and real captures. Which button redraws a pass without adding a stamp? |
| Optional · A7 records | [RE-Lab.zip](https://raw.githubusercontent.com/arcvjs/smk-tunas-pati-rev-training/main/RE-Lab.zip) | Extract the whole archive. Open `A7/lab.html` and compare R0 with R1. |

## First round: fill one blank

Choose a candidate before running the file. Replace `?` with one character. The question mark marks the blank and is not part of the input.

- **Station:** `TUBS?` reaches station 8 before the last step. The columns U, T, S, B lead to 7, 9, 1, 0 respectively. Pick the direction that reaches station 9.
- **Ticket:** `PATIKOT?` is missing the last character. The checker compares it with index 3 of `TOPAKATI`. Count from zero.
- **Password:** `strings muatan.elf | grep hello` finds only the first eight letters, `hello_ru`. The rest is a number in the checker. Open it in IDA, click the number and press **R**, then read it from the right.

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
./muatan.elf
./muatan.elf hello
```

`Rute salah` means wrong route. `Tiket tidak cocok` means the ticket does not match. `Password salah` means wrong password. `Masukkan password` means enter the password: the Rust program crashes on purpose when you run it without one.

For each task, write down the input, the address or line that decides the result, and what you expect to happen if you change one character. Full solutions are optional.

## Find names in Go and Rust

In Linux or WSL, use [Redress](https://github.com/goretk/redress) and [GoReSym](https://github.com/mandiant/GoReSym) for the Go file. `redress source` lists files and line ranges, not the original source. Find the two functions in package `main`, then jump to their `StartVA` addresses in IDA with **G**.

```sh
redress info tiket.elf
redress source tiket.elf
GoReSym -human tiket.elf
```

For Rust, use `nm` from binutils and [rustfilt](https://github.com/rust-lang/rustc-demangle/tree/main/crates/rustfilt). Compare the last two lines of commands. What does rustfilt need in order to work?

```sh
nm muatan.elf
nm muatan-names.elf | grep muatan
nm muatan-names.elf | grep muatan | rustfilt
```

## Pati Pass: static challenge

Open `PatiPass.apk` in [JADX](https://github.com/skylot/jadx). No phone is necessary. In AndroidManifest.xml find the launcher alias and follow `targetActivity`. You can also decode the manifest with [Apktool](https://apktool.org/) using `apktool d -s PatiPass.apk -o manifest`. Follow **Add stamp** to the counter. Read `render` and predict which exact count displays a flag. Submit the comparison, the flag and what happens one stamp later.

## Pati Pass: observation challenge

Extract `Pati-Lab.zip`. Use the class emulator with Frida running or do the offline version. The APK is identical to the separate download. No personal phone or account is needed.

1. On the prepared emulator, install with `adb install -r PatiPass.apk`. Open **Pati Pass**. Check that `frida-ps -Ua` lists `id.tunas.pati`.
2. In the extracted folder run `frida -U -N id.tunas.pati -l observe.js`. Wait for “Watching Pati Pass”. The script observes this training app without changing its results.
3. Tap **Reset → Add stamp → Reprint pass → Add stamp**. Record the four values. Which pair of actions gives the same value? Explain why using the methods in JADX. Type `exit` to detach.
4. Offline: predict the sequence from `captures/jadx.png`, then check `captures/frida.png` and `captures/pati-reprint.png`.

**Teacher setup:** Use a disposable AOSP userdebug emulator with no personal data and only that emulator connected. The captures used Android 17 x86_64, `frida==17.32.2` and `frida-tools==14.13.2` in a Python virtual environment. Follow [Frida’s Android setup](https://frida.re/docs/android/) with the [matching server release](https://github.com/frida/frida/releases/tag/17.32.2) for the emulator ABI. Check `adb devices`, `frida --version` and `frida-ps -Ua` before class. If the emulator does not support the server, use the included recording. Discard the temporary emulator after class.
