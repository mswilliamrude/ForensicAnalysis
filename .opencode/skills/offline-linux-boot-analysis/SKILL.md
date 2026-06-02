---
name: offline-linux-boot-analysis
description: Use ONLY when asked to analyze the boot cycle, initramfs, startup scripts, and normal operating behavior of an OFFLINE Linux system (e.g., from a disk image, VM image, or tgz backup).
---

# Offline Linux Boot and Operations Analysis

This skill provides a structured workflow for performing static/offline analysis of a Linux system's boot process and operational behavior using mounted disk images or extracted backups.

## 1. Preparation and Mounting
Before analysis, the filesystem must be accessible.
- **Tarballs (.tgz, .tar.gz):** Extract to a temporary directory using `tar -xzf archive.tgz -C /tmp/analysis_dir`.
- **Raw Disk Images (.img, .dd, loopback files):**
  - **Identify Partitions & Filesystems:** First, run `fdisk -l <image>` or `parted <image> print` to understand the partition layout without mounting.
  - **Map Partitions (losetup):** Use `sudo losetup -P -f <image>` to map the image and auto-create partition devices (e.g., `/dev/loop0p1`). Use `lsblk -f` or `blkid` on the newly created loop devices to definitively identify filesystem types (ext4, xfs, btrfs, etc.) prior to mounting.
  - **Complex/Nested Mapping (kpartx):** For complex layouts, LVM volumes inside the image, or if `losetup -P` is insufficient, intuitively fall back to `kpartx`: run `sudo kpartx -a -v <image>` to create device maps in `/dev/mapper/` (e.g., `/dev/mapper/loop0p1`). Mount these mapped devices. Remember to unmap using `sudo kpartx -d <image>` when done.
- **VM Images (.qcow2, .vmdk):** Use `guestmount` (libguestfs) to mount without root: `guestmount -a image.qcow2 -i --ro /tmp/mnt`.

### 1.1 Chroot Environment Setup (Advanced/Execution)
If you need to interact with the image as if it were a live system (e.g., to query package managers like `dpkg` or `rpm`, check binary versions, or run built-in tools), set up a `chroot` environment:
1. Ensure the root filesystem is mounted at a target directory (e.g., `/tmp/mnt`).
2. Bind mount the essential pseudo-filesystems:
   ```bash
   sudo mount --bind /dev /tmp/mnt/dev
   sudo mount --bind /proc /tmp/mnt/proc
   sudo mount --bind /sys /tmp/mnt/sys
   ```
3. Enter the chroot: `sudo chroot /tmp/mnt /bin/bash`
*Note:* Standard live-system service commands (like `systemctl status` or `journalctl`) typically will NOT work in a simple chroot because the systemd init daemon isn't running as PID 1. Rely on static configuration analysis for service state.

## 2. Initramfs/Initrd Analysis
The initramfs is the first filesystem loaded by the kernel.
- **Locate:** Find the initramfs image(s) in `<MOUNT_POINT>/boot/` (e.g., `initramfs-*.img` or `initrd.img-*`).
- **Extract:** Create a scratch directory and extract it.
  - Using `unmkinitramfs`: `unmkinitramfs <MOUNT_POINT>/boot/initrd.img /tmp/initramfs_out/`
  - Using cpio: `zcat <MOUNT_POINT>/boot/initramfs.img | cpio -idmv` (or `lz4cat`, `zstdcat` depending on compression).
- **Analyze:**
  - Inspect the main `init` script at the root of the extracted initramfs.
  - Review scripts in `scripts/` (e.g., `local-top`, `init-premount`, `local-bottom`).
  - Look for suspicious binaries, hidden backdoors, or unusual kernel modules in `lib/modules/`.

## 3. System Initialization Analysis (Systemd)
Identify what runs when the main filesystem is handed over to systemd.
- **Default Target:** Check the default boot target: `ls -l <MOUNT_POINT>/etc/systemd/system/default.target` (usually symlinks to `multi-user.target` or `graphical.target`).
- **Enabled Services:** Look at the symlinks in the target's `.wants` directory, e.g., `<MOUNT_POINT>/etc/systemd/system/multi-user.target.wants/`.
- **Analyze Units:** For each relevant service:
  - Read the `.service` file.
  - Examine `ExecStart`, `ExecStartPre`, `ExecStartPost` for the exact commands and scripts executed.
  - Identify custom, non-standard, or modified service files. Look for drop-in overrides in `<service>.service.d/`.

## 4. Legacy and Alternative Initialization (SysVinit / OpenRC)
If the system doesn't use systemd:
- **Runlevels:** Read `<MOUNT_POINT>/etc/inittab` to find the default runlevel (e.g., `id:3:initdefault:`).
- **Startup Scripts:** Check `/etc/init.d/` for available scripts.
- **Enabled Scripts:** Look in `<MOUNT_POINT>/etc/rcX.d/` (where X is the runlevel) for symlinks starting with `S` (Start).
- **RC Local:** Check `<MOUNT_POINT>/etc/rc.local` (or `/etc/rc.d/rc.local`). This is a common place for custom startup commands and persistence.

## 5. Ongoing / Lifetime Operations (Scheduled Tasks)
Analyze what the system is configured to do periodically during its lifetime.
- **System Cron:**
  - Read `<MOUNT_POINT>/etc/crontab`.
  - List and read scripts in `<MOUNT_POINT>/etc/cron.d/`, `<MOUNT_POINT>/etc/cron.hourly/`, `cron.daily/`, `cron.weekly/`, `cron.monthly/`.
- **User Cron:** Check for user-specific crontabs in `<MOUNT_POINT>/var/spool/cron/` or `<MOUNT_POINT>/var/spool/cron/crontabs/`.
- **Systemd Timers:** Find enabled timers in `.wants` directories or by searching for `*.timer` files in `/etc/systemd/system/` and `/usr/lib/systemd/system/`.

## 6. User Login and Profile Scripts
Analyze what happens when a user logs in (or a non-interactive shell is spawned).
- **System-wide:** `<MOUNT_POINT>/etc/profile`, `<MOUNT_POINT>/etc/profile.d/*.sh`, `<MOUNT_POINT>/etc/bash.bashrc`.
- **Per-user:** Check home directories (`<MOUNT_POINT>/home/*` and `<MOUNT_POINT>/root/`) for `.bash_profile`, `.bashrc`, `.profile`.

## 7. Forensic and Vulnerability Analysis (CVEs)
Assess the installed software and core binaries for known vulnerabilities.
- **Version Identification:** Identify the OS version (e.g., `cat <MOUNT_POINT>/etc/os-release`), kernel version (from `<MOUNT_POINT>/boot`), and versions of key services (SSH, web servers, custom binaries). If necessary, use `chroot` to query the local package manager (e.g., `dpkg -l`, `rpm -qa`) or to run `<binary> --version`.
- **CVE Research:** Cross-reference identified software versions, kernels, and configurations with known CVEs. Utilize your built-in knowledge or web search tools to gather accurate CVE data.
- **Vulnerability Summarization:** For each relevant CVE found, provide a brief summary that MUST include:
  - **CVE ID** (e.g., CVE-2021-4034)
  - **Category** (e.g., Privilege Escalation, Remote Code Execution, Buffer Overflow)
  - **Description:** A short explanation of the vulnerability and how it is triggered.
  - **Impact:** The specific potential impact on this particular offline system/image.

## 8. Deep Binary Analysis (Ghidra, Binwalk, Radare2, etc.)
When a suspicious compiled executable, kernel object (`.ko`), or unknown blob is discovered, escalate to deep binary analysis:
- **Initial Triage:**
  - Identify architecture and format: `file <binary>` and `readelf -h <binary>`.
  - Extract static text: `strings -n 8 <binary>`.
  - Examine imports/exports to gauge capability: `readelf -d <binary>` or `objdump -T <binary>`.
- **Dynamic Analysis Readiness (Ldd & Checksec):**
  - Map shared library dependencies (ensure you are using the chroot or targeting the mounted filesystem's lib paths, NOT the host's): `ldd <binary>`.
  - Check binary security properties (PIE, RELRO, Stack Canaries) to understand compilation constraints: `checksec --file=<binary>`.
- **Extraction (Binwalk & Foremost):**
  - Check for embedded files, compressed data, or nested filesystems: `binwalk <binary>`.
  - Extract hidden payloads: `binwalk -e <binary> -C /tmp/binwalk_extracted/`.
  - Fallback data carving if headers are corrupted: `foremost -i <binary> -o /tmp/foremost_extracted/`.
- **CLI Disassembly & Patching (Radare2 / rizin):**
  - Quick, scriptable static analysis without a full Ghidra project.
  - Load binary silently: `r2 -q -c 'aaa; afl; pdf @ main' <binary>`.
  - Search for strings or opcodes rapidly across the binary.
- **Advanced Reverse Engineering (Ghidra Headless):**
  - If Ghidra is installed on the host, utilize `analyzeHeadless` to automate decompilation without a GUI.
  - Proactively create temporary post-scripts (in Java or Python/Jython) to extract target functions (e.g., `main`), dump symbol trees, or search for cryptographic signatures.
  - *Example headless execution:*
    ```bash
    /path/to/ghidra/support/analyzeHeadless /tmp/ghidra_scratch TempProj \
      -import /tmp/mnt/path/to/suspicious_binary \
      -postScript DumpDecompiledMain.java \
      -deleteProject
    ```

## 9. Nested Operating Systems and Chroot/Container Environments
Adversaries or complex appliances often hide complete operating systems within loopback files or chroot jails to obfuscate activity. 
- **Identify Nested Filesystems:** 
  - Scan for large suspicious image files (`.img`, `.squashfs`, `.ext4`, `.raw`) sitting within the primary filesystem (e.g., in `/var/lib/`, `/opt/`, `/hidden/`).
  - Look for directories that shouldn't be there but contain full OS structures (e.g., `/var/tmp/hidden_root/` containing `bin/`, `etc/`, `usr/`). 
- **Identify Chroot/Execution Triggers:** 
  - Proactively `grep` systemd services, `rc.local`, and cron jobs for the following execution patterns:
    - `chroot <path>` or `pivot_root`
    - `mount -o loop <file>` followed by a chroot.
    - Containerization commands executing hidden trees: `systemd-nspawn`, `lxc-start`, `bwrap`, `unshare`.
- **Nested Analysis:** If a loopback OS or chroot tree is discovered, treat it as a secondary target. Recursively apply this offline analysis protocol to the nested filesystem to determine its primary function, internal scheduled tasks, and persistence mechanisms.

## 10. Secure Boot, TPM, and Cryptographic Boot Analysis
While the physical hardware TPM is not present during offline analysis, the configurations, EFI artifacts, and LUKS bindings remain intact and can be heavily scrutinized.
- **EFI & Secure Boot Artifacts:**
  - **Mount ESP:** Ensure the EFI System Partition (ESP) is mounted (usually at `<MOUNT_POINT>/boot/efi`).
  - **Signature Verification:** Use `sbverify` or `pesign` to check the signatures on `shimx64.efi`, `grubx64.efi`, and the kernel to determine if the system was enforcing Secure Boot and if custom keys were enrolled.
  - **Bootloader Configs:** Read `<MOUNT_POINT>/boot/efi/EFI/*/grub.cfg` and `<MOUNT_POINT>/boot/grub/grub.cfg`. Look for TPM modules (`insmod tpm`, `tpm_record`) or custom kernel parameters disabling security features (e.g., `apparmor=0`, `selinux=0`, `ima_policy=`).
- **TPM Bindings & Full Disk Encryption (FDE):**
  - **Crypttab:** Read `<MOUNT_POINT>/etc/crypttab`.
  - **LUKS Metadata:** If encrypted partitions are found, use `cryptsetup luksDump <device>` to inspect the keyslots.
  - **TPM Enrollment:** Look for Clevis pins (`luksmeta show -d <device>`) or `systemd-cryptenroll` TPM2 bindings (FIDO2/TPM2 tokens in the LUKS2 header). This tells you if the disk expects specific PCR states to unlock.
- **Measured Boot & IMA (Integrity Measurement Architecture):**
  - **IMA Policies:** Check `<MOUNT_POINT>/etc/ima/` for custom policies that measure or appraise files upon execution.
  - **Systemd PCR:** Look for `systemd-pcrlock` configurations or `systemd-measure` artifacts determining what expected PCR values were baked into the UKI (Unified Kernel Image) or initramfs.

## 11. Virtualization, Passthrough, and Network Data Flow
If the host acts as a hypervisor, it is crucial to map out the virtual machines, containers, and how their data flows to physical hardware and the outside world.
- **Hypervisor Configurations (KVM/Xen/LXC):**
  - **KVM/Libvirt:** Parse VM XML definitions in `<MOUNT_POINT>/etc/libvirt/qemu/*.xml`. Look for disk image paths (`<source file='...'/>`), network interfaces (`<interface>`), and MAC addresses.
  - **Xen:** Inspect `<MOUNT_POINT>/etc/xen/*.cfg` or `/etc/xen/auto/` for VM configuration files (`vif = [...]`, `disk = [...]`).
  - **LXC/LXD:** Check `<MOUNT_POINT>/etc/lxc/*.conf` or `/var/lib/lxc/*/config` for network bindings and rootfs paths.
- **Hardware Passthrough (IOMMU / VFIO):**
  - **Kernel Parameters:** Check `/boot/grub/grub.cfg` or `/etc/default/grub` for IOMMU enablement (`intel_iommu=on`, `amd_iommu=on`, `iommu=pt`).
  - **VFIO Bindings:** Search `<MOUNT_POINT>/etc/modprobe.d/*.conf` and `<MOUNT_POINT>/etc/modules-load.d/` for `vfio-pci`. Look for specific PCI IDs isolated from the host (e.g., `options vfio-pci ids=10de:144d`).
  - **VM Configs:** Cross-reference VFIO PCI IDs with `<hostdev>` blocks in Libvirt XMLs or `pci=` blocks in Xen configs to see which VM has direct, unmonitored access to physical NICs, GPUs, or storage controllers.
- **Virtual Network Topology & Data Flow:**
  - **Libvirt Networks:** Read `<MOUNT_POINT>/etc/libvirt/qemu/networks/*.xml` to identify NAT, routed, or isolated virtual networks.
  - **Host Network Configs:** Map the bridges! Check `/etc/netplan/*.yaml`, `/etc/systemd/network/*.netdev`, `/etc/network/interfaces`, or `/etc/sysconfig/network-scripts/ifcfg-*`. Look for physical interfaces (e.g., `eth0`) enslaved to bridges (e.g., `br0`, `virbr0`, Open vSwitch `ovs-system`).
  - **Firewall/Routing:** Check `/etc/iptables/`, `/etc/nftables.conf`, or Firewalld configs to see if specific virtual subnets are masqueraded (NAT), port-forwarded, or completely isolated.


## 12. Cryptographic Material and Trust Chain Analysis
Offline images often contain critical cryptographic materials (certificates, private keys, keystores) used for VPNs, web servers, or mutual TLS authentication. Finding and validating these is essential for understanding the system's trust boundaries.
- **Identify Cryptographic Assets (Beyond Extensions):**
  - **Common Extensions & Locations:** `.pem`, `.crt`, `.cer`, `.der`, `.p12`, `.pfx`, `.p7b`, `.key`, `.jks`. Check `<MOUNT_POINT>/etc/ssl/`, `<MOUNT_POINT>/etc/pki/`, and app folders.
  - **PEM Headers (ASCII):** Keys and certificates may have arbitrary names or be embedded within scripts and configs. Proactively grep for PEM boundaries:
    `grep -rI "-----BEGIN" <MOUNT_POINT>` (Look for `CERTIFICATE`, `PRIVATE KEY`, `OPENSSH PRIVATE KEY`, etc.)
  - **File Signatures & Magic Bytes (Binary):** Use `file` to identify DER-encoded certs or keystores regardless of their extension:
    `find <MOUNT_POINT> -type f -exec file {} + | grep -iE 'PEM|DER|certificate|keystore'`
  - **Encoded/Embedded Blobs:** Keys may be Base64-encoded inside JSON, databases, or binaries. If you find a suspicious Base64 blob, decode it and test for ASN.1 structures: `base64 -d <blob_file> | openssl asn1parse -inform DER`
- **Analyze Certificates and Formats (OpenSSL):**
  - **PEM vs. DER:** Determine if the file is PEM (Base64 ASCII) or DER (Binary).
    - PEM: `openssl x509 -in <cert.pem> -text -noout`
    - DER: `openssl x509 -in <cert.der> -inform der -text -noout`
  - **PKCS#12 (.p12 / .pfx):** Extract or view the contents of bundled keys and certificates.
    - View contents: `openssl pkcs12 -info -in <bundle.p12> -nodes` (may require password).
  - **PKCS#7 (.p7b / .p7c):** Typically contains certificates or CRLs (no private keys).
    - Print certs: `openssl pkcs7 -print_certs -in <file.p7b>`
- **Key-to-Certificate Matching:**
  - Verify if a found private key mathematically matches a given public certificate by comparing their moduli.
  - Certificate Modulus: `openssl x509 -noout -modulus -in <cert.pem> | openssl md5`
  - Private Key Modulus: `openssl rsa -noout -modulus -in <key.pem> | openssl md5`
  - *(If the hashes match, the private key corresponds to the certificate).*
- **Trust Chain and Ordering Analysis:**
  - A full trust chain typically includes the Entity (Server) Cert, Intermediate Cert(s), and the Root CA.
  - **Identify Ordering in Bundles:** Analyze multi-certificate bundle files (e.g., `fullchain.pem`).
    - *Standard Web Ordering (Nginx/Apache/HAProxy):* Entity -> Intermediate 1 -> Root (optional).
    - *Vendor-Specific/Reverse Ordering:* Some legacy appliances, enterprise load balancers, or specific Java/Tomcat keystore imports strictly require the reverse order: Root -> Intermediate -> Entity. Recognizing the specific ordering expected by the identified applications on the filesystem is critical.
  - **Extract and Link the Chain:** Break bundle files apart. Use `openssl x509 -subject -issuer -noout -in <cert.pem>` to logically verify the chain (the `Issuer` of cert N must match the `Subject` of cert N+1).
  - **Verify the Chain Functionally:**
    ```bash
    openssl verify -CAfile <root_ca.pem> -untrusted <intermediate_chain.pem> <entity_cert.pem>
    ```

## Agent Instructions
1. **Context is Key:** Always ask the user for the path to the mounted filesystem or extracted backup before beginning. Ensure you are looking at the target image, not the live host system.
2. **Handle Offline Constraints:** Remember that `systemctl` will fail in offline mode. Read `.service` files and `multi-user.target.wants/` symlinks directly to determine what runs at boot.
3. **Use Chroot Judiciously:** Set up the `chroot` environment (binding `/proc`, `/dev`, `/sys`) only if you need to execute binaries to determine versions or dump databases. Always unmount the binds when done.
4. **Follow the Chain:** Trace the execution flow logically. Do not assume static paths for boot partitions (like `/boot` or `/boot/efi`) as they may be heavily customized or mounted at non-standard locations. Identify the actual ESP and kernel boot locations based on the partition table and bootloader configurations, then follow the handoff to Initramfs -> System Manager (Systemd/Init) -> Services -> Crons.
5. **Secure Boot & TPM Verification:** Actively seek out the EFI partition and `/etc/crypttab`. Inspect LUKS headers to determine if the boot sequence relies on hardware TPM validation (PCR measurements) before handing off to user space.
6. **Hunt for Inception (Nested OS):** Always check if the startup scripts mount a loopback image or initialize a `chroot`/`systemd-nspawn` environment. If a nested OS is found, map it, mount it, and analyze it.
7. **Virtual Data Flow Mapping:** When virtualization is detected (KVM/Xen/LXC), read the configuration files to explicitly map the data flow: Trace virtual interfaces (`vnet`/`tap`) -> Host Bridges (`br0`) -> Physical NICs. Identify any hardware (PCIe) passed directly to VMs.
8. **Deep Analysis & Reversing:** When a startup script or `ExecStart` binary is identified, proactively use `read` or `bash` (`cat`/`strings`) to analyze scripts. If it is a compiled binary, transition to the **Deep Binary Analysis** workflow using `readelf`, `checksec`, `binwalk`, `radare2`, or `ghidra` (if available).
9. **Synthesize & Assess:** Present a timeline or tree of the boot process. Highlight anomalous actions, detail findings from binary analysis, describe TPM/Secure Boot enforcement, provide a clear network data flow diagram for virtualized assets, and append your CVE vulnerability research.
10. **Cryptographic Discovery & Validation:** Do not rely solely on file extensions. Actively `grep` for PEM headers (`-----BEGIN`) and use file signatures (`file`) to find hidden, misnamed, or embedded keys and certificates. Mathematically match private keys to certificates using modulus hashes. Explicitly validate trust chains, verifying certificate order (Entity->Intermediate vs. Root->Intermediate) against daemon requirements.
