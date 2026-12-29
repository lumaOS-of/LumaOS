# LumaOS

Experimental beta operating system image supplied as `LumaOS-betatest.iso`.

## Release

Download the ISO from the [GitHub Releases page](https://github.com/lumaOS-of/LumaOS/releases).

## Verified image contents

Inspection of the ISO filesystem found:

| Path | Size | What is known |
| --- | ---: | --- |
| `KERNEL.BIN` | 14,336 bytes | A file named as a kernel. Its implementation and runtime behavior have not been independently verified. |
| `PADDING.BIN` | 314,511,360 bytes | A file named as padding. Its purpose beyond its name has not been verified. |

The ISO is 314,572,800 bytes. SHA-256:

`EBB635DED38B63F89355F9860EC4513411CB6F5DC5A1B7B55A93F7F71D0266D2`

## What this release establishes

This repository publishes the supplied beta ISO and records its checksum. It does not contain the operating system's source code. File names alone do not establish the boot process, supported hardware, system calls, drivers, services, user interface, storage model, network behavior, or security design.

The image was not executed as part of this publication. Treat it as experimental software. Use a disposable virtual machine or test device, and avoid storing important data in an environment where you run it.

## Booting

The provided artifact is an ISO image. To try it, attach the downloaded ISO to a virtual machine configured for the firmware mode supported by the image. The required firmware mode, bootability, hardware requirements, and installation procedure are not confirmed by the available image inspection. If the virtual machine does not boot, do not assume the image supports installation or a particular device.

No boot instructions beyond these general steps are asserted here because the image contents do not establish them.

## Architecture documentation

A reliable 1,000-line explanation of how LumaOS works needs source code, design notes, or observed behavior from a controlled run. The supplied image only exposes a small kernel-named file and a large padding-named file. Writing 1,000 lines of implementation detail from those names would invent facts. This README documents the evidence and its limits instead of presenting guesses as architecture.

To expand this into a real technical manual, provide the kernel source or build project, bootloader and configuration files, screenshots or a safe test environment, and any known hardware or virtual-machine requirements. Each claim can then be tied to source or repeatable behavior.

## Checksums and authenticity

The SHA-256 value above identifies the exact ISO bytes inspected for this release. Recalculate it after downloading and compare the full value before use. A matching checksum confirms byte-for-byte equality with the published artifact; it does not prove who built the image, whether it is safe, or whether the operating system behaves as intended.

## Beta status

This is labeled a beta test image. Expect incomplete behavior and missing documentation. No warranty, compatibility promise, security audit, changelog, source tree, or upgrade path was supplied with the artifact.

## License

No license was provided. The repository publication does not grant additional rights to the contents of the ISO.
