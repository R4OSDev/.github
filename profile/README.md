# R4OS

R4OS is an experimental operating system for x86_64, written primarily in
Zig and booted by Limine in long mode. Its structure and visual direction are
inspired by the era of DOS and Windows 98, while applications, services,
libraries, drivers, protocols, and subsystem hosts are developed as independent components.
R4OS was created by R4.

> [!CAUTION]
> **R4OS is an early experimental system. It is not suitable for daily use,
> production workloads, or important data.** Crashes, data loss, incompatible
> changes, and incomplete hardware support must be expected.
>
> R4OS is intentionally a single-user, fully trusted system. It does not
> provide a security boundary through users, groups, file permissions,
> sandboxing, or capabilities. **Never expose R4OS or ports such as SSH, FTP,
> or RDP to the internet or any untrusted network.** These services currently
> use public standard credentials: username `r4os`, password `rosebud`. Use
> R4OS only in an isolated test environment and do not configure inbound port
> forwarding to it.

## Why R4OS is appearing on GitHub now

Before this publication, R4OS was developed as a single private repository on
a self-hosted Gitea instance. The project has since been extensively
restructured and divided into repositories with explicit ownership boundaries:
the platform contract, SDK, kernel, runtime libraries, distribution, DevKit,
documentation, and individual modules can now evolve independently.

This first GitHub publication is therefore an **infrastructure milestone, not
a product-readiness milestone**. Public repositories are needed so that the
workspace bootstrap and DevKit can obtain their components consistently, and
so that individual parts can be forked and developed without requiring access
to the former private monorepository.

### Work completed before the GitHub publication

| Record | Amount | Basis |
| --- | ---: | --- |
| Private development history | 1,871 commits | Counted in the archived pre-split Gitea repository |
| Original R4OS code | 521,000 lines | Project code only; third-party code excluded |
| Developer effort | at least 256 hours | Conservative project estimate |
| OpenAI Codex effort | at least 1,600 hours | Conservative estimate of cumulative agent work time |

These figures document the work performed before the first GitHub publication.
Much of that history is not visible in the newly split repositories or in
GitHub's public activity views. The time figures are project estimates rather
than independently audited measurements, and Codex hours are not directly
comparable to human development hours.

## Try a release in QEMU

The quickest path is a packaged image from the
[latest Distribution release](https://github.com/R4OSDev/r4os-distribution/releases/latest).
The Full profile is the best starting point; Slim contains a reduced system.

1. Download and extract the Full or Slim ZIP package.
2. Install an x86_64 build of [QEMU](https://www.qemu.org/download/). QEMU is
   not bundled in the release package.
3. Open a terminal in the extracted package directory and run:

   ```text
   qemu-system-x86_64 -readconfig qemu.conf -m 1024 -smp 4 -cpu max -boot c
   ```

   On Windows, the executable may be named `qemu-system-x86_64.exe`.

Each package contains the bootable `disk.img`, a fresh empty `data.img`, the
QEMU configuration, checksums or manifests, and the applicable legal files.
The maintained source configuration is
[`QEMU/standard.conf`](https://github.com/R4OSDev/r4os-distribution/blob/main/QEMU/standard.conf).
Do not add inbound host port forwarding for R4OS network services.

For a source build, begin with
[`r4os-project`](https://github.com/R4OSDev/r4os-project) and
[`r4os-devkit`](https://github.com/R4OSDev/r4os-devkit). Windows is currently
the fully wired workspace host. After the required repositories and DevKit
tools have been installed, `Tools\Build.bat -gui` builds the workspace,
assembles the Full image, and starts it in QEMU.

## Boot from a USB drive

R4OS can boot directly from a USB drive. Extract a release package and write
`disk.img` to the entire USB device with
[balenaEtcher](https://etcher.balena.io/) or another raw-image writer. Select
the target very carefully: **flashing the image overwrites the selected drive**.

Physical hardware support is still narrow. The current baseline is an x86_64
CPU with AVX2 and XSAVE-YMM support, with Limine providing BIOS or UEFI boot.
Only two physical Ethernet controller families are currently supported:

- Realtek RTL8139
- Realtek RTL8111/RTL8168 controllers with PCI ID `10EC:8168`

Virtio-Net is also available for virtual machines, but it is not a third
physical chipset family. A listed driver does not guarantee compatibility with
every controller revision or machine. Treat hardware booting as an experiment,
not as a broad compatibility promise.

## Main repositories

| Repository | Purpose |
| --- | --- |
| [`r4os-project`](https://github.com/R4OSDev/r4os-project) | Workspace layout, setup, multi-repository build, and GitHub orchestration |
| [`r4os-devkit`](https://github.com/R4OSDev/r4os-devkit) | Bootstrap for Zig, Limine, QEMU, the installed SDK, and R4OS host tools |
| [`r4os-contract`](https://github.com/R4OSDev/r4os-contract) | Canonical central platform API and ABI contract |
| [`r4os-sdk`](https://github.com/R4OSDev/r4os-sdk) | Host-neutral SDK, bindings, platform bridges, and module build foundation |
| [`r4os-libraries`](https://github.com/R4OSDev/r4os-libraries) | Independent R4L runtime libraries and their library-local contracts |
| [`r4os-kernel`](https://github.com/R4OSDev/r4os-kernel) | Kernel, x86_64 platform code, boot integration, and kernel-owned tests |
| [`r4os-distribution`](https://github.com/R4OSDev/r4os-distribution) | Image profiles, assembly tools, QEMU configuration, and binary releases |
| [`r4os-docs`](https://github.com/R4OSDev/r4os-docs) | Cross-project documentation and maintained inventories |

Applications, services, diagnostics, drivers, protocols, and subsystem hosts live in separate
repositories named `r4os-app-*`, `r4os-service-*`, `r4os-diagnostic-*`,
`r4os-driver-*`, `r4os-protocol-*`, and `r4os-subsystem-*`.

## License

Original R4OS material is licensed under the Apache License 2.0. Third-party
material and derived components retain the licenses documented in their
respective repositories and release packages.
