# minifreak-tools

Native Linux tooling for the Arturia MiniFreak, starting with firmware updates.

**Status: protocol research.** This repository currently contains documentation only — the
updater's USB protocol and the firmware container format, derived from passive observation of
one firmware update. There is no implementation yet.

## Why

MiniFreak V runs under Wine, but the operations that matter most — flashing firmware and moving
presets, samples and wavetables — are also the ones most likely to break, and the least pleasant
to debug through a compatibility layer.

The plan is to replace them with small native tools, in this order:

1. firmware update (highest risk, highest value)
2. preset transfer
3. sample and wavetable import

## Contents

| Path | |
|---|---|
| `docs/protocol.md` | the USB protocol used by the firmware updater |
| `docs/mnf-format.md` | the `.mnf` firmware container |
| `docs/prior-art/microfreak-reader.md` | MicroFreak preset SysEx, as a lead for MiniFreak presets |
| `LEGAL.md` | provenance, what is not included, and trademark notes |

## How this was derived

Everything documented here was obtained by:

- reading `.mnf` files downloaded from Arturia — they are zip archives; eight packages were
  inspected, from 1.1.0 to 5.0.1,
- reading the device's own USB descriptors,
- passively capturing USB traffic during one normal firmware update.

No Arturia software was decompiled or disassembled. No Arturia code, firmware image, or metadata
extracted from their binaries is included in, or required by, this repository. Firmware files must
be supplied by the user. See [`LEGAL.md`](LEGAL.md) for the full provenance and trademark notes.

This project is not affiliated with or endorsed by Arturia. "Arturia" and "MiniFreak" are
trademarks of their owners and are used only to say what this software works with.

## Safety

Updating firmware can leave the synth unusable until it is recovered. Read the recovery notes in
[`docs/protocol.md`](docs/protocol.md) before flashing anything, and keep the `.mnf` that matches
the firmware currently on the device.

## Licence

MIT. See [`LICENSE`](LICENSE).
