# XiongMai HI3516EV100_50H20L_S38

2.0M IP Camera Module (`SC2235P`)

## Hardware

| System | Description |
|--------|-------------|
| SoC    | HI3516EV100 |
| Sensor | SC2235P (`sc2235p_i2c_dc`, DVP parallel interface) |
| Flash  | 8MB (XMC XM25QH64A, JEDEC `0x207017`) |

### U-Boot

```sh
setenv sensor sc2235p_i2c_dc
saveenv
```

### GPIOs

| Nr | Description | Notes |
|----|-------------|-------|
| 30 | IR-Cut driver power / enable | Active high (`1`) |
| 31 | IR-Cut driver power / enable | Active high (`1`) |
| 53 | IR-Cut H-Bridge A | Pinmux `0x120400d8 = 0x0` |
| 54 | IR-Cut H-Bridge B | Pinmux `0x120400dc = 0x0` |

### Hardware & Pinmux Init (`/etc/init.d/S96hwfix`)

On the `HI3516EV100_50H20L_S38` board, the vendor pinmux, DVP parallel bus routing, clock registers, and IR-cut H-bridge control must be restored after `majestic` / MPI initialization:

```sh
#!/bin/sh
#
# Hardware initialization for Xiongmai HI3516EV100_50H20L_S38 (SC2235P)
# Restores vendor pinmux, clock routing, and IR-cut H-bridge control
#

case "$1" in
  start)
    # 1. Pinmux & enable for IR-cut H-bridge (GPIO53/54) and driver power (GPIO30/31)
    # Applied immediately so majestic can drive the IR-cut filter during startup
    # Note: 0x120400d4 must remain 0x1 for sensor MCLK
    devmem 0x1204008c 32 0x00000000
    devmem 0x12040094 32 0x00000000
    devmem 0x120400d8 32 0x00000000
    devmem 0x120400dc 32 0x00000000
    for p in 30 31; do
      echo $p > /sys/class/gpio/export 2>/dev/null
      echo out > /sys/class/gpio/gpio${p}/direction
      echo 1 > /sys/class/gpio/gpio${p}/value
    done

    (
      sleep 12

      # 2. MISC registers (DVP parallel bus & sensor routing)
      devmem 0x12030000 32 0x000000C0
      devmem 0x12030008 32 0x0000001A
      devmem 0x1203000c 32 0x800000EE

      # 3. Pinmux (DVP parallel data lines + VSYNC/HSYNC + MCLK)
      devmem 0x12040000 32 0x00000002
      devmem 0x12040004 32 0x00000000
      devmem 0x12040008 32 0x00000000
      devmem 0x1204000c 32 0x00000001
      devmem 0x12040010 32 0x00000001
      devmem 0x12040014 32 0x00000001
      devmem 0x12040018 32 0x00000001
      devmem 0x1204001c 32 0x00000001
      devmem 0x12040020 32 0x00000000
      devmem 0x12040024 32 0x00000000
      devmem 0x12040028 32 0x00000000
      devmem 0x1204002c 32 0x00000003
      devmem 0x12040030 32 0x00000003
      devmem 0x12040034 32 0x00000000
      devmem 0x12040038 32 0x00000001
      devmem 0x1204003c 32 0x00000001
      for a in 40 44 48 4c 50 54 58 5c 60; do
        devmem 0x120400$a 32 0x1
      done

      # 4. CRG clocks (including sensor0_cken = 0x5)
      devmem 0x1201002c 32 0x0484800D
      devmem 0x12010034 32 0x00000005
      devmem 0x12010038 32 0x00000002
      devmem 0x12010040 32 0x00000602
      devmem 0x12010048 32 0x00000802
    ) &
    ;;
esac
```

Make it executable:

```sh
chmod +x /etc/init.d/S96hwfix
```
