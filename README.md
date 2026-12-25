# Dell i5-8265U (Whiskey Lake) Hackintosh: macOS Sequoia, OpenCore 1.0.6

[English](#english) | [Русский](#русский)

## Русский

EFI для ноутбука **Dell [ВПИШИ ТОЧНУЮ МОДЕЛЬ]** (PCI subsystem `1028:08BC`). Проверено на macOS Sequoia 15.8.5 на одном ноутбуке.

> ⚠️ Подходит только для такого же железа. На другой модели может не загрузиться. Сначала пробуй с флешки и сделай резервную копию данных. Всё на свой риск.

### Железо

| | |
|---|---|
| Процессор | Intel Core i5-8265U |
| Графика | Intel UHD 620, экран 1920×1080 |
| Звук | Realtek ALC236 |
| Wi-Fi / Bluetooth | Intel CNVi `8086:9df0` / `8087:0aaa` |
| Ethernet | Realtek RTL8111 |
| Тачпад | I2C, `DELL08BC` |
| SMBIOS | MacBookPro15,2 |

### Что работает

- Графика с ускорением, регулировка яркости
- Динамики
- Wi-Fi через системное меню (AirportItlwm), Bluetooth
- Тачпад с жестами, клавиатура
- Сон (с настройками `pmset` ниже)
- Звук запуска, как на маке

### Не проверено

Камера, микрофон, кнопки яркости, Ethernet с кабелем, HDMI, картридер, AirDrop и другие функции Continuity. Карта USB-портов сделана под этот ноутбук, проверь все разъёмы.

### Обязательно перед установкой

1. **Сгенерируй свои серийники.** В `config.plist` стоят заглушки. Возьми [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS), модель `MacBookPro15,2`, и заполни в `PlatformInfo → Generic`: `SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`. Не используй чужие и никому не показывай свои.
2. Скопируй папку `EFI` на раздел EFI флешки и загрузись с неё.
3. Когда всё заработает, перенеси `EFI` на внутренний диск. Старую папку сохрани.

Общая инструкция: [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/).

### После установки

Настройки сна:

```sh
sudo pmset -a hibernatemode 0 standby 0 powernap 0 proximitywake 0 tcpkeepalive 0
```

Чтобы грузиться сразу в macOS, поставь `Misc → Boot → ShowPicker` = `false`. Меню OpenCore потом открывается клавишей Esc при включении.

### Важно знать

- `AirportItlwm` здесь только для **Sequoia**. На другой версии macOS Wi-Fi не заработает, нужен другой кекст.
- `SecureBootModel` выключен, SIP включён.
- Яркость работает через `-igfxblr`. С `-igfxblt` на 15.8.5 не регулировалась.
- Тачпад работает благодаря `SSDT-I2C0-SPED.aml` и `ps2kbdonly=1`, не убирай их.

---

## English

EFI for a **Dell [EXACT MODEL HERE]** laptop (PCI subsystem `1028:08BC`). Tested with macOS Sequoia 15.8.5 on a single machine.

> ⚠️ For identical hardware only. It may not boot on other models. Test from a USB drive first and back up your data. Use at your own risk.

### Hardware

| | |
|---|---|
| CPU | Intel Core i5-8265U |
| Graphics | Intel UHD 620, 1920×1080 display |
| Audio | Realtek ALC236 |
| Wi-Fi / Bluetooth | Intel CNVi `8086:9df0` / `8087:0aaa` |
| Ethernet | Realtek RTL8111 |
| Trackpad | I2C, `DELL08BC` |
| SMBIOS | MacBookPro15,2 |

### Working

- Accelerated graphics and brightness control
- Speakers
- Wi-Fi from the native menu (AirportItlwm), Bluetooth
- Trackpad with gestures, keyboard
- Sleep (with the `pmset` settings below)
- Boot chime

### Not tested

Camera, microphone, brightness keys, Ethernet with a cable, HDMI, card reader, AirDrop and other Continuity features. The USB map was made for this laptop, so check every port.

### Before you install

1. **Generate your own serials.** `config.plist` contains placeholders. Use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) with `MacBookPro15,2` and fill in `SystemSerialNumber`, `MLB`, `SystemUUID` and `ROM` under `PlatformInfo → Generic`. Never use someone else's or share yours.
2. Copy the `EFI` folder to the EFI partition of a USB drive and boot from it.
3. Once everything works, copy `EFI` to the internal disk. Keep the old folder.

General guide: [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/).

### After installation

Sleep settings:

```sh
sudo pmset -a hibernatemode 0 standby 0 powernap 0 proximitywake 0 tcpkeepalive 0
```

To boot straight into macOS, set `Misc → Boot → ShowPicker` to `false`. Press Esc at startup to open the OpenCore menu.

### Good to know

- The included `AirportItlwm` is for **Sequoia** only. Other macOS versions need a different build.
- `SecureBootModel` is disabled, SIP is enabled.
- Brightness relies on `-igfxblr`. `-igfxblt` did not work on 15.8.5.
- The trackpad depends on `SSDT-I2C0-SPED.aml` and `ps2kbdonly=1`. Keep both.

---

## Credits

- [Acidanthera](https://github.com/acidanthera): OpenCore, Lilu, WhateverGreen, AppleALC, VirtualSMC, VoodooPS2, NVMeFix, RestrictEvents, BrightnessKeys, BlueToolFixup
- [OpenIntelWireless](https://github.com/OpenIntelWireless): itlwm / AirportItlwm, IntelBluetoothFirmware
- [laobamac](https://github.com/laobamac): AirportItlwm build for Sequoia
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) and the authors of the other kexts
- [Dortania](https://dortania.github.io): guides
- Original EFI this one is based on: **[ДОБАВЬ ССЫЛКУ НА АВТОРА / ADD LINK]**

All components belong to their authors and keep their own licenses. No macOS files are included.
