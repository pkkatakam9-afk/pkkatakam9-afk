# ⚡ PCIe Driver & Bare-Metal Firmware for Embedded Linux

> High-efficiency PCIe driver and bare-metal firmware for real-time embedded Linux platforms on ARM Cortex-A SoCs — achieving 25% throughput improvement with ultra-low-latency data transmission.

---

## 📌 Project Overview

This project implements a **production-grade PCIe driver** in C/C++ for Embedded Linux, enabling low-latency data transmission from a custom accelerator card. Paired with **bare-metal firmware** for Ethernet and SPI-based data acquisition systems.

Built and validated at **Rivian** for automotive-grade embedded Linux platforms.

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Language | C, C++, Python |
| OS | Embedded Linux |
| Interface | PCIe, SPI, Ethernet |
| Architecture | ARM Cortex-A (SoC) |
| Build | Yocto Project, CMake, Makefile |
| Debug | KGDB, GDB, QEMU, JTAG, Logic Analyzer |
| Testing | Python + libusb automation, Jenkins CI |
| Static Analysis | CppCheck |

---

## 🏗️ Architecture

```
User Space
    │
    ▼
┌──────────────────────┐
│   Python Test Suite  │  ← Automated regression via libusb
└──────────────────────┘
    │
Kernel Space
    │
    ▼
┌──────────────────────┐
│   PCIe Kernel Driver │  ← DMA, interrupt handling, MMIO
│   (pcie_accel.ko)    │
└──────────────────────┘
    │
    ▼
┌──────────────────────┐
│  Custom Accelerator  │  ← PCIe endpoint (hardware)
│       Card           │
└──────────────────────┘
```

---

## ✨ Key Features

- ✅ **PCIe kernel driver** with DMA support for high-throughput data transfers
- ✅ **25% throughput improvement** over baseline via optimized descriptor rings
- ✅ **Bare-metal Ethernet & SPI firmware** for real-time data acquisition
- ✅ **Yocto BSP customization** — kernel parameters + bootloader tuning
- ✅ **Python + Jenkins CI** — automated regression reducing manual cycles by 40%
- ✅ **CppCheck static analysis** integrated into CI, reducing defects by 30%
- ✅ **KGDB/QEMU** used for live kernel debugging and crash analysis
- ✅ **ISO 26262 & IEC 61508** standards validated using Tessy

---

## 📁 Project Structure

```
pcie-driver/
├── kernel/
│   ├── pcie_accel.c            # Main PCIe driver (probe, remove, ISR)
│   ├── pcie_dma.c              # DMA ring buffer management
│   ├── pcie_mmio.c             # Memory-mapped I/O operations
│   └── Kconfig                 # Kernel config entry
├── firmware/
│   ├── eth_firmware.c          # Bare-metal Ethernet controller firmware
│   └── spi_acquisition.c       # SPI data acquisition firmware
├── userspace/
│   └── pcie_test_app.c         # User-space test application
├── tests/
│   ├── test_pcie_throughput.py # Python throughput benchmark
│   └── test_regression.py      # Automated regression suite
├── yocto/
│   └── meta-pcie/              # Yocto layer for driver integration
├── scripts/
│   └── jenkins_pipeline.groovy # CI pipeline definition
├── docs/
│   └── driver_design.md
├── CMakeLists.txt
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Linux kernel headers (≥ 5.10)
- ARM cross-compiler (`aarch64-linux-gnu-gcc`)
- Python 3.8+ with `libusb` bindings
- Yocto Kirkstone or later

### Build Kernel Module

```bash
git clone https://github.com/YOUR_USERNAME/pcie-driver.git
cd pcie-driver/kernel

# Cross-compile for ARM target
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
     KERNELDIR=/path/to/kernel-source M=$(pwd) modules
```

### Load Module on Target

```bash
scp pcie_accel.ko user@target:/tmp/
ssh user@target "insmod /tmp/pcie_accel.ko"
dmesg | tail -20   # Verify driver loaded
```

### Run Automated Tests

```bash
cd tests/
pip install -r requirements.txt
python test_pcie_throughput.py --iterations 1000
python test_regression.py --verbose
```

---

## 🐛 Debugging

### KGDB (live kernel debugging)

```bash
# On host
aarch64-linux-gnu-gdb vmlinux
(gdb) target remote :1234
(gdb) b pcie_accel_probe

# On target
echo ttyS0,115200 > /sys/module/kgdboc/parameters/kgdboc
echo g > /proc/sysrq-trigger
```

### QEMU Simulation

```bash
qemu-system-aarch64 \
  -machine virt -cpu cortex-a57 \
  -kernel Image -append "root=/dev/vda console=ttyAMA0" \
  -drive file=rootfs.img,format=raw \
  -nographic
```

---

## 📊 Performance Results

| Metric | Before | After | Improvement |
|---|---|---|---|
| PCIe throughput | Baseline | +25% | DMA optimization |
| Firmware defects in production | Baseline | -30% | CppCheck + CI |
| Manual regression cycles | Baseline | -40% | Python automation |

---

## 👤 Author

**Pavan Kalyan K**
📧 pkkatakam9@gmail.com
📍 Missouri, USA
🔗 [LinkedIn](https://linkedin.com/in/YOUR_PROFILE)
