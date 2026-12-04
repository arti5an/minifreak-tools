# Contributing

Thanks for looking. The project is at the protocol-research stage, so corrections to the
documentation are as useful as code.

## Provenance rule

Everything contributed must be derived from:

- observable behaviour — USB traffic on the wire, the device's own descriptors;
- public specifications, such as USB DFU 1.1;
- public documentation and publicly distributed firmware containers.

Do not contribute anything derived from decompiled, disassembled or modified Arturia software,
leaked material, or data extracted from a vendor binary. If you are unsure whether a finding meets
that bar, say how you learned it in the pull request and we will work it out.

[`LEGAL.md`](LEGAL.md) explains why this matters.

## What not to attach

- firmware images (`.mnf`, `.bin`);
- USB captures — they can contain device serial numbers. Sanitise before sharing, and prefer
  describing traffic in the documentation over committing a capture;
- vendor binaries, installers, or extracted data.

## Pull requests

- Keep a change to one subject.
- Say how you verified a protocol claim: which tool, which direction, which device firmware.
- Sign off your commits (`git commit -s`) to certify that you wrote the change or otherwise have the
  right to contribute it, as described by the
  [Developer Certificate of Origin](https://developercertificate.org/).
