# Legal and provenance

This repository documents, and will implement, interoperability with Arturia's MiniFreak. This file
records how that knowledge was obtained, what is deliberately not included, and what the project
does and does not claim.

It is not legal advice.

## How the information was derived

Everything documented here comes from material that is either public or observable from outside the
device:

- the USB traffic a normal firmware update puts on the wire, captured passively with `usbmon`;
- the USB descriptors the device itself reports (`lsusb -v`);
- the public USB Device Firmware Upgrade (DFU) 1.1 specification;
- `.mnf` firmware containers that Arturia distributes publicly, inspected as zip archives.

No Arturia software was decompiled or disassembled. No Arturia binary, firmware image, key, serial
number, or metadata extracted from a binary is included in, or required by, this repository.
Firmware files must be supplied by the user.

Each document records what it was derived from and when; see the Method sections in
[`docs/protocol.md`](docs/protocol.md) and [`docs/mnf-format.md`](docs/mnf-format.md). Keep that
convention: dated, tool-named provenance is what makes a claim checkable.

## No protection was circumvented

The update payloads are the raw image files from the `.mnf` container: no encryption, no
compression, and no signature check was reversed or bypassed. This is observation of a protocol the
device already speaks in the clear, not circumvention of a technological protection measure.

## What this repository will never contain

- firmware images (`.mnf`, `.bin`) — those are Arturia's to distribute; supply your own;
- Arturia binaries, installers, or data extracted from them;
- raw USB captures, which can contain device serial numbers and host details.

`.gitignore` excludes all of these. Treat that as a requirement, not a convenience.

## Trademarks

"Arturia" and "MiniFreak" are trademarks of their owners. They are used here only to say what this
software works with. This project is not affiliated with, authorised by, or endorsed by Arturia,
and it ships no Arturia logos or branding.

## Risk

Flashing firmware can leave a device unusable until it is recovered from its bootloader; see the
recovery notes in [`docs/protocol.md`](docs/protocol.md). The software is provided without warranty,
as stated in [`LICENSE`](LICENSE). Flashing may also affect the device's warranty.

## Contributions

Contributions follow the same rules: derive behaviour from observation or public documentation,
never from decompiled or modified Arturia software, leaked material, or extracted firmware. See
[`CONTRIBUTING.md`](CONTRIBUTING.md).
