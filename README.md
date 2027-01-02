# 🍀 Current Wiki

Some time ago we planned to move the content to the Docs platform, but we ran into organizational difficulties and a lack of willingness from volunteers,
even for some payment, to do responsible work. Many started this, but as a rule the quality was either low or the motivation disappeared. 

Therefore, we removed the informational message that this Wiki is outdated (it is not) and are accepting PRs for its improvement. 

At the same time, work on [Docs](https://docs.openipc.org) and the [Portal](https://openipc.github.io) will be resumed.

## 🛠 Contribution Guidelines

Contribute to the new docs by following the guide here: 👉 [Contribution Guidelines](https://docs.openipc.org/development/contribution-guidelines/)

We welcome any suggestions, from minor corrections to complete content additions!

## 📅 Help us migrate content

We need your help migrating important content from this wiki to the [new platform](https://docs.openipc.org). Let's work together to ensure this valuable information is migrated.

---

OpenIPC Wiki
============

> "Improving the world, one patch at a time."

## Table of Content

### Introduction

- [About the project](en/menu-index.md)
- [Supported devices](en/guide-supported-devices.md)
- [Supported sensors per SoC](en/guide-supported-sensors.md)
- [Changelog](en/show-changelog.md)

### Installation

- [Detailed installation guide](en/installation.md)
- [Installation on Anyka oQo ICF001 (AK3918AV100)](en/install-anyka-oqo-icf001.md)
- [Installation on Anyka Rollei IPC-88 (AK3918EV330)](en/install-anyka-rollei-ipc88.md)
- [Installation on Fullhan (FH8856V100, Vatilon PB1)](en/install-fullhan.md)
- [Installation on MBK-IP4510A / BS-F 015 (Rockchip RV1109, eMMC)](en/install-mbk-ip4510a.md)
- [Installation on Goke](https://openipc.org/cameras/vendors/goke?ref=readme)
- [Installation on HiSilicon](https://openipc.org/cameras/vendors/hisilicon?ref=readme)
- [Installation on Ingenic](https://openipc.org/cameras/vendors/ingenic?ref=readme)
- [Installation on Novatek](https://openipc.org/cameras/vendors/novatek?ref=readme)
- [Installation on SigmaStar](https://openipc.org/cameras/vendors/sigmastar?ref=readme)
- [Installation on XM510/XM530](https://openipc.org/cameras/vendors/xiongmai?ref=readme)
- [Backing up your stock firmware](en/backup-stock-firmware.md)
- [Old installation guides](en/old-installation.md)
- [Very old full manual](en/old-manual.md)

### Usage

- [Network settings](en/network-settings.md)
- [Adding a wifi driver to your firmware](en/adding-wifi-driver.md)
- [Wireless settings](en/wireless-settings.md)
- [802.11ah HaLow Wi-Fi (Taixin TXW8301)](en/wifi-halow.md)
- [System features](en/system-features.md)
- [Majestic streamer](en/majestic-streamer.md)
- [Majestic example config](en/majestic-config.md)
- [Majestic encoder tuning](en/majestic-encoder-tuning.md)
- [Majestic HDR video (HLG)](en/majestic-hdr.md)
- [Majestic video output: HDMI, CVBS, BT.1120](en/majestic-display.md)
- [Majestic cinema capture: log footage, metadata, timecode, ACES](en/majestic-cinema.md)
- [Majestic utility meters: water, gas and electricity readings from the picture](en/majestic-meters.md)
- [Majestic licence plate reading: plates of nine countries on the camera's NPU](en/majestic-lpr.md)
- [Majestic and AI assistants: ask Claude to look, turn the camera and follow the cat](en/majestic-ai-assistant.md)
- [Majestic image stabilisation (`isp.dis`)](en/majestic-stabilisation.md)
- [Majestic AI noise reduction (`isp.aibnr`)](en/majestic-ai-noise-reduction.md)
- [Majestic usage research](en/majestic-research.md)
- [Majestic plugins](en/majestic-plugins.md)
- [Raw editor](en/raw-editor.md)
- [Dust on the sensor glass: finding it, and proving a clean took it away](en/sensor-dust.md)
- [Autofocus and manual focus](en/autofocus.md)
- [Very long exposure: telescopes, X-ray and other dark scenes](en/very-long-exposure.md)
- [Majestic audio: choosing a codec, sampling rate and bitrate](en/majestic-audio.md)
- [Soundcheck: setting audio levels by ear](en/audio-soundcheck.md)
- [Object detection: which cameras find people, and why Ingenic is different](en/object-detection.md)
- [Counting people and vehicles: lines, messages and a daily report](en/counting.md)
- [What the camera detects, and how to read it](en/analytics-metadata.md)
- [When something moves: clips, hooks and your own scripts](en/motion-events.md)
- [Encrypted recordings on the SD card](en/recording-encryption.md)
- [Changing the SD card on a running camera](en/sd-card-swap.md)
- [Is the SD card actually storing your footage?](en/sd-card-diagnostics.md)
- [Web interface](en/web-interface.md)
- [Setup access point (Wi-Fi onboarding)](en/setup-access-point.md)
- [Two cameras, one scene: the other camera's picture on this one](en/two-cameras-one-scene.md)
- [Factory reset and the unclaimed camera](en/first-boot.md)
- [Upgrade firmware](en/sysupgrade.md)
- [Moving between lite and ultimate without a UART](en/lite-ultimate-migration.md)
- [NAND flash layouts](en/nand-rootfs-layouts.md)
- [NOR flash layout (split: one firmware.bin)](en/nor-split-layout.md)
- [Failsafe mode and recovery](en/failsafe-recovery.md)
- [Nightly builds, dated releases, and bisect](en/nightly-builds-and-bisect.md)
- [Automatic image tuning](en/automatic-image-tuning.md)
- [Image quality tuning](en/image-quality-tuning.md)
- [Memory tuning](en/memory-tuning.md)
- [Using ipctool](en/example-ipctool.md)
- [Board specific GPIO settings list](en/gpio-settings.md)
- [Finding out what a pin is wired to](en/finding-a-gpio.md)
- [Telling a camera about its own hardware](en/per-device-settings.md)
- [ACMEv2](en/acme-v2.md)
- [WiFi XM530](en/wifi-xm530.md)
- [How an IR-cut filter is driven](en/ircut-filter.md)
- [Playing tunes on the IR-cut filter](en/ircut-tunes.md)
- [Automatic night mode without light sensor](en/auto-night-mode-without-light-sensor.md)
- [ZeroTier setup](en/zerotier.md)
- [Motor control](en/motors.md)
- [Pan and tilt from the Live page: the knob, double-tap to centre, drag to steer](en/ptz-live.md)
- [A pan/tilt head beside the lens, on a wire or over the network](en/ptz-head.md)

### FPV

- [Frequently Asked Question (FAQ) for FPV](en/fpv-faq.md)
- [General Info](en/fpv-general.md)
- [OpenIPC AIO "Mario"](en/fpv-openipc-aio-mario.md)
- [OpenIPC AIO "UltraSight"](en/fpv-openipc-aio-ultrasight.md)
- [OpenIPC AIO "Thinker"](en/fpv-openipc-aio-thinker.md)
- [Guide to configure an FPV camera and groundstation](en/archive/fpv-step-by-step-guide.md)
- [Steps from buy to fly](en/fpv-from-buy-to-fly.md)
- [OpenIPC as FPV system](en/fpv.md)
- [Sigmastar FPV devices](en/fpv-sigmastar.md)
- [OpenIPC Alliance for FPV](en/fpv-openipc-alliance.md)
- [Ubuntu based groundstation](en/fpv-gs-ubuntu.md)
- [OrangePI 5 Ubuntu based groundstation](en/fpv-ground-orange_pi5.md)
- [An Orange Pi 5 minimal VRX for Goggles](en/fpv-orange-pi-5-groundstation.md)
- [A selection of OpenIPC videos on YouTube](en/fpv-youtube.md)
- [RunCam WiFiLink based on OpenIPC](en/fpv-runcam-wifilink-openipc.md)
- [Radxa based groundstation](en/fpv-radxa.md)
- [The mavfwd tool](en/fpv-mavfwd.md)

### Troubleshooting

- [Network does not work on hi35xx](en/trouble-network-hi35xx.md)
- [Majestic does not work, camera reboots](en/trouble-majestic.md)
- [Load average looks impossibly high](en/trouble-load-average.md)
- [Sigmastar unbrick instructions](en/sigmastar-unbrick.md)
- [Novatek unbrick over Ethernet](en/novatek-unbrick.md)
- [Ingenic T31 unbrick with SD card](en/ingenic-t31-unbrick-with-sd-card.md)

### Equipment

- [Equipment for flashing](en/equipment-flashing.md)
- [CH341A programmer voltage fix](en/hardware-programmer-ch341a-voltage-fix.md)
- [Flash Chip Interfacing](en/flash-chip-interfacing.md)

### Development

- [Boot device with NFS](en/dev-nfs-boot.md)
- [FFMPEG usage](en/dev-ffmpeg-usage.md)
- [Kernel configuration for adding new platforms](en/integration-kernel.md)
- [List of supported sensors](en/firmware-sensors.md)
- [Visual sensor identification](en/visual_sensor_identification.md)
- [List of OpenIPC Buildroot packages](en/dev-buildroot-packages.md)
- [Firmware development guide](en/source-code.md)
- [Bug reports](https://github.com/OpenIPC/firmware/issues)
- [Buildroot User Manual](https://buildroot.org/docs.html)
- [U-Boot Documentation](https://u-boot.readthedocs.io/)
- [Adding USB driver](en/adding-usb-driver.md)
- [Reading SPI flash unique ID](en/dev-flash-unique-id.md)
- [Frame timestamps & time synchronization](en/timestamps-and-time-sync.md)

### Help, Tips, and Tricks

- [Frequently Asked Question (FAQ)](en/faq.md)
- [U-Boot Tips](en/help-uboot.md)
- [Web UI Help](en/help-webui.md)
- [Interesting tricks](en/dev-tricks.md)
- [Glossary](en/glossary.md)

### Hardware

- [SoC manufacturers](en/hardware-soc-manufacturers.md)
- [Image sensors manufacturers](en/hardware-sensor-manufacturers.md)
- [IPC boards manufacturers](en/hardware-board-manufacturers.md)

### Cameras

- [AHD2NET converter](en/device-ahd2net-converter.md)
- [Chacon IPCAM-RI01](en/device-chacon-ipcam-ri01.md)
- [Dahua DH-IPC-HFW2449SP-S-IL](en/device-dahua-dh-ipc-hfw2449sp-s-il.md)
- [Smartwares CIP-37210](en/device-smartwares-cip-37210.md)
- [Foscam X5](en/device-foscam-x5.md)
- [TP-Link Tapo C110](en/device-tapo-c110.md)
- [TP-Link Tapo C120](en/device-tapo-c120.md)
- [VStarcam pan/tilt (Hi3518EV200 + GC2023)](en/device-vstarcam-hi3518ev200-gc2023.md)
- [Xiaomi Mi Camera 2K (MJSXJ03HL)](https://github.com/OpenIPC/device-mjsxj03hl/)
- [ATOM Cam / Hualai / Wyze](en/device-wyze-integration.md)
- [Digitus DN-16048 Optizoom](en/device-digitus-dn16048.md)
- [XiongMai IPG-53H20AF](en/device-ipg-53h20af.md)
- [XiongMai X6E-WEQ two-lens pan/tilt (XM535D1 + 2 x SC2331)](en/device-xm-x6e-weq.md)
- [NVR3520D-V1.1 / MN801WN NVR (Hi3520D V100)](en/device-nvr3520d-v1.1.md)
- [XiongMai NBD6808T-PL NVR (Hi3520DV200)](en/device-xm-nbd6808t-pl.md)
- [XiongMai NBD88X09S-KL NVR (XM8536D)](en/device-xm-nbd88x09s-kl.md)
- [LSC Smart Connect Video Doorbell (2021)](en/device-lsc-smart-connect-video-doorbell-2021.md)
- [Uniojo T5826HCA-M01](en/device-uniojo-t5826hca.md)
- [Asecam/Vatilon PB1](en/device-asecam-vatilon-pb1.md)
- [ASECAM 8MP / Vatilon H80 (Hi3516CV613, GC4653)](en/device-asecam-vatilon-h80.md)
- [Tuya F1602-D2 pan/tilt (FH8852V200 + MIS4001)](en/device-tuya-f1602-d2-fh8852v200.md)

### Software

- [List of Software for Recording Video](en/software-video-recording.md)

### Integrations

- [Self-hosted cloud camera](en/howto-self-hosted-cloud-camera.md)
- [Integrate Frigate NVR with OpenIPC](en/howto-frigate-integration.md)
- [HomeKit integration](en/homekit-integration.md)
- [Home Assistant over MQTT](en/majestic-mqtt.md)
- [Home Assistant generic camera](en/home-assitantant-view.md)
- [Home Assistant PTZ control](en/home-assitantant-PTZ_bashIntegration.md)
- [Build your own doorbell from any OpenIPC camera](en/howto-doorbell-from-camera.md)
- [tinyCam Monitor (Android) over ONVIF](en/howto-tinycam-onvif.md)
- [Live streaming to Telegram](en/howto-streaming-telegram.md)
- [YouTube streaming](en/youtube-streaming.md)

### Packages

- [Vtun](en/package-vtun.md)
- [WireGuard](en/package-wireguard.md)

### Subprojects

- [coupler](https://openipc.org/coupler)
- [firmware](https://openipc.org/firmware)
- [ipctool](https://openipc.org/ipctool)
- [Firmware Partitions Calculation](https://themactep.com/tools/firmware-partitions-calculation)

### Our resources

- [OpenIPC](https://openipc.org/?ref=readme)
- [Releases in GitHub](https://github.com/OpenIPC/firmware/releases/tag/latest)
- [Releases in Telegram](https://t.me/s/openipc_dev)
- [OpenCollective](https://opencollective.com/openipc)
- [Twitter](https://twitter.com/OpenIPC)
- [Telegram](https://openipc.org/our-channels?ref=readme)

### Roadmap

- [ToDo](en/todo-all.md)
- [Developers](en/contribute.md)
- [Notes from old sources](en/notes-for-resorting.md)

### Reference Book

- [Company names](en/company-names.md)
- [Dahua Naming Rule](https://dahuawiki.com/Name_Rule)
- [Hikvision IP Camera Model Naming Convention](https://www.vueville.com/home-security/cctv/ip-cameras/hikvision-network-camera-guide/#model-naming-convention)

### Resources for recycling and integration

- [https://github.com/OpenIPC/camerasrnd](https://github.com/OpenIPC/camerasrnd)
- [https://openwrt.org/docs/techref/hardware/soc/soc.hisilicon.hi35xx](https://openwrt.org/docs/techref/hardware/soc/soc.hisilicon.hi35xx)

In Russian
----------

- [О проекте](ru/about.md)
- [Установка. Шаг за шагом.](ru/installation.md)
- [Установка на Anyka oQo ICF001 (AK3918AV100)](ru/install-anyka-oqo-icf001.md)
- [Установка OpenIPC на MBK-IP4510A / BS-F 015 (Rockchip RV1109, eMMC)](ru/install-mbk-ip4510a.md)
- [Настройка.](ru/configuration.md)
- [Настройки Wi-Fi](ru/wireless-settings.md)
- [Точка доступа первичной настройки (Wi-Fi онбординг)](ru/setup-access-point.md)
- [Сброс к заводским настройкам и «непринятая» камера](ru/first-boot.md)
- [Аварийный режим (failsafe) и восстановление камеры](ru/failsafe-recovery.md)
- [Переход между lite и ultimate без UART](ru/lite-ultimate-migration.md)
- [Модернизация адаптера USB2TT_004 для управления питанием.](ru/usb2ttl.md)
- [Программный переход с openipc-1.0 (OpenWrt) на openipc-2.x (Buildroot)](ru/upgrade-from-1.md)
- [Вопросы и ответы](ru/faq.md)
- [Хочу помочь!](ru/contribute.md)

### Варианты использования

- [Для FPV](ru/fpv.md)
- [Экшн-камера](ru/action-camera.md)
- [Распознавание автомобильных номеров в Majestic (SigmaStar, HiSilicon CV6xx, Goke V5x0, Novatek, Rockchip, Xiongmai)](ru/majestic-lpr.md)
- [Детектирование и подсчёт объектов с камер на OpenIPC](https://github.com/sw3nlab/webyolofox)
- Астрокамера
- Видеорегистратор

### Помощь

- [Веб-интерфейс](ru/help-webui.md)
- [Настройка отправки в Telegram](/ru/telegram_help_ru.md)

### Камеры

- [Switcam HS-303](ru/hardware-hs303.md)
- [Ростелекомовская камера с NAND](ru/hardware-rtk-nand.md)
- [Полезные ссылки](ru/resources.md)
- [Обзоры камер разных производителей](ru/reviews.md)
- [Hikvision DS-2CD2345F-IS](ru/hikvision-ds-2cd2345f-is.md)
- [Dahua DH-IPC-HFW2449SP-S-IL](ru/dahua-dh-ipc-hfw2449sp-s-il.md)
- [Ростелеком IPC-HFW1230SP/IPC-HDW1230SP](ru/rostelecom-ipc-hfw1230sp.md)
- [HiWatch DS-I122](ru/hiwatch-ds-i122.md)
- [Ростелеком IPC-HDW1230SP v3](ru/rostelecom-ipc-hdw1230sp_v3.md)

## Что можно прочитать про прошивку OpenIPC?

- [Часто задаваемые вопросы и ответы на них][faq1]
- [Заметки от Олега Левшина][faq3]

## Дискуссии

- [Дискуссия по дорожной карте проекта](ru/discussion-roadmap.md)
- [Дискуссия по watchdog и rtc](ru/discussion-watchdog.md)
- [Дискуссия по версиям Buildroot](ru/discussion-buildroot.md)
- [Дискуссия по проблемам и поддержке SPI FLASH](ru/discussion-flash.md)
- [Темы для дискуссий разработчиков](ru/discussion.md)

#### This is an open project, so you can help, too.

We try to collect, organize and share as much information regarding different
aspects of the project as we can. But sometimes we overlook things that seem
obvious to us, developers, but are not so obvious to end-users, people who are
less familiar with nuts and bolts behind the scene. That is why we set up this
wiki and let anyone having a GitHub account to make additions and improvements
to the knowledgebase. Read [How to contribute.](en/contribute.md)

[faq1]: https://github.com/OpenIPC/camerasrnd/blob/master/doc/XM-FAQ-ru.md
[faq3]: https://alarmsystem-cctv.ru/openipc-%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D1%82%D1%8B%D0%B9-%D0%BA%D0%BE%D0%BB%D0%BB%D0%B5%D0%BA%D1%82%D0%B8%D0%B2/
[logo]: images/logo_openipc.png
