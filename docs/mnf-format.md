# The `.mnf` firmware container

Derived from inspecting firmware files downloaded from Arturia. The format is simple and
undocumented; this is a description of what was observed, not a specification published by
Arturia.

## Container

A `.mnf` file is a **zip archive**, with entries stored uncompressed (`Stored`, 0% in
`unzip -v`), containing:

```
info.json
<one or more>.bin
```

No signature or encryption wrapper is visible at the archive level; that says nothing about
whether the images are authenticated by the bootloader.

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
| 0 | `main_CM4` | main application core |
| 1 | `main_CM7` | second core of the same dual-core microcontroller |
| 2 | `fx` | effects/DSP microcontroller |
| 3 | `ui_screen` | display |
| 4 | `ui_matrix` | front-panel button/LED matrix |
| 5 | `ui_ribbon` | ribbon controller |
| 6 | `ui_kbd` | keybed scan |

The `main_*` images are the two cores of a dual-core ARM part; the remainder are separate
microcontrollers. Role attributions for 3–6 are from the filenames and relative sizes alone. The
main cores are distinguishable in another way: the M4 image carries most of the package's
device-facing vocabulary, while the M7 image carries almost none, which is consistent with the M4
being the application and the M7 being a supporting core.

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
- six of the seven images contain a build stamp near their end, stored as **null-terminated
  fragments** which reassemble to `build version : <status> at <HH:MM:SS> the <Mon DD YYYY>`;
  `main_CM4` has no build stamp and instead contains the literal version string (`5.0.1.2787`),
  which held for every package checked (1.1.0 through 5.0.1);
- five images end with a single non-zero word in SRAM (`0x2000xxxx`), consistent with an initial
  stack pointer; `main_CM4` and `main_CM7` end with zeros;
- addresses in the flash region (`0x08xxxxxx`) appear close to the trailing strings, but their
  meaning is not established.

Because the build stamp is split across fragments, a plain string search finds `build version` but
not the value; parse the fragments, or search for the version string in `main_CM4`.

The exact header/trailer framing was not determined, and is not needed to flash: the updater
writes these files verbatim.

## Stability across releases

Eight published packages were inspected, spanning 2022-11-21 to 2026-09-29:

| release | date | entries | compression | `info.json` | `method` | `image_num` | peripheral versions |
|---|---|---|---|---|---|---|---|
| 1.1.0.1080 | 2022-11-21 | 8 | `Stored` | 1066 | `dfu` | 0–6 | 1.0.0 |
| 2.0.0.1478 | 2023-12-07 | 8 | `Stored` | 1066 | `dfu` | 0–6 | 1.0.0 |
| 2.0.0.1634 | 2024-04-19 | 8 | `Stored` | 1066 | `dfu` | 0–6 | 1.0.0 |
| 3.0.0.1959 | 2024-12-09 | 8 | `Stored` | 1066 | `dfu` | 0–6 | 1.0.0 |
| 4.0.0.2177 | 2025-04-30 | 8 | `Stored` | 1066 | `dfu` | 0–6 | 1.0.0 |
| 4.0.1.2229 | 2025-06-18 | 8 | `Stored` | 1066 | `dfu` | 0–6 | 1.0.0 |
| 5.0.0.2765 | 2026-09-10 | 8 | `Stored` | 1066 | `dfu` | 0–6 | 1.0.0 |
| 5.0.1.2787 | 2026-09-29 | 8 | `Stored` | 1066 | `dfu` | 0–6 | 1.0.0 |

Nothing structural changed in almost four years: same archive layout, an `info.json` schema of
identical size, the same seven roles in the same order, and `method: dfu` every time. Image sizes
are not monotonic — `ui_screen` shrank from 173,372 bytes in 4.0.1 to 165,704 in 5.0.0 — so nothing
should be inferred from them.

### Two builds of 2.0.0

`2.0.0.1478` and `2.0.0.1634` share a `version_number` yet are four months apart and differ in
content: a delta against the later build is 5.4% of `main_CM4` and 7.4% of `ui_ribbon`, while the
other five images differ only in their build stamps. A rebuild can therefore change content without
changing the visible version, which is another reason to match on `info.json` rather than on a
filename or the version the synth reports.

### Comparing releases

Raw differing-byte counts overstate changes whenever an image's size changes, because an insertion
shifts everything after it. Between the two 2.0.0 builds, `main_CM4` differs at 545,824 of 608,480
byte positions but a delta encoding of the same pair is only 32,741 bytes (5.4%). Compare same-sized
images only, or use a delta encoder.

What this means for tooling:

- read `version_number` and the image list from `info.json`; archive filenames vary across releases
  (`MiniFreak_Firmware_Update_1_1_0_1080.mnf`, `minifreak__2_0_0_1634.mnf`,
  `minifreak__3_0_0_1959_0.mnf`, `minifreak__5_0_1.mnf`) and are not a reliable version indicator;
- check `method` and refuse unknown values rather than assuming `dfu`;
- do not hardcode seven images or their roles, even though every package checked has exactly that.

## Version semantics

`version_number` is the **main** firmware version, and it is what the synth displays. Peripheral
images are versioned independently and stayed at `1.0.0` in every package checked (1.1.0 through
5.0.1).

The build number changes on every release even where no peripheral code changed, because the
images that carry a build stamp embed a timestamp, and `main_CM4` carries the version string.
Comparing 5.0.0.2765 with 5.0.1.2787 byte-for-byte:

| image | differing bytes |
|---|---|
| `main_CM4` | 77,741 ¹ |
| `main_CM7` | 9 |
| `fx` | 10 |
| `ui_screen` | 9 |
| `ui_matrix` | 10 |
| `ui_ribbon` | 10 |
| `ui_kbd` | 10 |

The small counts are the timestamp strings in the build stamps, and the sizes of those five images
are identical between the two releases, so those counts are exact. The substantive change in that
release was confined to the main M4 image.

¹ `main_CM4` grew by 32 bytes, so this count is inflated by the shift; a delta encoding of the
same pair is 19,682 bytes (3.1%).

## Handling

Firmware images are Arturia's. Do not redistribute them, and do not embed them in tooling: a
firmware tool should take a `.mnf` supplied by the user.
