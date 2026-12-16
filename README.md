<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
    <img src="assets/header-dark.svg" alt="Mohammad Parsa — Systems, GPU Graphics & Hardware Reverse Engineering" width="100%" />
  </picture>
</p>

<br />

I build local-first native software in **Rust**, reverse-engineer proprietary hardware protocols, and design resilient embedded Linux networks. I care about tools that launch instantly, stay out of the way, and hold up under real constraints.

---

### Selected Work

| Project | Domain | Summary |
| --- | --- | --- |
| [**Rava**](https://github.com/securityvisions/rava) | `Rust` · `Vulkan WGSL` · `GTK4` | Native 6.8 MB Wayland & Hyprland screen recording and motion-design studio with 120 Hz `evdev` click tracking, critically-damped spring auto-zoom, animated GPU shaders, RTL/Persian motion typography, and 110+ fps NVENC/VA-API export. |
| [**HX450 Studio**](https://github.com/securityvisions/hx450-studio) | `Rust` · `egui` · `hidraw` | GPU-rendered Linux desktop studio for the HISKA HX-KEG450 keyboard's 160x96 RGB565 LCD and 20 lighting modes — built on top of a reverse-engineered vendor USB HID protocol ([**RE kit & Ghidra notes**](https://github.com/securityvisions/hx450-re), [**Python CLI**](https://github.com/securityvisions/hiska-keg450-lcd)). |
| [**Home Network Architecture**](https://github.com/securityvisions/home-network-architecture) | `Rust (ARM64)` · `OpenWrt` · `nftables` | Dual-router embedded Linux edge (rooted ZLT X28 5G CPE + OpenWrt Xiaomi AX3000T): 14.7k lines of zero-dependency ARM64 Rust daemons (112 tests) for RF-aware adaptive 5G CAKE SQM, throughput-aware failover, transparent TPROXY, and 30 ADRs. |

---

### Focus

- **Native Graphics & Desktop** — Rust, `wgpu`/Vulkan WGSL shaders, GTK4 Layer-Shell, `egui`, PipeWire audio pipelines.
- **Hardware & Protocol RE** — Ghidra firmware analysis, `usbmon` capture & diffing, Linux `/dev/hidraw` drivers, embedded device rooting.
- **Embedded Linux & Networking** — OpenWrt, ARM64 musl cross-compilation, `nftables` TPROXY, adaptive CAKE SQM, autonomous failover.
- **Private Product Builds** — **Bloomy** (Persian RTL specialty coffee platform) and **Andis** (offline-first Android personal finance in Kotlin/Compose).

---

<p align="center">
  <a href="https://securityvisions.github.io">Portfolio</a> &nbsp;&middot;&nbsp;
  <a href="https://x.com/0xparrsa">X</a> &nbsp;&middot;&nbsp;
  <a href="https://www.linkedin.com/in/mohammad-parsa-babaee-81a978441/">LinkedIn</a> &nbsp;&middot;&nbsp;
  <a href="mailto:contact@securityvisions.me">Email</a>
</p>
