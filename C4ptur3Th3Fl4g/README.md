# c4ptur3-th3-fl4g

**Platform:** [TryHackMe — c4ptur3-th3-fl4g](https://tryhackme.com/room/c4ptur3th3fl4g)

**Category:** Cryptography / Steganography / Forensics

**Status:** Documented

![c4ptur3-th3-fl4g room banner and introduction on TryHackMe](./images/01-room-intro.png)

## Introduction & Objectives

> *"A beginner level CTF challenge"*

**c4ptur3-th3-fl4g** is a beginner-friendly CTF room organized into four tasks covering encoding/cipher decoding, audio spectrograms, image steganography, and file carving/forensics:

1. **Task 1 — Translation & Shifting** (10 decoding challenges)
2. **Task 2 — Spectrograms**
3. **Task 3 — Steganography**
4. **Task 4 — Security through obscurity**

---

## Tools Used

| Tool | Purpose |
| --- | --- |
| **CyberChef** | Decoding Binary, Base32, Base64, Hex, ROT13, ROT47, Morse Code, Decimal, and multi-layer recipes (with Magic Wand detection). |
| **SoX (`sox`)** | Generating a visual spectrogram PNG from a `.wav` audio file. |
| **Steganographic Decoder (`futureboy.us`)** | Extracting hidden text from a Steghide-compatible JPEG image. |
| **Binwalk (`binwalk`)** | Inspecting and carving embedded archives/files from a JPEG image. |
| **Strings (`strings`)** | Extracting printable ASCII text from the carved PNG file. |

---

## Task 1: Translation & Shifting

Task 1 presents ten encoded strings to translate, shift, or decode (case-sensitive).

![Task 1 Translation and Shifting overview](./images/02-task1-overview.png)

> **Tip:** In **CyberChef**, clicking the **Magic** wand icon (`From ...` suggestion) automatically detects likely encodings when you are unsure which operation to apply.

![CyberChef Magic Wand icon for automatic encoding detection](./images/03-cyberchef-magic-wand.png)

### 1.1 Leetspeak (`c4n y0u c4p7u23 7h3 f149?`)

Substituting common leetspeak numbers (`4→a`, `0→o`, `7→t`, `2→r`, `3→e`, `1→l`, `9→g`) translates the prompt directly (`[REDACTED]`).

![Task 1 Question 1 leetspeak challenge](./images/04-task1-q1-leetspeak.png)

### 1.2 Binary

Using CyberChef's **From Binary** (`Delimiter: Space`, `Byte Length: 8`) decoded the 8-bit ASCII bitstreams (`[REDACTED]`).

![CyberChef From Binary decoding](./images/05-task1-q2-binary.png)

### 1.3 Base32

Using **From Base32** (`Alphabet: A-Z2-7=`) decoded `MJQXGZJTGIQGS4ZAON2XAZLSEBRW63LNN5XCA2LOEBBVIRRHOM======` (`[REDACTED]`).

![CyberChef From Base32 decoding](./images/06-task1-q3-base32.png)

### 1.4 Base64

Using **From Base64** (`Alphabet: A-Za-z0-9+/=`) decoded `RWFjaCBCYXNlNjQgZGlnaXQgcmVwcmVzZW50cyBleGFjdGx5IDYgYml0cyBvZiBkYXRhLg==` (`[REDACTED]`).

![CyberChef From Base64 decoding](./images/07-task1-q4-base64.png)

### 1.5 Hexadecimal

Using **From Hex** (`Delimiter: Auto`) decoded `68 65 78 61 64 65 63 69 6d 61 6c 20 6f 72 20 62 61 73 65 31 36 3f` (`[REDACTED]`).

![CyberChef From Hex decoding](./images/08-task1-q5-hex.png)

### 1.6 ROT13

Using **ROT13** (`Amount: 13`, rotating uppercase and lowercase characters) decoded `Ebgngr zr 13 cynprf!` (`[REDACTED]`).

![CyberChef ROT13 decoding](./images/09-task1-q6-rot13.png)

### 1.7 ROT47

Using **ROT47** (`Amount: 47`) decoded `*@F DA:? >6 C:89E C@F?5 323J C:89E C@F?5 Wcf E:>6DX` (`[REDACTED]`).

![CyberChef ROT47 decoding](./images/10-task1-q7-rot47.png)

### 1.8 Morse Code

Using **From Morse Code** (`Letter delimiter: Space`, `Word delimiter: Line feed`) decoded the dots and dashes (`[REDACTED]`).

![CyberChef From Morse Code decoding](./images/11-task1-q8-morse.png)

### 1.9 Decimal (ASCII)

Using **From Decimal** (`Delimiter: Space`) decoded `85 110 112 97 99 107 32 116 104 105 115 32 66 67 68` (`[REDACTED]`).

![CyberChef From Decimal decoding](./images/12-task1-q9-decimal.png)

### 1.10 Multi-Layer Encoding

The final string required chaining five CyberChef operations in sequence:
1. **From Base64**
2. **From Morse Code** (`Space` / `Line feed`)
3. **From Binary** (`Space`, `8` bits)
4. **ROT47** (`47`)
5. **From Decimal** (`Space`)

This revealed the final decoded sentence (`[REDACTED]`).

![CyberChef multi-layer recipe decoding Task 1 Question 10](./images/13-task1-q10-multilayer.png)

---

## Task 2: Spectrograms

Task 2 provides an audio file (`thm.wav`) and asks for the hidden message inside its frequency spectrum.

![Task 2 Spectrograms overview](./images/14-task2-overview.png)

I used **SoX** (`sox`) to render a spectrogram image (`thm.png`) from `thm.wav`:

| Command | Purpose | Explanation |
| --- | --- | --- |
| `sox thm.wav -n spectrogram -o thm.png` | Generate audio spectrogram | `-n` specifies a null output audio device (no audio playback/conversion), `spectrogram` enables the spectrogram effect, and `-o thm.png` writes the resulting PNG image. |

![Generating spectrogram PNG with sox](./images/15-task2-sox-command.png)

Opening `thm.png` displayed the hidden message drawn across the frequency bands (`[REDACTED]`).

![Spectrogram image revealing the hidden message](./images/16-task2-spectrogram.png)

---

## Task 3: Steganography

Task 3 provides a JPEG image (`steg.jpg`) containing a concealed message.

![Task 3 Steganography overview](./images/17-task3-overview.png)

I uploaded `steg.jpg` to the online **Steganographic Decoder** (`futureboy.us/stegano/decinput.html`) with a blank password and `View raw output as MIME-type: text/plain`.

![Submitting steg.jpg to the Steganographic Decoder](./images/18-task3-stego-decoder.png)

Submitting the form returned the hidden text (`[REDACTED]`).

![Decoded steganography output](./images/19-task3-decoded.png)

---

## Task 4: Security through obscurity

Task 4 provides a JPEG file (`yea.jpg`) and asks for the first extracted filename/extension and the hidden text inside it.

![Task 4 Security through obscurity overview](./images/20-task4-overview.png)

I ran `binwalk -e yea.jpg` to scan for and extract embedded files.

| Command | Purpose | Explanation |
| --- | --- | --- |
| `binwalk -e yea.jpg` | Extract embedded files | `-e` automatically extracts known file signatures found inside `yea.jpg` into `_yea.jpg.extracted/`. |

![Running binwalk -e on yea.jpg](./images/21-task4-binwalk.png)

Opening `_yea.jpg.extracted` showed `122A7.rar`, `12385`, `12385.zlib`, and the extracted image (`[REDACTED]`).

![Extracted files inside _yea.jpg.extracted](./images/22-task4-extracted-files.png)

Finally, running `strings` on the extracted PNG revealed the hidden text (`[REDACTED]`).

![Running strings on the extracted PNG file](./images/23-task4-strings.png)

---

## Lessons Learned

- **Encoding Identification:** CyberChef's Magic Wand and chained recipes make it fast to peel back multi-layer encodings (Base64 → Morse → Binary → ROT47 → Decimal).
- **Audio & Image Steganography:** Hidden data is not limited to text or metadata—audio files can encode visual messages in spectrograms (`sox`), and images can hide payloads via Steghide or appended archives (`binwalk`).
- **Security Through Obscurity Is Not Security:** Simply hiding data inside another file format or encoding it multiple times does not protect it once inspected with standard analysis tools.

---

## Conclusion

By systematically applying CyberChef recipes, `sox` spectrogram analysis, Steghide decoding, `binwalk` extraction, and `strings`, all four tasks in **c4ptur3-th3-fl4g** were solved and documented.

---

## References

- [TryHackMe — c4ptur3-th3-fl4g](https://tryhackme.com/room/c4ptur3th3fl4g)
- [CyberChef — GCHQ](https://gchq.github.io/CyberChef/)
- [SoX — Sound eXchange Manual](https://sox.sourceforge.net/sox.html)
- [Binwalk Documentation](https://github.com/ReFirmLabs/binwalk)
