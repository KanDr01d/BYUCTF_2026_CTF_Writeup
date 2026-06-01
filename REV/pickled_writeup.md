# Pickled — BYUCTF 2026 (REV)

**Challenge:** *I turned my ELF binary into a pickle, Morty!*  

---

## Overview

You are given a single text file, `pickled.txt`, containing tens of thousands of space-separated words: only `rick` and `pickle`. The goal is to recover the hidden ELF and read the flag.

---

## Reconnaissance

The file is one long line (~425 KB) with no newlines:

```
rick rick rick pickle pickle rick rick rick ...
```

Quick stats:


| Property     | Value                                                 |
| ------------ | ----------------------------------------------------- |
| Tokens       | 68,032                                                |
| Unique words | `rick`, `pickle`                                      |
| Token length | 8 bits each → 68,032 ÷ 8 = **8,504 bytes** of payload |


So the natural first hypothesis is **binary steganography**: each word is one bit.

---

## Layer 1 — Words to bytes

Assign bits (MSB-first within each byte):


| Word     | Bit |
| -------- | --- |
| `rick`   | `0` |
| `pickle` | `1` |


```python
words = open("pickled.txt").read().split()
raw = bytes(
    int("".join("1" if w == "pickle" else "0" for w in words[i : i + 8]), 2)
    for i in range(0, len(words), 8)
    if len(words[i : i + 8]) == 8
)
```

The result is **not** a valid ELF or Python pickle. The first bytes look like `\x18"+\x21...` and `strings` on the blob is dominated by the letter `g`.

---

## Layer 2 — Notice the “g”

Almost every decoded byte is `0x67` — ASCII `**g`**:

```
Byte value 0x67 appears ~98% of the time (8370 / 8504 bytes).
```

That is too skewed to be real machine code or pickle opcodes. The sensible interpretation: `**0x67` is a padding / carrier value**, and the real data is hidden in the *differences* from that constant.

Try XORing every byte with `0x67`:

```python
elf = bytes(b ^ 0x67 for b in raw)
```

Immediately:

```
7f 45 4c 46 02 01 01 00  ...   →  \x7fELF
```

You have recovered a **64-bit ELF** (8,504 bytes — a small static binary).

---

## Layer 3 — Extract the flag

The flag is stored in plain text in the binary’s read-only data. Search strings on the XOR-decoded file:

```bash
strings pickled.elf | grep byuctf
```

Or in Python:

```python
import re
m = re.search(rb"byuctf\{[^}]+\}", elf)
print(m.group().decode())
```

**Flag:** `byuctf{1m_p1ckl3_r1111ck!}`

---

## Full solver

```python
#!/usr/bin/env python3
"""BYUCTF 2026 REV - Pickled"""

words = open("pickled.txt").read().split()

raw = bytes(
    int("".join("1" if w == "pickle" else "0" for w in words[i : i + 8]), 2)
    for i in range(0, len(words), 8)
    if len(words[i : i + 8]) == 8
)

elf = bytes(b ^ 0x67 for b in raw)
assert elf[:4] == b"\x7fELF"

import re
flag = re.search(rb"byuctf\{[^}]+\}", elf).group().decode()
print(flag)
```

Optional: write the ELF for further reversing in Ghidra/IDA:

```python
open("pickled.elf", "wb").write(elf)
```


---

## Summary


| Step | Operation                                 |
| ---- | ----------------------------------------- |
| 1    | `rick` → 0, `pickle` → 1, 8 bits per byte |
| 2    | XOR every byte with `0x67`                |
| 3    | Read `byuctf{...}` from the resulting ELF |


Two layers of “pickling”: first the binary was bit-encoded as Morty’s vocabulary, then the byte stream was XOR-masked with `g` (`0x67`) so the file looked like nonsense until you peeled one more layer off.