# The `.mnf` firmware container

Derived from inspecting firmware files downloaded from Arturia. The format is simple and
undocumented; this is a description of what was observed, not a specification published by
Arturia.

## Container

A `.mnf` file is a **zip archive**, entries stored uncompressed, containing:

```
info.json
<one or more>.bin
```

There is no encryption, no signature block visible in the archive structure, and no compression.

## `info.json`

```json
{
    "version_number": "5.0.1.2787",
    "date": "2026_09_29",
    "vendorid": "0x1C75",
    "productid": "0x0602",
    "method": "dfu",
    "images": [
        { "image_num": 0, "file_name": "minifreak_main_CM4__fw5_0_1_2787__2026_09_29.bin" }
    ]
}
```

| field | meaning |
|---|---|
| `version_number` | firmware version as shown by the synth, four components |
| `date` | release date, `YYYY_MM_DD` |
| `vendorid`, `productid` | USB identifiers of the target device |
| `method` | update transport; `dfu` for the MiniFreak |
| `images` | ordered list of `image_num` and `file_name` |

`image_num` is the index used by the updater's image-select request; see
[`protocol.md`](protocol.md). The order of `images` matches the order images are written.

## Images

A full package for the MiniFreak contains seven images:

| `image_num` | component | role (inferred from name and size) |
|---|---|---|
| 0 | `main_CM4` | the application: audio, MIDI, modulation matrix, keybed handling |
| 1 | `main_CM7` | secondary core of the same dual-core microcontroller |
| 2 | `fx` | effects/DSP microcontroller |
| 3 | `ui_screen` | display |
| 4 | `ui_matrix` | front-panel button/LED matrix |
| 5 | `ui_ribbon` | ribbon controller |
| 6 | `ui_kbd` | keybed scan |

The `main_*` images are the two cores of a dual-core ARM part; the remainder are separate
microcontrollers. Role attributions for 3–6 are from the filenames and relative sizes, not from
the firmware itself.

## File naming

```
minifreak_<component>__fw<major>_<minor>_<patch>_<build>__<date>.bin
```

The `main_*` images carry the package's own version (`fw5_0_1_2787`), while the peripheral images
report their own version (`fw1_0_0_2787`) and share the package's build number and date.

## Image contents

Each `.bin` is raw ARM Thumb code for its microcontroller, not a flat memory dump with a standard
container header:

- the first 8 bytes are two 32-bit words, whose meaning is not established;
- each image embeds an ASCII build stamp near its end, of the form
  `build version : Unknown at <HH:MM:SS> the <Mon DD YYYY>`;
- each image ends with what appears to be a single entry/stack word after zero padding
  (for example an address in the `0x08xxxxxx` flash region).

The exact header/trailer framing was not determined, and is not needed to flash: the updater
writes these files verbatim.

## Version semantics

`version_number` is the **main** firmware version, and it is what the synth displays. Peripheral
images are versioned independently and may stay at `1.0.0` across several main releases.

The build number changes on every release even where no peripheral code changed, because each
image embeds a build timestamp. Comparing 5.0.0.2765 with 5.0.1.2787 byte-for-byte:

| image | differing bytes |
|---|---|
| `main_CM4` | 77,741 |
| `main_CM7` | 9 |
| `fx` | 10 |
| `ui_screen` | 9 |
| `ui_matrix` | 10 |
| `ui_ribbon` | 10 |
| `ui_kbd` | 10 |

The small counts are the timestamp strings in the build stamps; the substantive change in that
release was confined to the main M4 image.

## Handling

Firmware images are Arturia's. Do not redistribute them, and do not embed them in tooling: a
firmware tool should take a `.mnf` supplied by the user.
