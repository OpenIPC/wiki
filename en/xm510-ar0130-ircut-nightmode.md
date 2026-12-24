# Xiongmai XM510 + AR0130: IR-Cut Control & Night Mode Tuning

On **XM510** boards with the **OnSemi AR0130** sensor, OpenIPC's vendor ISP daemon (`/usr/bin/isp`) requires two vendor configuration stubs to initialize the full sensor profile, and the IR-Cut H-bridge as well as the night-time DRC/gamma/gain pipeline must be controlled directly via registers and `xm_isp_cmd`.

> **Ready-to-use files:** Complete scripts (`ircut`, `S98ircut`, `xmprop`), configuration examples, and ISP stubs are maintained in the companion repository: [https://github.com/thrackl/openipc-xm510-ar0130-ircut](https://github.com/thrackl/openipc-xm510-ar0130-ircut)

## 1. Prerequisites (Vendor ISP Stubs)

Create the following two files so `/usr/bin/isp` loads the 960p/PAL sensor configuration cleanly on boot:

```sh
cat << 'EOF' > /usr/sbin/xmprop
#!/bin/sh
echo "specialresolution:yes"
EOF
chmod +x /usr/sbin/xmprop

mkdir -p /mnt/mtd/Config/Json
cat << 'EOF' > /mnt/mtd/Config/Json/format
{
   "Name" : "Format",
   "Ret" : 100,
   "SessionID" : "0x00000000",
   "Format" : {
      "Profile" : "960",
      "Vstd" : "PAL"
   }
}
EOF
```

> **Note:** Disable Majestic's built-in ISP night-mode switching (`nightMode.enabled: false` or use `nightMode.switchBy: sun` without `irCutPin`) so Majestic does not blank the ISP channel.

## 2. Hardware Register Map (XM510 + AR0130)

| Subsystem | Address / Register | Value / Purpose |
| :--- | :--- | :--- |
| **SAR-ADC Enable** | `0x100200f8` | `0x03` enables onboard LDR light sensor ADC |
| **SAR-ADC LDR Data** | `0x100200fc` | `>= 20` (`0x14+`) = dark/night, `<= 15` (`0x0F`) = day (`0x0A` = disconnected) |
| **IR-Cut PinMux** | `0x100200a4` / `0x100200a0` | `0x80` / `0x00` enables H-bridge control |
| **IR-Cut Unlock** | `0x10020100` | `0x1acce551` unlocks IR-Cut control (`0x00000000` locks) |
| **IR-Cut Direction** | `0x10020104` | `0x01` = Day (engage IR-cut), `0x00` = Night (disengage IR-cut) |
| **IR-Cut Pulse** | `0x10020108` | `0x01` triggers pulse (2x 300 ms recommended for reliable switching) |
| **ISP Color / Mono** | `0x40071018` / `0x40071000` | `0x000` = Color (Day), `0x100` = Monochrome (Night) |
| **ISP Channel Gains** | `0x40076000` / `04` / `08` | Day: `0x100`/`0x12A`/`0x12A`; Night: `0x105` (balanced) or `0x0A0`/`0x240`/`0x240` (max) |
| **ISP DRC Table** | `0x40072044` – `0x4007207c` | 15-point dynamic range compression curve for shadow lift |
| **AR0130 Exposure** | I2C `0x3012` (via `xm_isp_cmd`) | `0 0 0 0` (Auto), `0 2 0 0` (`1/50s` = 375 lines), `0 1 0 0` (`1/25s` = 746 lines) |
| **AR0130 Sensor Gain** | I2C `0x305E` | `0x0030` (1.5x analog) up to `0x03FF` (max analog + on-chip digital gain) |

## 3. Installation

1. Install `/usr/sbin/ircut` and `/etc/init.d/S98ircut` (`chmod +x` on both).
2. Optionally create `/etc/ircut.conf` to customize the trigger source and night profile:
   - **`TRIGGER="ldr"`** (default): Uses the onboard SAR-ADC light sensor (`0x100200fc`) with hysteresis (`>= 20` night, `<= 15` day).
   - **`TRIGGER="majestic"`**: Follows Majestic's solar schedule (`nightMode.switchBy: sun`) by reading `picture_night` from `http://127.0.0` — ideal if the IR-LED/LDR board is disconnected or defective.
   - **`NIGHT_PROFILE="balanced"`** (default): Prevents highlight clipping when onboard IR LEDs illuminate nearby walls.
   - **`NIGHT_PROFILE="max"`**: Maximizes exposure time and sensor/ISP gain for outdoor scenes without IR illumination.
3. Reboot or run `/etc/init.d/S98ircut start`, and verify with `/usr/sbin/ircut status`.

## 4. Companion Repository

All scripts, SysV init files, and configuration templates referenced in this guide are available ready for deployment at:

- **GitHub:** [https://github.com/thrackl/openipc-xm510-ar0130-ircut](https://github.com/thrackl/openipc-xm510-ar0130-ircut)

