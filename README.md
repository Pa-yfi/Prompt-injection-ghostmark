# Ghostmark

![Topic](https://img.shields.io/badge/topic-text%20steganography-6f42c1)
![Scope](https://img.shields.io/badge/scope-defensive%20only-2ea44f)
![Status](https://img.shields.io/badge/status-concept%20study-blue)

Invisible marks for text you own. Ghostmark is a concept study in hiding machine readable markers inside documents; markers a human reader cannot see, but a tool reading the raw text can recover. The goal is provenance and leak tracing on your own files, plus an academic integrity tripwire; it is not an adversarial toolkit. See [Ethics and scope](#ethics-and-scope).

---

## Table of contents

1. [Why Ghostmark exists](#why-ghostmark-exists)
2. [Core idea](#core-idea)
3. [How steganography differs from its neighbours](#how-steganography-differs-from-its-neighbours)
4. [Technique taxonomy](#technique-taxonomy)
5. [Technique 1: zero width Unicode encoding](#technique-1-zero-width-unicode-encoding)
6. [Technique 2: tiny near white text](#technique-2-tiny-near-white-text)
7. [Technique 3: space colour encoding](#technique-3-space-colour-encoding)
8. [Data density at a glance](#data-density-at-a-glance)
9. [Trade off analysis](#trade-off-analysis)
10. [Hardening: crypto plus error correction](#hardening-crypto-plus-error-correction)
11. [Operating modes](#operating-modes)
12. [Detection and defense](#detection-and-defense)
13. [Ethics and scope](#ethics-and-scope)
14. [References](#references)

---

## Why Ghostmark exists

The project started from a real event. A submitted Word document contained a hidden binary marker; one point text in near white (#F2F2F2) padded with zero width characters. To the eye the page looked clean; the marker sat there in plain data.

That raised two useful questions. First, how do you detect a marker like this so a reviewer is not fooled. Second, how do you place your own marker so you can prove authorship or trace a leak later. Ghostmark documents both sides.

---

## Core idea

A steganographic message has three parts.

| Part | Meaning | Example |
| --- | --- | --- |
| Carrier | The visible text that hosts the payload | A normal paragraph or a filename |
| Payload | The hidden bits you want to carry | An author id, a hash, a short note |
| Channel | The mechanism that hides bits in the carrier | Zero width characters between letters |

The pipeline that turns a payload into hidden text:

```mermaid
flowchart TD
    A[Secret payload] --> B[Convert to bits]
    B --> C{Choose encoding scheme}
    C --> D[Map bits to invisible symbols]
    E[Carrier text] --> F[Weave symbols between characters]
    D --> F
    F --> G[Stego text looks identical to the original]
```

---

## How steganography differs from its neighbours

These three ideas are often confused. They solve different problems and combine well.

| Property | Cryptography | Watermarking | Steganography |
| --- | --- | --- | --- |
| Hides the content | Yes | No | Yes |
| Hides that a message exists | No | No | Yes |
| Survives casual copy and paste | Not relevant | Sometimes | Sometimes |
| Typical goal | Confidentiality | Ownership proof | Covert marking |
| Ghostmark uses it | As an optional layer | As a primary use case | As the delivery method |

Ghostmark leans on all three; steganography carries the bits, watermarking is the intent, cryptography and error correction harden the result.

---

## Technique taxonomy

```mermaid
mindmap
  root((Ghostmark))
    Zero width Unicode
      Presence count
      Grouping by run length
      Offset parity
      Multi symbol alphabet
    Near white text
      One point font
      Colour matched to background
    Space colour
      RGB stored per space
    Hardening
      Encryption
      Error correction
      Interleaving
```

Three delivery techniques sit at the centre. Each is described below, then compared for density, robustness and detectability.

---

## Technique 1: zero width Unicode encoding

Zero width characters take no visible space. Inserted between normal letters they carry bits while the sentence still reads normally.

### Characters used

| Code point | Name | Short label |
| --- | --- | --- |
| U+200B | Zero width space | ZWSP |
| U+200C | Zero width non joiner | ZWNJ |
| U+200D | Zero width joiner | ZWJ |
| U+2060 | Word joiner | WJ |
| U+FEFF | Zero width no break space (byte order mark) | BOM |

### Bit encoding schemes

There is no single way to map bits onto these characters. The scheme sets your density and how fragile the result is. Several options:

| Scheme | Encodes a 0 | Encodes a 1 | Density | Note |
| --- | --- | --- | --- | --- |
| Presence count | Single zero width character | Two zero width characters | 1 bit per slot | Simple; easy to detect by counting |
| Grouping by run length | Marker after one letter | Marker after two letters | 1 bit per slot | Spacing pattern carries the bit |
| Offset parity | Marker at an even character offset | Marker at an odd character offset | 1 bit per slot | Offset counted from the start of the block |
| Multi symbol alphabet | Two bits map to four distinct symbols | Two bits map to four distinct symbols | 2 bits per slot | Higher density; needs a clean symbol set |

The multi symbol idea generalises. With four separate zero width characters you get a four symbol alphabet, so each slot carries two bits. Widen the alphabet and the density rises again, at the cost of easier detection.

### How it reads on the wire

```text
H e l l o
 ^   ^ ^      <- invisible symbols sit in these gaps
```

The gaps hold the payload; the word still spells Hello.

---

## Technique 2: tiny near white text

Instead of invisible characters, hide visible characters that are almost impossible to see. Set the font to one point and the colour to the page background, for example #F2F2F2 on white. The glyphs are technically on the page but blend in.

| Aspect | Behaviour |
| --- | --- |
| To the eye | Effectively blank at normal zoom |
| Under select all | Highlights and becomes visible |
| On a coloured background | Can suddenly show |
| In plain text extraction | The characters survive as normal text |

This is the technique behind the original submitted document that inspired the project.

---

## Technique 3: space colour encoding

A space is a non printing character; it shows no ink whether on screen or in print. In a rich text format you can still set the colour of that space. Colour is three bytes of red, green and blue, so a single coloured space can carry 24 bits.

```mermaid
flowchart LR
    P[3 payload bytes] --> R[Red channel]
    P --> G[Green channel]
    P --> B[Blue channel]
    R --> S[One coloured space]
    G --> S
    B --> S
    S --> T[24 bits hidden, no visible ink]
```

This is the densest text technique here, but it only survives in formats that preserve per character colour.

---

## Data density at a glance

Bits carried per unit of carrier:

```text
Offset parity zero width      1 bit/char   |#
Presence count zero width     1 bit/char   |#
Multi symbol (4 symbols)      2 bit/char   |##
Space colour                  24 bit/space |########################
```

| Technique | Bits per unit | Carrier unit |
| --- | --- | --- |
| Zero width, single bit schemes | 1 | Character slot |
| Zero width, multi symbol | 2 or more | Character slot |
| Space colour | 24 | Space |

Higher density is attractive, yet density trades against robustness and detectability; the next section shows that balance.

---

## Trade off analysis

Every technique balances three forces:

* **Detection resistance:** how hard it is for a tool or a careful human to notice something is hidden.
* **Robustness:** how well the payload survives editing, reformatting or conversion to another form.
* **Overhead:** how much the payload grows the file.

| Technique | Detection resistance | Robustness | Overhead |
| --- | --- | --- | --- |
| Zero width Unicode | Medium; invisible to the eye, but trivial for a raw byte scan, and removed by Unicode normalisation | Low to medium; often survives copy and paste, dies on normalisation or retyping | Low; a few bytes per bit |
| Tiny near white text | Medium; hidden until select all, a background change or some prints | Medium; survives format preserving copies, dies on plain text extraction that drops styling | Low |
| Space colour | High; truly no visible ink | Low; needs a rich format that keeps colour, dies on plain text and many converters | Very low per bit, but demands a rich format |

Plotted against detection resistance and robustness:

```mermaid
quadrantChart
    title Where each technique lands
    x-axis Low detection resistance --> High detection resistance
    y-axis Low robustness --> High robustness
    quadrant-1 Ideal covert channel
    quadrant-2 Robust but visible
    quadrant-3 Weak
    quadrant-4 Covert but fragile
    Zero width Unicode: [0.45, 0.5]
    Near white text: [0.4, 0.55]
    Space colour: [0.8, 0.25]
```

No single technique reaches the ideal corner alone; combining techniques and hardening the payload is how you close the gap.

---

## Hardening: crypto plus error correction

A raw marker is fragile and readable by anyone who finds it. Two layers fix that.

* **Encryption** keeps the marker secret even if someone spots it. A finder learns that bits exist, not what they say.
* **Error correction (ECC)** lets the payload survive damage. Reed Solomon or Hamming style codes add redundancy so a partly edited document still decodes; interleaving spreads each byte across the carrier so a local edit does not wipe a whole field.

Layered pipeline:

```mermaid
flowchart LR
    S[Secret marker] --> C[Compress]
    C --> E[Encrypt]
    E --> R[Add error correction]
    R --> I[Interleave]
    I --> M[Map to invisible symbols]
    M --> O[Robust, secure stego output]
```

Using several delivery techniques at once, on top of encryption and error correction, is what turns a toy marker into a resilient covert channel.

---

## Operating modes

Ghostmark thinks in the same modes as a general invisible text tool.

| Mode | Purpose | Input | Output |
| --- | --- | --- | --- |
| Encode | Hide a payload inside visible carrier text | Carrier plus secret | Stego text |
| Decode | Recover a payload from stego text | Stego text | Secret |
| Pure Invisible | Emit the payload as invisible characters only, with no visible carrier | Secret | Invisible only string |
| Watermark | Embed a provenance or identity marker | Document plus id | Marked document |
| Inspector | Scan text for hidden characters and reveal them | Any text | Report of what is hidden |

Inspector is the defensive heart of the project; it is how you catch a marker you did not place.

---

## Detection and defense

The same trick that marks a document can smuggle text past a human reviewer. Invisible characters are read by machines even when a person sees nothing; a spellchecker, a search index or a language model will still consume them. That is why detection matters as much as marking.

### How to detect hidden text

| Method | What it catches |
| --- | --- |
| Raw byte or hex view | Any non visible code point sitting between letters |
| Unicode category scan | Characters in the format and invisible categories |
| Invisible character count | An unusual number of zero width symbols in ordinary prose |
| Normalise and diff | Text that changes after normalisation is carrying formatting tricks |
| Select all and inspect styling | One point or background coloured runs of text |

```mermaid
flowchart TD
    IN[Incoming text] --> SCAN[Scan for invisible characters]
    SCAN --> Q{Hidden run found?}
    Q -- No --> CLEAN[Treat as clean]
    Q -- Yes --> EX[Extract symbol sequence]
    EX --> DE[De interleave and correct errors]
    DE --> DC[Decrypt if keyed]
    DC --> OUT[Recovered marker or flag]
```

### Defensive guidance

* Normalise text before you trust it, then strip characters in the invisible and format categories.
* Flag and log any document that carries a hidden run; treat a surprise marker as suspicious until explained.
* When text flows into an automated system that acts on instructions, sanitise it first; a hidden run of characters is a known input hygiene gap, not a novelty.

The takeaway is symmetry. Understanding how a marker is placed is exactly what lets you strip or expose one.

---

## Ethics and scope

Ghostmark is strictly defensive.

* Mark only documents you own or are authorised to mark.
* Intended uses are provenance, leak tracing and an academic integrity tripwire on your own work.
* This project is not an adversarial prompt injection toolkit and is not intended to smuggle instructions or content past anyone.
* Follow the law and the rules of any platform you touch.

If a technique here helps you detect a hidden marker, that is the point. If it tempts you to hide something you should not, that is out of scope.

---

## References

* Steganography, overview and history: https://en.wikipedia.org/wiki/Steganography
* Unicode zero width and format characters, in the Unicode Character Database.
* Invisible text generator, a reference tool for the modes above: https://monocalc.com/tool/encode_decode/invisible_text_generator
