# MiniFreak firmware update protocol

Derived from passive observation of one firmware update (5.0.0.2765 → 5.0.1.2787), plus the
device's own USB descriptors. No disassembly was involved. See [Method](#method).

## Summary

The updater is a two-stage process:

1. the running synth is asked to reboot into its bootloader, over a single vendor request;
2. the bootloader takes a standard USB DFU 1.1 interface, with one vendor request per image to
   say which image is about to arrive.

Payloads are the raw contents of the `.mnf` container's images, unmodified, written in 64-byte
blocks.

## Device

The device is vendor `0x1c75`, product `0x0602`. In update mode it reports the product string
`Firmware Updater` and the descriptors below; the package's `info.json` names the same pair.

### Update mode ("Firmware Updater")

| | |
|---|---|
| product string | `Firmware Updater` |
| `bcdDevice` | `0x0000` |
| speed | full speed (12 Mbit/s) |
| power | self powered |

Two interfaces:

| interface | class | endpoints |
|---|---|---|
| 0 | `0xFF` vendor specific | bulk `0x83` IN, bulk `0x04` OUT, 64-byte packets |
| 1 | `0xFE` / `0x01` / `0x02` (DFU) | none — control transfers only, alternate setting 0 only |

The DFU functional descriptor reports:

```
bmAttributes     0x0B   download, upload, manifestation intolerant, will detach
wDetachTimeout   255 ms
wTransferSize    64     bytes
bcdDFUVersion    0x0110 USB DFU 1.1
```

This is plain USB DFU 1.1, not DfuSe, and there is a **single** alternate setting: images are not
selected by alternate setting. A BOS platform capability carrying the Microsoft OS 2.0 UUID
(`d8dd60df-4589-4cc7-9cd2-659d9e648a9f`) is present, consistent with Windows binding WinUSB to
interface 0 rather than a class driver.

## Request reference

All requests are control transfers. `bmRequestType` `0x21` is class, host-to-device, interface
recipient; `0xA1` is class, device-to-host.

| purpose | bmRequestType | bRequest | wValue | wIndex | wLength | data |
|---|---|---|---|---|---|---|
| enter bootloader | `0x21` | `0xF2` | 0 | 1 | 0 | — |
| select image | `0x21` | `0xF4` | image index, 0–6 | 0 | 0 | — |
| `DFU_DNLOAD` | `0x21` | `0x01` | block number, from 0 | 0 | 64 | 64 bytes |
| `DFU_GETSTATUS` | `0xA1` | `0x03` | 0 | 0 | 6 | — |
| finalise | `0x21` | `0xF3` | 0 | 0 | 0 | — |

`0xF2`, `0xF3` and `0xF4` carry no data and produced no observed response payload.

## Sequence

Observed timings from the capture, for the full 5.0.1 image set (~1.6 MB):

| t (s) | event |
|---|---|
| 18.3 | device that becomes the updater: `0xF2` (enter bootloader) ¹ |
| ~20 | device disappears |
| 22.1 | re-enumerates as `Firmware Updater`; `0xF4` wValue 0 |
| 115.7 | `0xF4` wValue 1 |
| 194.7 | `0xF4` wValue 2 |
| 273.3 | `0xF4` wValue 3 |
| 382.0 | `0xF4` wValue 4 |
| 427.2 | `0xF4` wValue 5 |
| 471.9 | `0xF4` wValue 6 |
| 499.4 | `0xF3` (finalise) |
| ~500 | device reboots; re-enumerates in normal mode |

Total ~8 minutes, dominated by 64-byte blocks with two status polls after each.

¹ Identified by timing: it stops at t≈20 s and the `Firmware Updater` appears at t≈22 s. Its
descriptors were not captured, so see [Not established](#not-established).

### Per image

```
0xF4 wValue = image index, wIndex 0
for block = 0 .. ceil(size / 64) - 1:
    DFU_DNLOAD wValue = block, wLength = min(64, remaining), 64-byte chunk of the image
    DFU_GETSTATUS
    DFU_GETSTATUS
DFU_DNLOAD wValue = ceil(size / 64), wLength 0     ← terminates the image
DFU_GETSTATUS
```

Status is polled **twice** after each data block and once after the terminating block; every poll
reported `dfuIDLE` with `No error condition`. The final data block is short when the image size is
not a multiple of 64 — observed final blocks of 48, 32, 16, 12 and 8 bytes. After the last image,
`0xF3` is issued and followed by one more status poll.

The extra block per image is exactly the terminating zero-length `DFU_DNLOAD`: block counts were
`ceil(size / 64) + 1` for all seven images.

## Payload framing

The bytes written are the image files exactly as they appear inside the `.mnf` container — no
per-image header, no encryption, no compression. Images are written in ascending `image_num`
order, 0 through 6; see [`mnf-format.md`](mnf-format.md) for what each one is.

This was checked across the whole update: 25,370 blocks carried data and every one matched the
corresponding file at offset `block * 64`. The seven remaining blocks are the zero-length
terminators.

One limitation: the capture was read through usbmon's text interface, which truncates every
transfer to 32 bytes by default (`DATA_DFL` in the kernel), whatever length the transfer reports.
Each 64-byte block is therefore recorded only in its first half, and the second half is unverified.
That is a property of the capture interface, not of the device or the block size: usbmon's binary
interface, behind `dumpcap`, `tshark` and Wireshark, stores the whole transfer up to `DATA_MAX`
(1024 bytes), so a pcapng capture would close the gap.

## Not established

These are the gaps a cleaner capture would close. Treat them as unknown rather than as defaults:

- **Error handling.** No stall, timeout, or `DFU_CLRSTATUS` was observed. Behaviour on a failed
  block, and what the bootloader does if `DFU_GETSTATUS` is not polled, is unknown.
- **Partial updates.** Whether a subset of images may be written, and whether `0xF3` is required
  after each image or only once at the end, is untested.
- **Full 64-byte equality.** Every block's first 32 bytes were verified against the files; the text
  capture does not contain the rest. See [Payload framing](#payload-framing).
- **Entry request attribution.** The `0xF2` request went to a device that re-enumerated as
  `Firmware Updater` about two seconds later, but that device's descriptors were not captured, so
  it is identified by timing rather than by vendor and product ID.
- **Vendor endpoint.** A single 1024-byte bulk read on interface 0's `0x83` endpoint was stalled
  (`-EPIPE`), and that endpoint saw no other traffic during the update. Whether it is ever used is
  unknown.
- **`DFU_UPLOAD`.** A `DFU_UPLOAD` of the DFU interface returns 3 bytes (`00 21 41`) and nothing
  else; it is not a readback path, so firmware on the device cannot be verified this way.
- **Response semantics.** Whether `0xF4`/`0xF3`/`0xF2` can fail, and how that is reported.

## Recovery

If an update fails part-way, the bootloader is still reachable: hold **Shift + Oct−** while
powering the synth on. It will enumerate as `Firmware Updater` and a matching `.mnf` can be
flashed again.

Keep the `.mnf` that matches the firmware currently on the device before attempting anything. A
release that Arturia still distributes can always be re-flashed; the exact state of the device
cannot be backed up, because the bootloader does not serve image data back over DFU.

## Method

- `.mnf` container inspected as a zip archive.
- Descriptors from `lsusb -v`.
- Traffic from a passive `usbmon` capture of the whole bus during an update, so that
  re-enumeration mid-update is captured too. It was read through usbmon's text interface, which
  truncates each transfer to 32 bytes; see [Payload framing](#payload-framing).
- Protocol inferred from request/response transcripts and the public USB DFU 1.1 specification.

The tail of the capture (t≈557 s onward) is normal-mode bulk traffic after the update — preset
synchronisation — and was not analysed here; it belongs to preset work, not the updater.

No Arturia binary was opened with a disassembler or decompiler. Where a behaviour could not be
confirmed from the capture, it is listed under [Not established](#not-established) rather than
stated.
