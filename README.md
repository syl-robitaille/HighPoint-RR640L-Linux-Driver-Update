## HighPoint RocketRAID 640L Driver Patch for Modern Linux Kernels (6.15+)

This repository provides a unified patch file updating the official
HighPoint out-of-tree storage driver source to compile cleanly against
modern Linux kernels (latest tested is `7.3.x`). It resolves multiple
fatal compilation errors introduced by the removal of legacy kernel
macros, block layer constants, and historical Timer API subsystems.

### Compatibility Note

*   **Supported Kernels**: Tested on Linux `6.18.x` and `7.3.x`. It is
 built to resolve structural deprecations finalized between the Linux
 `6.15.x` and `6.16.x` development cycles.
*   **Legacy Kernels**: Applying this patch **breaks backwards
 compatibility** for older kernel branches (such as Linux `6.12.x`
 and down). If you are building for an older kernel, use the
 vendor's original unpatched source files.

* * *

### Prerequisites & Driver Sourcing

The patch targets the latest known-to-the-author official
open-source Linux driver archive released by HighPoint:
**`RR600l_Linux_X86_64_Src_v1.8.4_25_07_09.tar.gz`**.

*If your underlying vendor package variation is different, you may
need to manually adjust the hunk lines in the patch.*

* * *

### Installation Instructions

### 1\. Extract the Base Driver Archive

Create a workspace directory, navigate into it, and extract the
primary vendor archive:

    mkdir -p ~/src/rr64xl-build
    cd ~/src/rr64xl-build
    tar xpskvf /path/to/RR600l_Linux_X86_64_Src_v1.8.4_25_07_09.tar.gz
    

### 2\. Unpack the Embedded Binary Self-Extractor

The vendor's default documentation directs you to immediately run
the included `.bin` file. To apply the driver update, you must bypass
the execution script and extract the raw contents instead:

    mkdir rr64xl
    cd rr64xl
    sh ../rr64xl_linux_src_v*.bin --tar xpskvf
    

### 3\. Apply the 6.15+ Compatibility Patch

Run the `patch` command from within the extracted `rr64xl` workspace
directory, pointing to the path where you saved the patch file:

    patch -p1 < /path/to/rr640l-linux-kernel-6.16+.patch
    

### 4\. Build and Install the Module

Once successfully patched, run the installer script as root to build
the device driver into a kernel module for each kernel installed on
the system:

    sh ./install.sh
    

* * *

### License & Legal Disclaimers

This repository contains **only a diff patch file** containing
original modifications to the vendor's open-source wrapper logic and
build instructions. It does **not** host or distribute HighPoint's
proprietary, pre-compiled object binaries (`.o` blobs). To use this
patch, you must download the underlying driver bundle directly from
official or authorized distribution channels.
