# Prior art: MicroFreak preset SysEx

Notes on [`astrodidge/community-microfreak-reader`](https://github.com/astrodidge/community-microfreak-reader),
a community fork of François Georgy's MicroFreak Reader. It reads presets from a MicroFreak over
MIDI SysEx and displays them in a browser/Electron app. The MiniFreak is the MicroFreak's successor,
so its preset protocol is a plausible starting point — but nothing here has been verified against a
MiniFreak, and the findings below are the *repository's* claims, not ours.

## What it is

- React/Electron app using the WebMIDI API; reads saved presets, cannot write them.
- Reads all 512 presets (4 banks of 128); selects a preset on the device by bank-select CC plus
  Program Change.
- Reverse-engineered; the README states no guarantee of accuracy. Actively updated (2026-04) for
  MicroFreak firmware 5.
- **No licence file.** Default copyright applies: read it for facts and ideas, do not copy code,
  fixtures or preset data out of it. Everything below is a description of behaviour, not an excerpt.

## SysEx framing

Arturia's manufacturer ID is `00 20 6B`. Requests are `F0 00 20 6B <6 bytes> F7`, with the payload
as 7-bit data. The second pair (`07 01`) is not explained by the project and is presumably a
product/family identifier — **the most likely thing to differ on the MiniFreak**.

| purpose | payload after manufacturer ID | notes |
|---|---|---|
| read name | `07 01 00 01 19 <bank> <preset> 00` | returns the preset's name |
| read header | `07 01 01 01 19 <bank> <preset> 01` | one per preset, before the blocks |
| read block *n* | `07 01 <n> 01 18 00` | `n` = 0…145 |

Each block request returns one 32-byte block. A full preset is **146 blocks of 32 bytes**
(4,672 packed bytes); the project reads 40 blocks for fast browsing and all 146 for a "deep" read,
because mod-matrix amounts and sequencer data live past block 40.

Preset addressing is `<bank> = floor(n / 128)` and `<preset> = n % 128`, 0-indexed.

## Payload encoding

The SysEx payload is **7-bit packed**: every group of 8 packed bytes carries 7 real bytes. The first
byte of each group is a flag; bits 0–6 of the flag are bit 7 of the following seven bytes, in
order. Unpack the whole flattened stream before interpreting anything — the project notes that
position-based reads drift by a byte per set flag bit, which is what pushed them to marker-anchored
decoding.

## Preset structure (as unpacked)

The stream is text-ish, with ASCII section markers followed by values:

```
<marker>c <tag> <LSB> <MSB>
```

The value is 16-bit little-endian (`MSB << 8 | LSB`), generally scaled to 0…32767 and sometimes
signed. Markers seen include `@#VCFDType`, `@#LFOEShape`, `@#EG1DMode`, `@#EG2DMode`,
`@#ArpFEnable`, `@#KbdEGlide`, `#VCODType`, with sub-markers such as `FCutoff`, `DRate`, `DSync`.
Because marker *text* is searched rather than fixed offsets, the decoder survives the several preset
formats in the wild.

`data[0][12]` in the packed stream is a **format marker**: seven values have been observed
(`0x0C`, `0x0D`, `0x0E`, `0x11`, `0x12`, `0x16`, `0x7F`), and factory presets re-serialise
differently when saved to a user slot. A project note ties it to the number of oscillator types the
firmware knew at save time, which is why the same logical preset can look different across firmware.

The **mod matrix** is the clearest worked example: a single `@#Co1` marker, then seven destinations
45 bytes apart, each holding five 8-byte source rows. A row is a five-byte ASCII source label plus
pad, LSB and MSB; the cell value is signed 16-bit little-endian as a fraction of 32768.

## Worth borrowing

- **Marker-anchored decoding over fixed offsets.** Offsets break when the format or firmware
  changes; searching for a marker does not. The MiniFreak's own `resources/` XML files describe
  parameters by offset, so the two approaches may not line up — but the lesson stands.
- **Unpack before you interpret.** 7-bit packing is a transport artefact; every offset is wrong
  until it is undone.
- **A reliability vocabulary.** Their `reverse-engineering/golden-rules.md` classifies findings as
  raw capture, processed, user-supplied, program-derived, or hypothesis, and refuses to build a
  strong claim on a weak one. That is the same discipline as the "Not established" sections in this
  repo, in more explicit form.

## What does not carry over

- The opcode bytes, the `07 01` pair, block count and block size are all **unverified for the
  MiniFreak**. MiniFreak is a different engine with additional oscillator types, a different preset
  count and its own firmware lineage.
- The parameter set, marker names and scaling are MicroFreak-specific. Do not assume `FCutoff` means
  the same thing, or exists, on the MiniFreak.
- Sequencer and mod-matrix layouts are MicroFreak-specific and differ between its own firmware
  versions.

## Cheapest experiment

Capture MiniFreak MIDI while the app loads and saves one preset: `aseqdump -p <client>:<port>` or
`amidi -d -p hw:X,Y,Z`, watching both directions. Compare against the table above — if the first
bytes after `F0` are `00 20 6B 07 0?`, the framing is shared and only the product byte and block
geometry need determining. If the MiniFreak instead answers with the offset-based structures implied
by its own `resources/` XML, this prior art is a dead end for presets and the MiniFreak needs its
own reverse engineering.

Better still, capture *both* a preset load and a preset save: the save path shows what the device
expects to receive, which is what a preset-writing tool needs.
