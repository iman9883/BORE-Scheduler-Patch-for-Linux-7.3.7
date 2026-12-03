# BORE Scheduler Patch for Linux 7.3.7

A compatibility-adapted port of the **BORE (Burst-Oriented Response Enhancer) CPU scheduler** patch from CachyOS Kernel Patches for Linux 7.3.7.

This patch integrates BORE scheduler enhancements into the Linux 7.3.7 kernel source, with compatibility adjustments for changes in the scheduler implementation.

## Overview

BORE is a CPU scheduling enhancement designed to improve interactive responsiveness by taking task behavior into account when distributing CPU time.

This port aims to bring BORE scheduler functionality to Linux 7.3.7 while preserving compatibility with the newer kernel scheduler code.

## Features

- BORE CPU scheduler integration.
- Compatibility adjustments for Linux 7.3.7.
- Scheduler-related configuration options.
- Integration with the Linux kernel scheduler.
- Based on the CachyOS BORE patch.

## Compatibility

| Component | Version |
|---|---|
| Linux Kernel | 7.3.7 |
| Patch Base | CachyOS Kernel Patches |
| Scheduler | BORE |
| Patch Format | Unified Git Diff |

**Target kernel:** Linux 7.3.7

Other kernel versions are not guaranteed to be compatible.

## Installation

### 1. Get the kernel source

Download and extract the Linux 7.3.7 source code.

### 2. Download the patch

Download the combined patch file:

`0001-bore-cachy-linux-7.3.7-combined.patch`

### 3. Verify compatibility

From the root of the kernel source directory, run:

```bash
patch --dry-run -p1 < 0001-bore-cachy-linux-7.3.7-combined.patch
```

Make sure there are no failed hunks.

### 4. Apply the patch

```bash
patch -p1 < 0001-bore-cachy-linux-7.3.7-combined.patch
```

### 5. Configure and build

Configure the kernel using your preferred kernel configuration.

Check that the BORE-related configuration option is available and enabled:

```bash
grep CONFIG_SCHED_BORE .config
```

Then build the kernel using your normal kernel build process.

## Important Notes

- This patch is intended for Linux 7.3.7.
- Always keep a backup of your original kernel source.
- Test the patch with `--dry-run` before applying it.
- A successful patch application does not guarantee a successful kernel build.
- Kernel compilation and runtime testing should be performed before using it on a production system.
- Performance improvements depend on hardware, workload, and kernel configuration.

## Credits

- **CachyOS** — Original BORE scheduler patch and kernel patch collection.
- **Linux Kernel Developers** — Linux kernel scheduler infrastructure.
- **BORE Scheduler** — Original scheduling concept and implementation.

## License

This patch follows the licensing terms of the original Linux kernel code and the upstream BORE modifications.

Refer to the original source repositories for their respective license information.

---

**Maintained as an independent Linux 7.3.7 compatibility port.**

Contributions, testing reports, and compatibility feedback are welcome.