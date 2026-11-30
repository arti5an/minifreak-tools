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

Both modes enumerate as vendor `0x1c75`, product `0x0602`.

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
selected by alternate setting. A Microsoft OS 2.0 platform capability
(`d8dd60df-4589-4cc7-9cd2-659d9e648a9f`) is present on interface 0, which is how Windows binds
WinUSB to it.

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
| 18.3 | normal-mode device: `0xF2` (enter bootloader) |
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

Total ~8 minutes, dominated by 64-byte blocks with a status poll between each.

### Per image

```
0xF4  wValue = image index
      for block = 0 .. ceil(size / 64) - 1:
          DFU_DNLOAD wValue = block, 64 bytes of image[block*64 : block*64 + 64]
          DFU_GETSTATUS
      DFU_DNLOAD wValue = ceil(size / 64), wLength 0      ← terminates the image
```

The terminating zero-length `DFU_DNLOAD` is visible in the capture as exactly one extra block per
image, for every image. `DFU_GETSTATUS` is issued roughly twice per block and always reported
`dfuIDLE` with status `No error condition`.

## Payload framing

The bytes written are the image files exactly as they appear inside the `.mnf` container — no
per-image header, no encryption, no compression. Images are written in ascending `image_num`
order, 0 through 6; see [`mnf-format.md`](mnf-format.md) for what each one is.

## Not established

These are the gaps a cleaner capture would close. Treat them as unknown rather than as defaults:

- **Error handling.** No stall, timeout, or `DFU_CLRSTATUS` was observed. Behaviour on a failed
  block, and what the bootloader does if `DFU_GETSTATUS` is not polled, is unknown.
- **Partial updates.** Whether a subset of images may be written, and whether `0xF3` is required
  after each image or only once at the end, is untested.
- **Byte-exact payload equality.** Block counts and ordering are reliable, but the raw `usbmon`
  text capture lost part of each data line, so equality was only spot-checked. The first block of
  image 0 matches the corresponding file's opening bytes.
- **`DFU_UPLOAD`.** A `DFU_UPLOAD` of the DFU interface returns 3 bytes and nothing else; it is not
  a readback path, so firmware on the device cannot be verified this way.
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
  re-enumeration mid-update is captured too.
- Protocol inferred from request/response transcripts and the public USB DFU 1.1 specification.

No Arturia binary was opened with a disassembler or decompiler. Where a behaviour could not be
confirmed from the capture, it is listed under [Not established](#not-established) rather than
stated.
