# Fedora-compresSO

Prototipo histórico de raíz Fedora. Las ramas activas son `main` y `exp/fast-zram-zswap-daemons`. Este README registra el estado verificable.

| Ruta | Uso |
|---|---|
| [distro.spec](distro.spec) | Notas de diseño con GLSL y bloques INI. Pendiente convertirlas a un manifiesto que pueda consumir el constructor. |
| [mk_distro_utils.sh](mk_distro_utils.sh) | Prototipo de raíz Fedora 39 con DNF. El script histórico no produce la ISO. |
| [compressos-hal-exp](compressos-hal-exp/README.md) | Copia experimental del módulo de memoria para Mint. |
| [Workflow de auditoría](.github/workflows/build-iso.yml) | Comprueba archivos y sintaxis. |
| [Pruebas de memoria](.github/workflows/compresso-hal-exp-tests.yml) | Pruebas Python y validación Bash del módulo experimental. |

El build histórico mezclaba script y YAML y referenciaba un archivo inexistente en `scripts/`. La próxima construcción requiere una base Fedora vigente, un manifiesto limpio, empaquetado Live con cargador BIOS/UEFI y una prueba QEMU antes de publicar.

### FastRAM en Fedora

El perfil de referencia es `zram-fast` de HAL. La rama experimental conserva las herramientas. Su empaquetado Fedora y la gestión de un único propietario de ZRAM quedan pendientes. El [mapa de ramas de HAL](https://github.com/hegonhernandez-pixel/CompressOS-HAL/blob/main/README.md#mapa-de-ramas-y-entregables) enlaza la prueba física, SliTaz Live y Bare Metal USB.

El [manifiesto histórico](readme.md) y el diseño original que sigue a continuación se conservan como referencias.

<details>
<summary>Diseño original</summary>

# =======================================================
# CONFIGURACIÓN DE CONSTRUCCIÓN DE LA DISTRIBUCIÓN (distro.spec)
# =======================================================

[Core_System]
Base_OS = Fedora_39_Minimal
Kernel_Version = 6.8.0-custom-vram
Initramfs_Engine = Vulkan_Early_Boot_Safe

[Core_Libraries]
# Runtime de Ejecución (Exclusivo para Initramfs / RootFS)
Runtime_Drivers = mesa-vulkan-drivers, libdrm, vulkan-loader
# Herramientas de Sistema
Core_Utilities = zram-generator, btrfs-progs, xz, cpio, grub2-efi

[Desktop_Environments]
Default_Desktop = xfce
Version = 4.18
Display_Manager = lightdm
Packages = xfce4-session, xfce4-panel, xfwm4, xfce4-terminal, thunar, lightdm-gtk-greeter

[Emulation_Layers]
Enable_Proton = true
Enable_LXD_Containers = true
Packages = lxd, wine-core, dxvk-native
# ARCHITECTURE_SPEC: OS-GPU-COMPRESSION-ENGINE

## 1. PREMISE & HISTORICAL PARADIGM
- **Core Concept:** Reinterprets 1990s dictionary/pattern compression (LZ/ANS) using modern parallel GPU hardware.
- **Data Model:** System stores bit-pattern seeds and global context dictionaries on disk instead of standard static binaries/libraries.
- **System-Based Scheduling Engine:** Replaces traditional POSIX file/process management with real-time in-memory bytecode synthesis and deduplication.

---

## 2. HARDWARE PIPELINE & MEMORY MODEL
- **DirectStorage / DMA:** NVMe/Btrfs -> PCIe Peer-to-Peer -> VRAM (Host-Visible Coherent Memory).
- **Vulkan Compute Pipeline:** 256-thread workgroups decode compressed blocks at PCIe bus speed.
- **In-Memory Binary Rewriting (AOT/JIT):**
  - Intercepts syscalls (`open`, `mmap`, `read`, `write`) and redirects I/O to ZRAM/VRAM.
  - Applies PLT/GOT hooking and inline trampolines to adapt legacy libraries (`glibc`, GTK, XFCE).
- **Unified Memory Hierarchy:** VRAM (Level 1) -> ZRAM/DRAM (Level 2) -> Supercompressed NVMe (Level 3).

---

## 3. MULTI-DAEMON ORCHESTRATION & THRESHOLDS
- `daemon-install`: Performs AOT translation, syscall injection, and deduplication during package intake (`.rpm`/`.deb`).
- `daemon-runtime`: Zero-JIT overhead execution daemon mapping pre-translated blocks.
- `daemon-audit`: Low-priority background service for dictionary compaction and hash integrity verification.
- `daemon-hybrid`: Isolates emulated runtimes (Proton/Steam, Wine, LXD/Docker) in immutable sandboxed namespaces.

### Offloading Rules & Power Management
| Block Size / State | Execution Target | Technical Rationale |
| :--- | :--- | :--- |
| **< 4 MB** | **CPU (E-Cores / AVX-512)** | Minimizes PCIe latency overhead on small blocks. |
| **>= 4 MB / 8 MB** | **GPU (Vulkan Compute)** | Maximizes throughput via massive parallelism. |
| **High GPU Load (Steam/Proton)** | **CPU Fallback** | Elastically reduces VRAM buffer (1GB -> 64MB) to yield 95%+ VRAM to games. |

---

## 4. KERNEL & INITRAMFS INTEGRATION
- **Kernel (`bzImage`):** Modifies Virtual Memory Manager (`ZONE_VRAM_ZRAM`), intercepts syscall tables, and embeds DRM/KMS graphics drivers (`amdgpu`/`i915`/`xe`) directly.
- **Initramfs:** Early-boot script initializes GPU buffers, executes the Vulkan bootstrap shader, and unpacks the RootFS.
- **Circuit Breaker:** Hardware fallback automatically shifts decompression to CPU (LZ4/AVX-512) upon GPU error or thermal throttling.

---

## 5. BUILD SPECIFICATION (`distro.spec`)
```ini
[Core_System]
Base_OS = RedHat_Minimal
Kernel_Version = 6.x-custom-vram
Initramfs_Engine = Vulkan_Early_Boot

[Core_Libraries]
Graphics_Drivers = mesa-vulkan-drivers, libdrm, vulkan-loader, vulkan-headers
Core_Utilities = zram-generator, btrfs-progs, xz, cpio, grub2-efi

[Desktop_Environments]
Default_Desktop = xfce
Available_Desktops = xfce, lxqt

[XFCE_Packages]
Base = xfce4-session, xfce4-panel, xfwm4, xfce4-terminal, thunar
Display_Manager = lightdm, lightdm-gtk-greeter

[Emulation_Layers]
Enable_Proton = true
Enable_LXD_Containers = true
Packages = lxd, wine-core, dxvk-native


</details>
