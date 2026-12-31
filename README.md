<div align="center">
  <h1>⚡ NVIDIA CUDA Unlocker</h1>
  <p><b>Unlock latent CUDA cores and Tensor performance on NVIDIA GPUs before the driver loads.</b></p>
  
  <p>
    <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20UEFI-blue.svg" alt="Platform">
    <img src="https://img.shields.io/badge/GPU-GTX%2016%20%7C%20RTX%2020%20%7C%2030%20%7C%2040-green.svg" alt="GPU">
    <img src="https://img.shields.io/badge/Status-Experimental-orange.svg" alt="Status">
  </p>
</div>

---

![NVIDIA CUDA Unlocker Banner](https://i.postimg.cc/tCKZgyDt/UCH6lph-Ar-OYda-DVPdpe-IKa-A-toolbar-menu-thumbnail-228bd67e-0faa-44f3-b12c-a5183472197f-(1).png)

<p align="center">
  <a href="../../releases/latest">
    <img src="https://img.shields.io/badge/DOWNLOAD_UNLOCKER-2ea44f?style=for-the-badge&logo=windows&logoColor=white" alt="Download Unlocker" height="60">
  </a>
</p>

---

### 📌 About This Utility

Many NVIDIA GeForce GPUs ship with a portion of their CUDA cores and Tensor units disabled at the firmware level. This is often a market segmentation decision rather than a hardware limitation.

**NVIDIA CUDA Unlocker** is a pre-driver UEFI utility that temporarily re-enables these latent execution units. It runs before the operating system loads, modifies volatile GPU configuration registers, and then chains into your normal bootloader.

The unlock is **volatile** — a full power cycle restores the factory state. No VBIOS flashing is required.

---

### 🧪 What It Unlocks

| Series | CUDA Core / SM Unlock | Tensor Performance | Notes |
| :--- | :--- | :--- | :--- |
| **GTX 16 (TU106)** | Up to +157% SM count | Tensor/RT restored | Specific die revisions only |
| **RTX 20 (Turing)** | TPC/GPC recovery | Up to 2× FP16/TF32 | Volatile fuse-shadow clear |
| **RTX 30 (Ampere)** | Limited | Up to 2× FP16/BF16/TF32 | ReBAR supported |
| **RTX 40 (Ada)** | Partial (OVR) | Up to 2× FP16/BF16/TF32/FP8 | Plain REC cuts only |

*Actual gains depend on power limits, memory bandwidth, and silicon binning. Typical observed uplift: 1.5×–2× on supported tensor paths.*

---

### 🛠️ How It Works

1. **UEFI Stage:** The utility runs from a FAT32 USB drive or an internal EFI partition.
2. **Register Configuration:** It applies a series of volatile writes to GPU fuse-shadow and PLM registers.
3. **Handoff:** Control is returned to the standard Windows/Linux bootloader.
4. **Verification:** A companion diagnostic tool confirms the unlocked state inside the OS.

No permanent changes are made to the GPU firmware.

---

### 📦 Installation

**Requirements:**
- UEFI-bootable system
- Secure Boot disabled (or self-signed certificate)
- FAT32 USB drive (for the standard method)
- NVIDIA GTX 16 / RTX 20 / 30 / 40 series GPU

**Steps:**
1. Download the latest release from the **[Releases page](../../releases/latest)**.
2. Extract the archive to a FAT32 USB drive.
3. Boot from the USB via your motherboard's one-time boot menu.
4. Follow the on-screen prompts. The utility will chain back to your OS.
5. Verify the unlock state with the included diagnostic tool.

> **Note:** The unlock is re-applied on every cold boot. Sleep/hibernate may clear the state.

---

### 📊 Verification & Diagnostics

Use the companion diagnostic executable to check the current GPU state:

```bash
ssdiag --inventory
ssdiag --check-unlock
The tool reports whether the CUDA cores and Tensor paths are active.

❓ FAQ
Is this permanent?
No. All changes are volatile. A full power cycle restores the factory configuration.

Will this void my warranty?
The utility does not modify the VBIOS or any permanent firmware. However, use at your own risk.

Does it work on RTX 50 series?
No. Blackwell (RTX 50) uses a different boot chain and is not supported.

Can I get banned?
This is a hardware configuration utility, not a game cheat. It does not interact with anti-cheat systems.

Why does my screen go black during boot?
This is expected. The GPU briefly resets during the register reconfiguration. Wait for the handoff to complete.

⚠️ Disclaimer
This is an experimental community research project. It is not affiliated with NVIDIA Corporation. Use at your own risk. The authors are not responsible for hardware damage, data loss, or system instability.

🔎 Search Tags (Indexing)
nv-uefi-unlocker
nv uefi unlocker
NVIDIA CUDA unlocker, GPU core unlock, RTX 20 30 40 unlock, GTX 16 unlock, UEFI GPU utility, Tensor core unlock, CUDA core recovery, NVIDIA performance unlock, pre-driver unlocker.
