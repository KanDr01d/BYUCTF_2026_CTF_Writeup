# Inception — Writeup

**Category:** Misc  
**Points:** 104  
**Author:** The Camel  

> I found this weird file on my computer. I tried opening it, but there were some problems.

We get a single download named `inception` with no extension. The description hints that “opening it” is not straightforward—worth treating as a file-format puzzle, not a normal image or document.

![Challenge description](intro_info.png)

---

## Step 1 — Identify the file type

The first thing to run is **Detect It Easy** on `inception`. It reports a valid **PNG**, but also extra binary data and an embedded **ZIP** starting at offset `0x0337` (Zip 2.0, one file inside). The image is 273×160, 256 colors.

![Detect It Easy — PNG with embedded Zip at 0x0337](1.png)

So this is not “just a PNG.” There is trailing payload after the image data—exactly the kind of thing the challenge title (*Inception*) is nudging at.

---

## Step 2 — Strings / structure

A strings view (e.g. in a binary analysis tool) on the same file fills in the rest of the layout. After the usual PNG `IDAT` chunks you see `data.bin` and a **`PK`** signature (ZIP). Further on, a full **`%PDF-1.4`** structure appears—objects, `xref`, `%%EOF`.

![Strings — PNG chunks, PK / ZIP, then PDF](2.png)

One file on disk, three formats concatenated: **PNG → ZIP → PDF**.

---

## Step 3 — Flag part 1 (PNG)

Carve or copy out the PNG portion (bytes up through the end of the PNG, before the `PK` header), save it as something like `inception.png`, and open it in an image viewer. Paint.NET (or any editor) is enough here.

![Flag part 1 visible in the PNG](3.png)

The image labels itself **“flag part 1”** and shows the first segment of the flag in the pixels. No heavy stego step required if the text is already visible at normal zoom.

---

## Step 4 — Extract the ZIP

From offset `0x0337`, or by carving from the `PK\x03\x04` magic bytes, extract the embedded archive. WinRAR (or `7z` / `unzip`) shows a small ZIP—**`inception.zip`** in the screenshot—with a single member:

![WinRAR — inception.zip containing data.bin](4.png)

| Name       | Size | Notes      |
|------------|------|------------|
| `data.bin` | 86 B | plain text |

Extract `data.bin` for the next step.

---

## Step 5 — Flag part 2 (`data.bin`)

Open `data.bin` in a text editor.

![Flag part 2 in data.bin](5.png)

It is labeled **“flag part 2”** between separator lines—the middle piece of the flag.

---

## Step 6 — Flag part 3 (PDF)

Carve or split out the PDF (from `%PDF-1.4` through `%%EOF`) and open it in a PDF reader.

![Flag part 3 in inception.pdf](6.png)

The document is labeled **“flag part 3”** and holds the closing segment of the flag.

---

## How the file is laid out

```text
┌─────────────────────────────────────┐
│  PNG (viewable image, flag part 1)  │
├─────────────────────────────────────┤
│  ZIP → data.bin (flag part 2)       │  ← offset ~0x337
├─────────────────────────────────────┤
│  PDF (flag part 3)                  │
└─────────────────────────────────────┘
        single file: "inception"
```

Read the three parts in order (image → `data.bin` → PDF) and concatenate them.

---

## Tools used

- [Detect It Easy](https://github.com/horsicq/Detect-It-Easy) — format / embedded archive detection  
- Binary / strings view — PDF and `PK` signatures  
- Paint.NET — view the PNG layer  
- WinRAR (or `7z`, `unzip`) — extract `data.bin`  
- Text editor — read `data.bin`  
- ONLYOFFICE / any PDF reader — read the PDF layer  

---

## Takeaways

- Extensionless or “broken” files are often **polyglots** or **file concatenation**.
- Always check for **trailing data** after a valid image (`IEND`), and scan for **`PK`** (ZIP) and **`%PDF`** magic bytes.
- DIE, `binwalk`, `foremost`, or a hex editor are enough to split layers without guessing.

---

## Flag

`byuctf{wh4t_th3_fr3ak}`
