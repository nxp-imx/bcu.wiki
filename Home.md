# Board Remote Control Utilities(BCU) Release Notes

**Ver. 1.1.135**

**2026.12.23**

This page describes the `bcu_1.1.135` tag. The binaries and `BCU.pdf` will be available on the [BCU 1.1.135 release page](https://github.com/nxp-imx/bcu/releases/tag/bcu_1.1.135) once the release is published.

## Revision History

The 1.1.135 entry uses the tagged commit date (UTC). Dates from 1.1.124 through 1.1.132 are GitHub publication dates (UTC).

| **DATE** | **Release notes** | **DESCRIPTION** | **MODIFIED BY** |
| --- | --- | --- | --- |
| 2026.12.23 | [Bcu_1.1.135](#bcu_11135) | Release notes PDF, quieter PCT2075 initialization, and Snap `core24` | Clark Wang |
| 2026.12.3 | [Bcu_1.1.132](#bcu_11132) | Linux and Windows ARM64 binaries; S32N79-RDB power and temperature monitoring | Xiaoning Wang |
| 2026.6.22 | [Bcu_1.1.130](#bcu_11130) | Add `val_board_14` support | Xiaoning Wang |
| 2026.5.28 | [Bcu_1.1.129](#bcu_11129) | S32N79-RDB GPIO and RCON boot configuration; FTDI enumeration and serial number updates | Joseph Guo |
| 2025.12.4 | [Bcu_1.1.128](#bcu_11128) | Correct i.MX952 power groups | Xiaoning Wang |
| 2025.11.26 | [Bcu_1.1.125](#bcu_11125) | Add i.MX952 15x15 EVK support | Xiaoning Wang |
| 2025.11.5 | [Bcu_1.1.124](#bcu_11124) | i.MX952 19x19 EVK, BCUsd-PTC commands, automatic measurement range, and Windows build fix | Xiaoning Wang |
| 2025.10.22 | [Bcu_1.1.123](#bcu_11123) | Add i.MX943 OBX and i.MX93W EVK support | Xiaoning Wang |
| 2025.7.28 | [Bcu_1.1.120](#bcu_11120) | Remove upgrade and uuu commands | Xiaoning Wang |
| 2025.5.7 | [Bcu_1.1.118](#bcu_11118) | Correct the gpio name for imx943evk19a0 and imx943evk19b1 | Xiaoning Wang |
| 2025.5.6 | [Bcu_1.1.117](#bcu_11117) | Fix eeprom content of imx943evk19b1 | Xiaoning Wang |
| 2025.4.29 | [Bcu_1.1.115](#bcu_11115) | Add i.MX943 19x19 EVK proto1 and proto2 support<br>Some bug fixes. Please pay attention to [NOTE in List of available commands & their functions](#22-list-of-available-commands--their-functions) | Xiaoning Wang |
| 2024.9.2 | [Bcu_1.1.100](#bcu_11100) | Some bug fixes. Please pay attention for [the usage of M7 UART on i.MX95](#371-imx95-m7-uart-console-usage). | Xiaoning Wang |
| 2024.8.1 | [Bcu_1.1.92](#bcu_1192) | Add imx8ulpwatchref board support | Xiaoning Wang |
| 2024.7.4 | [Bcu_1.1.89](#bcu_1189) | i.MX91 boot mode fix | Xiaoning Wang |
| 2024.6.4 | [Bcu_1.1.88](#bcu_1188) | Add i.MX93 14x14 EVK support | Xiaoning Wang |
| 2024.5.8 | [Bcu_1.1.79](#bcu_1179) | Add i.MX95 15x15 EVK support<br>Add i.MX91 11x11 EVK support<br>Add i.MX91 QSB support | Xiaoning Wang |
| 2023.12.15 | [Bcu_1.1.75](#bcu_1175) | Add i.MX95 19x19 EVK support<br>Show SN when use lsftdi command | Xiaoning Wang |
| 2023.6.6 | [Bcu_1.1.68](#bcu_1168) | Remove the unsupported gpio pins on imx93qsb | Xiaoning Wang |
| 2023.5.16 | [Bcu_1.1.67](#bcu_1167) | Add some new boards support | Xiaoning Wang |
| 2022.4.22 | [Bcu_1.1.52](#bcu_1152) | Add imx93evk11 support | Xiaoning Wang |
| 2022.3.16 | [Bcu_1.1.47](#bcu_1147) | Add imx8ulpwatchval support | Xiaoning Wang |
| 2022.3.8 | [Bcu_1.1.45](#bcu_1145) | Add imx8ulpevkb2 support | Xiaoning Wang |
| 2021.12.13 | [Bcu_1.1.38](#bcu_1138) | Bug fix | Xiaoning Wang |
| 2021.10.26 | [Bcu_1.1.37](#bcu_1137) | Support i.MX8ULP-EVK9 | Xiaoning Wang |
| 2021.9.15 | [Bcu_1.1.36](#bcu_1136) | Support temperature sensor | Xiaoning Wang |
| 2021.8.31 | [Bcu_1.1.35](#bcu_1135) | Support server function | Xiaoning Wang |
| 2021.8.12 | [Bcu_1.1.30](#bcu_1130) | Support val_board_2 | Xiaoning Wang |
| 2021.8.2 | [Bcu_1.1.29](#bcu_1129) | Improve sampling speed | Xiaoning Wang |
| 2021.6.8 | [Bcu_1.1.28](#bcu_1128) | Add DXL EVK C1 board support;<br>Bug fix | Xiaoning Wang |
| 2021.5.6 | [Bcu_1.1.26](#bcu_1126) | Fix the path of bcu_config.yaml | Xiaoning Wang |
| 2021.4.2 | [Bcu_1.1.25](#bcu_1125) | License check | Xiaoning Wang |
| 2021.3.19 | [Bcu_1.1.24](#bcu_1124) | Add OpenOCD debug usage([Section 2.7](#27-openocd-remote-debug-usage)) | Xiaoning Wang |
| 2021.3.9 | [Bcu_1.1.24](#bcu_1124) | Fix upgrade extension name issue;<br>Remove the comma at the end of every line of csv file;<br>Support Snap Store | Xiaoning Wang |
| 2021.3.1 | [Bcu_1.1.18](#bcu_1118) | Generate executable files separately for Ubuntu20;<br>Bug fixes; | Xiaoning Wang |
| 2021.1.26 | [Bcu_1.1.7](#bcu_117) | Support imx8ulpevk;<br>Improve get boot mode print;<br>Add -boothex= and -bootbin= to support setting more boot mode by users; | Xiaoning Wang |
| 2021.1.12 | [Bcu_1.1.1](#bcu_111) | Support macOS 11.x;<br>Improve yaml config file version update function | Xiaoning Wang |
| 2021.1.7 | [Bcu_1.0.253](#bcu_10253) | Change -avg to -stats to dump all avg/max/min values in dump file; | Xiaoning Wang |
| 2020.12.11 | [Bcu_1.0.246](#bcu_10246) | Add imx8ulpevk board support;<br>Add imx8mpevkpwra1 support;<br>Improve the eeprom check function. | Xiaoning Wang |
| 2020.11.27 | [Bcu_1.0.237](#bcu_10237) | Add dump_avg when dump data to csv file in monitor function.<br>Disable auto find board function in default. | Xiaoning Wang |
| 2020.11.5 | [Bcu_1.0.230](#bcu_10230) | Add FTDI and AT24Cxx EEPROM support for Linux and Windows version;<br>Support auto recognize board by reading eeprom data | Xiaoning Wang |
| 2020.9.1 | [Bcu_1.0.220](#bcu_10220) | Add the get_boot_mode command to read the boot mode set by BCU;<br>Fix https access issue | Xiaoning Wang |
| 2020.9.1 | [Bcu_1.0.216](#bcu_10216) | Fix dump file rail name issue;<br>Fix the problem of low data accuracy of GROUP in dump file | Xiaoning Wang |
| 2020.8.25 | [Bcu_1.0.212](#bcu_10212) | add \[-hold=\] option for reset command and bug fix | Xiaoning Wang |
| 2020.8.18 | [Bcu_1.0.209](#bcu_10209) | Add get_level command and bug fix | Xiaoning Wang |
| 2020.8.14 | [Bcu_1.0.205](#bcu_10205) | Update imx8dxlevk sense resistors’ value | Xiaoning Wang |
| 2020.8.13 | [Bcu_1.0.203](#bcu_10203) | Add onoff command<br>Support imx8dxlevk-proto1b | Xiaoning Wang |
| 2020.8.6 | [Bcu_1.0.195](#bcu_10195) | show rms values for power as well when set \[-rms\] options | Xiaoning Wang |
| 2020.7.28 | [Bcu_1.0.184](#bcu_10184) | fix the bipolar flag lost issue | Xiaoning Wang |
| 2020.7.16 | [Bcu_1.0.179](#bcu_10179) | Add function to download PDF version of release note | Xiaoning Wang |
| 2020.7.16 | [Bcu_1.0.177](#bcu_10177) | Add version compare function | Xiaoning Wang |
| 2020.7.14 | [Bcu_1.0.175](#bcu_10175) | Use bipolar as default | Xiaoning Wang |
| 2020.7.13 | [Bcu_1.0.173](#bcu_10173) | Add libcurl as a static lib on Linux version | Xiaoning Wang |
| 2020.7.8 | [Bcu_1.0.166](#bcu_10166) | Add hwfilter, bipolar and upgrade functions | Xiaoning Wang |
| 2020.7.1 | [Bcu_1.0.158](#bcu_10158) | Add groups editing function in the configuration file | Xiaoning Wang |
| 2020.6.18 | [Bcu_1.0.153](#bcu_10153) | Add groups for 8dxlevk and 8mpevkpwr | Xiaoning Wang |
| 2020.5.15 | [Bcu_1.0.151](#bcu_10151) | Switch libyaml to submodule | Xiaoning Wang |
| 2020.5.12 | [Bcu_1.0.139](#bcu_10139) | Support 8MPDDR3L and some new features about config file | Xiaoning Wang |
| 2020.5.6 | [Bcu_1.0.133](#bcu_10133) | Support yaml config file | Xiaoning Wang |
| 2020.4.29 | [Bcu_1.0.130](#bcu_10130) | Support two i.MX8MP VDBs | Xiaoning Wang |
| 2020.4.7 | [Bcu_1.0.128](#bcu_10128) | New features & bug fix | Xiaoning Wang |
| 2020.3.31 | [Bcu_1.0.119](#bcu_10119) | New features & bug fix | Xiaoning Wang |
| 2020.3.27 | [Bcu_1.0.117](#10115-10117) | Create this doc | Xiaoning Wang |

## Contents

- [1 Introduction](#1-introduction)
  - [1.1 Running environment](#11-running-environment)
  - [1.2 License](#12-license)
- [2 Usage Examples](#2-usage-examples)
  - [2.1 Typical Usage](#21-typical-usage)
  - [2.2 List of available commands & their functions](#22-list-of-available-commands--their-functions)
  - [2.3 General options for all commands](#23-general-options-for-all-commands)
  - [2.4 Options for specific command](#24-options-for-specific-command)
  - [2.5 EEPROM & Multi-boards usage](#25-eeprom--multi-boards-usage)
  - [2.6 Power measurement and dump in the background on Linux host](#26-power-measurement-and-dump-in-the-background-on-linux-host)
  - [2.7 OpenOCD remote debug usage](#27-openocd-remote-debug-usage)
  - [2.8 BCUsd-PTC temperature control](#28-bcusd-ptc-temperature-control)
- [3 Supported Platforms](#3-supported-platforms)
  - [3.1 i.MX8MP-EVK](#31-imx8mp-evk)
  - [3.2 i.MX8DXL-EVK](#32-imx8dxl-evk)
  - [3.3 i.MX8ULP-EVK series](#33-imx8ulp-evk-series)
  - [3.4 val_board_1](#34-val_board_1)
  - [3.5 val_board_2](#35-val_board_2)
  - [3.6 i.MX93 series](#36-imx93-series)
  - [3.7 i.MX95 series](#37-imx95-series)
  - [3.8 i.MX91 series](#38-imx91-series)
  - [3.9 i.MX943 series](#39-imx943-series)
  - [3.10 i.MX952 series](#310-imx952-series)
  - [3.11 S32N79-RDB](#311-s32n79-rdb)
  - [3.12 Additional board profiles](#312-additional-board-profiles)
- [4 Monitor Usage](#4-monitor-usage)
  - [4.1 Modify the measurement range](#41-modify-the-measurement-range)
  - [4.2 Hot-keys support](#42-hot-keys-support)
  - [4.3 Data display refresh rate](#43-data-display-refresh-rate)
  - [4.4 Dump data to .csv file](#44-dump-data-to-csv-file)
  - [4.5 Yaml config file usage](#45-yaml-config-file-usage)
  - [4.6 Some other options](#46-some-other-options)
- [5 Build Steps](#5-build-steps)
  - [5.1 Windows Version](#51-windows-version)
  - [5.2 Linux Version](#52-linux-version)
  - [5.3 macOS (Intel)](#53-macos-intel)
  - [5.4 macOS (Apple Silicon)](#54-macos-apple-silicon)
- [6 Release Notes](#6-release-notes)
- [7 Known issue](#7-known-issue)

## 1 Introduction

Welcome to BCU (Board Remote Control Utilities).

BCU is a software specially designed to control boards/platforms that support remote control. It provides functions such as on/off key operation, board reset, setting boot mode, controlling GPIO, and power measurement through the debug cable.

BCU runs on Windows, Linux, and macOS. Available functions depend on the selected [board profile](#3-supported-platforms).

- Remote Control function:
  ```sh
  ./bcu reset sd -board=imx8dxlevk
  ```
- Power measurement function:

  `./bcu monitor -hz=1 -board=imx8dxlevk`

  ![BCU power measurement display](images/power-measurement.png)

This document contains important information about the BCU software, including software features and their usages, known issues, and limitations on use.

Source code and more information are available in the [BCU GitHub repository](https://github.com/nxp-imx/bcu).

### 1.1 Running environment

| **Host** | **1.1.135 release binary** | **Requirements** |
| --- | --- | --- |
| Windows 10/11, x64 | `bcu.exe` | Install the x64 [FTDI D2XX driver](https://ftdichip.com/drivers/d2xx-drivers/). |
| Windows 11, ARM64 | `bcu_windows_arm64.exe` | Install the ARM64 FTDI D2XX driver, which provides `ftd2xx.dll`. |
| Linux, x86-64 or ARM64 | `bcu` or `bcu_ubuntu_arm64`, respectively | Both are built on Ubuntu 20.04. Install the runtime libraries below. |
| macOS, Apple Silicon | `bcu_mac` | The release build uses ARM64 Homebrew libraries in `/opt/homebrew`. Run `brew install libftdi libusb libyaml` and `chmod +x bcu_mac`. For Intel Macs or if the binary is incompatible with your macOS version, [build locally](#5-build-steps) instead. |

**Linux release binaries**

```sh
sudo apt-get install libftdi1-2 libusb-1.0-0 libyaml-0-2
chmod +x bcu
./bcu version
```

On ARM64, use `bcu_ubuntu_arm64` in place of `bcu`. For non-root USB access, have an administrator install the [FTDI udev rule](https://github.com/nxp-imx/bcu/blob/bcu_1.1.135/snap/local/udev/70-bcu-nxp-ftdi.rules) in `/etc/udev/rules.d/`, run `sudo udevadm control --reload-rules`, and reconnect the FTDI device. The rule grants access to the active local seat and to members of `dialout`. For SSH or headless use, if needed, run `sudo usermod -aG dialout "$USER"` and log out and back in.

**Linux Snap**

The 1.1.135 Snap recipe uses the `core24` runtime. Use a host with `snapd` and `core24` support. The Snap Store package may differ from the GitHub release version; check `bcu-nxp version` after installation.

```sh
sudo snap install bcu-nxp
sudo snap connect bcu-nxp:raw-usb
sudo snap run bcu-nxp lsftdi
```

Connect `raw-usb` only if it is not already connected. A strict install does not install host udev rules; use `sudo snap run bcu-nxp` for USB access or install the rule above for non-root use.

On Ubuntu with AppArmor, `sudo snap install --devmode bcu-nxp` opts out of strict confinement. Packages built with the 1.1.135 recipe provision the FTDI rule on install or refresh in devmode. For packages without that hook, install the rule manually as described above. After the rule grants access, run `bcu-nxp` without an alias. For an existing devmode install, use `sudo snap refresh bcu-nxp --devmode`. Reconnect the device if permissions have not yet updated.

### 1.2 License

BCU is licensed under the BSD 3-Clause license. See [LICENSE](https://github.com/nxp-imx/bcu/blob/bcu_1.1.135/LICENSE).

## 2 Usage Examples

### 2.1 Typical Usage

`./bcu COMMAND [OPTIONS]`

Use the executable for your host from [Section 1.1](#11-running-environment). The examples use `./bcu` with USB access already configured. On Windows, use `.\bcu.exe` or `.\bcu_windows_arm64.exe`; for Snap, use `bcu-nxp`. Square brackets in command syntax indicate optional arguments and are not typed.

1.  Connect the host to the board through the FTDI debug USB cable.
2.  Power on the board.
3.  Run `lsftdi` and copy the target's `location_id` into `-id=ID` when multiple boards are connected. This is not the FTDI serial number.
    ```text
    ./bcu lsftdi
    ```
4.  Find the board's `-board=` value.
    ```text
    ./bcu lsboard
    ```
5.  List the board's GPIO names.
    ```text
    ./bcu lsgpio -board=imx8dxlevk
    ```
6.  List the available boot modes.
    ```text
    ./bcu lsbootmode -board=imx8dxlevk
    ```
7.  Reset the board and boot from SD.
    ```text
    ./bcu reset sd -board=imx8dxlevk
    ```
8.  Monitor power and save a CSV file.
    ```text
    ./bcu monitor -board=imx8dxlevk -dump=power.csv
    ```
9.  Set the boot mode without resetting the board.
    ```text
    ./bcu set_boot_mode emmc -board=imx8dxlevk
    ```
10. Drive the ON/OFF GPIO low, then wait 3 seconds before the command exits. Use `onoff` if you want to press and release the button.
    ```text
    ./bcu set_gpio onoff 0 -hold=3000 -board=imx8dxlevk
    ```
11. Read a GPIO level.

    `./bcu get_level pmic_stby -board=imx8dxlevk`

### 2.2 List of available commands & their functions

| **Commands** | **Descriptions** |
| --- | --- |
| `reset [BOOTMODE_NAME]`<br>`[-boothex=] [-bootbin=]`<br>`[-delay=] [-hold=] [-keep]` | Initialize remote control and reset the board using the selected boot mode. |
| `onoff [-hold=] [-keep]` | Simulate pressing and releasing ON/OFF. The default press is 500 ms. |
| `init [BOOTMODE_NAME]`<br>`[-boothex=] [-bootbin=]` | Enable remote control and configure the boot mode without resetting. On boards that expose a boot mode during initialization, BCU tries `sd` if no mode is supplied; specify a valid mode explicitly. |
| `deinit` | Disable BCU remote control. |
| `monitor`<br>`[-dump] [-dump=] [-stats] [-pmt]`<br>`[-nodisplay] [-hz=] [-rms]`<br>`[-hwfilter] [-unipolar] [-temp] [-autoranging]` | Monitor rail voltage, current, and power, with optional CSV output. |
| `server [-hwfilter] [-unipolar]` | Serve power readings over TCP. See [server usage](#461-server-function). |
| `eeprom`<br>`[-w] [-r] [-erase] [-wsn=] [-w_ftdi_sn=]`<br>`[-brev=] [-srev=] [-sn=]` | Read or program board-identification EEPROM data. Specify the board profile for `-w`. |
| `temp` | Read the SoC temperature in °C on boards with a mapped sensor. |
| `ptc_set_target [-ptc_temp=] [-ptc_onoff=] [-ptc_sensor=]` | Set the BCUsd-PTC target temperature, enable state, or feedback sensor. |
| `ptc_set_curr_temp -ptc_temp=DEGREES` | Supply the current temperature to the PTC when the selected feedback source is `0`. |
| `ptc_get_temp` | Read the PTC temperature. |
| `ptc_get_is_stable` | Check whether the PTC temperature is stable. |
| `ptc_get_is_enable` | Check whether the PTC is enabled. |
| `get_level GPIO_NAME` | Read the level of a mapped FTDI or I²C expander GPIO. |
| `set_gpio GPIO_NAME STATE`<br>`[-delay=] [-hold=]` | Drive a GPIO high or low, or toggle it. |
| `set_boot_mode BOOTMODE_NAME`<br>`[-boothex=] [-bootbin=] [-cfg_addr=]` | Select a supported boot mode without resetting the board. On S32N79-RDB this writes the RCON EEPROM. |
| `get_boot_mode` | Read BCU's boot setting from the boot GPIOs or RCON EEPROM, depending on the board. |
| `lsftdi [-auto]` | List connected FTDI devices with their location IDs, serial numbers, and product descriptions. `-auto` probes board EEPROMs instead. |
| `lsboard` | List supported board profile names. |
| `lsbootmode` | List boot mode names for a selected board profile. |
| `lsgpio` | List GPIO names for a selected board profile. |
| `version` | Print the BCU version. |
| `help`, `-h` | Show available commands and options. |
| `conf_path`, `-cp` | Print the path of the active YAML configuration file. |

**NOTE:** `reset` and `onoff` disable remote control when they finish unless `-keep` is supplied. When BCU releases an FTDI channel, the serial port can reappear with a different port number. On S32N79-RDB, writing a boot mode to RCON EEPROM persists across resets; `-keep` is not needed to preserve that EEPROM data.

### 2.3 General options for all commands

| **Options** | **Descriptions** |
| --- | --- |
| `-board=MODEL` | Select the board profile. Use `lsboard` for valid names. Board-specific commands need a profile supplied explicitly or detected with `-auto`. |
| `-id=ID` | Select the target USB location. Copy `location_id` from `lsftdi`; use this when more than one board is connected. |
| `-auto` | Identify a board with programmed EEPROM data. Use `-auto -id=ID` to probe only the selected location. See [Section 2.5](#25-eeprom--multi-boards-usage). |
| `BOOTMODE_NAME` | Select a boot mode from `lsbootmode -board=MODEL`. With `reset` and no mode selected, GPIO-boot boards use their physical boot switches; S32N79-RDB uses its existing RCON EEPROM contents. |
| `-boothex=VALUE`, `-bootbin=VALUE` | Supply a raw boot mode value on boards that do not need a separate boot configuration. For example, `reset -board=imx8dxlevk -boothex=0x03` or `reset -board=imx8dxlevk -bootbin=0011` selects SD. For i.MX8ULP EVK boards and S32N79-RDB, use the named modes. |

### 2.4 Options for specific command

- `reset` command

| **Options** | **Descriptions** |
| --- | --- |
| `-delay=MS` | Wait before asserting reset. |
| `-hold=MS` | Time to hold reset asserted. If omitted, use the board profile's default. |
| `-keep` | Leave BCU remote control enabled when `reset` or `onoff` finishes. Run `deinit` when finished. |

- `monitor` command

| **Options** | **Descriptions** |
| --- | --- |
| `-dump` | Write sample data to `monitor_record.csv`. |
| `-dump=FILENAME` | Write to a specified file. BCU appends `.csv` if the filename does not already end in `.csv`. |
| `-stats` | On a normal stop with `Ctrl+C` or `SIGINT`, add AVG/MAX/MIN for voltage, current, and power groups to the standard CSV. Not used with `-pmt`. |
| `-pmt` | Use PMT-compatible columns when dumping. Combine with `-dump` or `-dump=FILENAME`. |
| `-nodisplay` | Disable the live table and enable CSV output. It does not background the process by itself. |
| `-hz=RATE` | Limit terminal refresh to a positive rate in Hz (for example, `-hz=0.5`); this does not set the sampling rate. |
| `-rms` | Show RMS instead of the arithmetic average for current and power. |
| `-hwfilter` | Read PAC193x voltage and sense-voltage values from the hardware rolling-average registers. |
| `-unipolar` | Use the PAC's nonnegative current measurement mode instead of the default bipolar mode. The full-scale current depends on the rail's sense resistor. |
| `-temp` | Show SoC temperature on boards with a sensor; add it as the last CSV column when dumping. |
| `-autoranging` | Automatically switch configured sense resistors when the live monitor table is refreshed. Not effective with `-nodisplay`. |
| Hotkeys | See [Section 4.2](#42-hot-keys-support). |

- `eeprom` command

| **Options** | **Descriptions** |
| --- | --- |
| `-w` | Write defaults for the selected `-board=MODEL`. Optional overrides: `-brev=`, `-srev=`, `-sn=`. |
| `-r` | Print the board EEPROM fields. |
| `-erase` | Erase the board EEPROM. Check the target `-id=` before erasing. |
| `-brev=REV`, `-srev=REV` | With `-w`, override board revision or SoC revision (for example, `-brev=A0`). Use the revision of the actual hardware. |
| `-sn=NUMBER` | With `-w`, set the board's decimal serial number (for example, `-sn=123`). |
| `-wsn=NUMBER` | Update the board serial number in an already programmed EEPROM. Use instead of `-w`. |
| `-w_ftdi_sn=HEX` | Update the FTDI USB serial number on a board with a programmed FTDI EEPROM. Use one to six hexadecimal characters without `0x`. Unplug and reconnect USB to see the new serial in `lsftdi`. |

- `get_level` command

| **Options** | **Descriptions** |
| --- | --- |
| `[GPIO_NAME]` | Specify a GPIO pin to get its level. List of available GPIO can be found using `lsgpio` command |

- `set_gpio` command

| **Options** | **Descriptions** |
| --- | --- |
| `[-delay=DURATION]` | Set after DURATION ms |
| `[-hold=DURATION]` | Wait DURATION ms after setting the output. This option does not restore the previous level. |
| `[GPIO_NAME]` | Specify which GPIO pin should be set, list of available GPIO can be found using `lsgpio` command |
| `0`, `low` | Set the pin output low. |
| `1`, `high` | Set the pin output high. |
| `-toggle` | Invert the pin's output state. |

- `set_boot_mode` command

| **Options** | **Descriptions** |
| --- | --- |
| `BOOTMODE_NAME` | Select the named boot mode without resetting. Use `reset MODE` to also reset, or `init MODE` to enable remote control on a GPIO-boot board. |
| `-boothex=VALUE`, `-bootbin=VALUE` | See [Section 2.3](#23-general-options-for-all-commands). |
| `-cfg_addr=0xNN` | Override the RCON EEPROM write start address on [S32N79-RDB](#311-s32n79-rdb). Not a GPIO boot option. |

### 2.5 EEPROM & Multi-boards usage

The 8MPLUSLPD4-CPU profile (`imx8mpevk`) does not support EEPROM identification. Board-identification EEPROM can be an I²C or FTDI EEPROM, depending on the profile. It is separate from the S32N79-RDB RCON boot EEPROM.

*Table: Board Configuration Data* shows all the useful information about the board stored in the EEPROM (just using imx8mpevkpwra0 as an example).

When using the board for the first time, the user may need to manually write information about the board once. Otherwise, the automatic identification function of BCU and PMT will not be used.

**Table : Board Configuration Data**

<table>
<thead>
<tr class="header">
<th><p>Information</p></th>
<th><p>Address of EEPROM</p></th>
<th><p>Data(example)</p></th>
<th><p>Comments</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>BOARD_ID</p></td>
<td><p>0x1A</p></td>
<td><p>NXP i.MX8MP EVK PWR Board</p></td>
<td rowspan="2"><p>These two information are very important.</p>
<p>User must ensure they are set properly in the PMT Excel file.</p>
<p>In BCU, please provide the correct [-brev=] value in the command if you don’t use the default revision value.</p></td>
</tr>
<tr class="even">
<td><p>BOARD_REV</p></td>
<td><p>0x1C</p></td>
<td><p>A0</p></td>
</tr>
<tr class="odd">
<td><p>SOC_ID</p></td>
<td><p>0x1D</p></td>
<td><p>i.MX8MP</p></td>
<td><p>This is related to the [-board=] option and cannot be changed manually in BCU.</p></td>
</tr>
<tr class="even">
<td><p>SOC_REV</p></td>
<td><p>0x1E</p></td>
<td><p>A2</p></td>
<td><p>In BCU, please provide the correct [-srev=] value in the command if you don’t use the default revision value.</p></td>
</tr>
<tr class="odd">
<td><p>PMIC_ID</p></td>
<td><p>0x1F</p></td>
<td><p>PCA9450CHN</p></td>
<td rowspan="3"><p>These are related to the [-board=] option and cannot be changed manually in BCU.</p></td>
</tr>
<tr class="even">
<td><p>PMIC_REV</p></td>
<td><p>0x20</p></td>
<td><p>N/A</p></td>
</tr>
<tr class="odd">
<td><p>NBR_PWR_RAILS</p></td>
<td><p>0x21</p></td>
<td><p>27</p></td>
</tr>
<tr class="even">
<td><p>BOARD_SN</p></td>
<td><p>0x22</p></td>
<td><p>24 (example)</p></td>
<td><p>Board specific Serial Number, user defined (Range: 1~65535)</p></td>
</tr>
</tbody>
</table>

#### 2.5.1 The EEPROM checking sequence

For hardware operations on a board with identification EEPROM, BCU checks the stored board ID and revision against the selected profile. It skips this check for `eeprom`, `lsbootmode`, `lsgpio`, `lsftdi`, `lsboard`, `version`, `help`, and `conf_path`. Explicit `-auto` probing still reads the EEPROM to select a profile. Use `-board=` on boards without identification EEPROM, such as `imx8mpevk`, `imx8mpddr4`, and `imx8dxl_ddr3_evk`.

1.  If the EEPROM cannot be read or is unprogrammed, BCU may warn. Confirm the correct model and USB location before writing board data.

![Warning when EEPROM programming is required](images/eeprom-warning.png)

2.  If the stored revision does not match the selected profile, BCU stops. Use the profile matching the hardware; only rewrite identification data when it is incorrect or the hardware has been reworked.

![Warning when EEPROM board information does not match](images/eeprom-mismatch.png)

#### 2.5.2 Flash board configuration into EEPROM

Program identification data only on supported boards, after confirming the model and revision. This example writes the `imx8mpevkpwra0` template with SoC revision A2 and board serial number 123:

`./bcu eeprom -w -board=imx8mpevkpwra0 -brev=A0 -srev=A2 -sn=123`

> **NOTE:**<br>*If you are using the Windows version of BCU, please unplug and re-plug the serial cable after flashing the EEPROM when you can see the 93LC56/66 chip connected to FT4232 on the board.*
>
> *Otherwise, Windows will not be able to correctly recognize and open the FTDI chip after the serial number has been changed.*

Use the profile that matches the actual board, such as `imx8mpevkpwra0` or `imx8mpevkpwra1` for the corresponding 8MPLUSLPD4-PWR revision. If multiple boards are connected, add the target's `-id=ID`. If `-brev=`, `-srev=`, or `-sn=` is omitted, BCU uses that field's profile default. Supply revisions as an uppercase letter and digit, and the board serial number as a decimal integer from 1 to 65535.

Use `-wsn=` to change only the board serial number, or `-w_ftdi_sn=` to change the FTDI USB serial number on a profile with FTDI EEPROM support. These are separate fields; see [EEPROM command options](#24-options-for-specific-command).

![Writing board information to EEPROM](images/eeprom-write.png)

#### 2.5.3 Read EEPROM content

Read the board's identification fields using either an explicit profile or `-auto` for an already programmed board:

```sh
./bcu eeprom -r -board=imx8mpevkpwra0
./bcu eeprom -r -auto
```

![Reading board information from EEPROM](images/eeprom-read.png)

#### 2.5.4 Find the board on the host automatically by reading EEPROM

`-auto` identifies boards whose EEPROM has been programmed with BCU-compatible data. `-auto -id=ID` probes one USB location; `-auto -board=MODEL` can search connected boards for a single matching profile. If multiple boards share the same model, use `-id=ID` to disambiguate. To skip auto-detection, supply `-board=MODEL -id=ID` explicitly.

**NOTE:** EEPROM probing with `-auto` can temporarily interrupt other FTDI serial connections. Prefer explicit selection on a host with multiple boards or active serial sessions.

#### 2.5.5 How to get the value of `[-id=]`

Use `./bcu lsftdi` first. Copy the `location_id` value, not `serial_no` or the EEPROM `BOARD_ID`. Linux location IDs describe the USB port path (for example, `1-1`); Windows reports hexadecimal location IDs. Re-run `lsftdi` after moving a cable to another USB port.

For example, to reset the board at `1-1`:

```sh
./bcu reset sd -board=imx8mpevk -id=1-1
```

Use `./bcu lsftdi -auto` when you also need to identify board models by their programmed EEPROMs. See the probing limitation above.

### 2.6 Power measurement and dump in the background on Linux host

With non-root USB access configured, start a background capture and record its process ID. Add `-id=ID` when more than one board is connected.

```sh
./bcu monitor -board=imx8dxlevk -dump=power.csv -nodisplay -stats > bcu-monitor.log 2>&1 &
bcu_pid=$!
```

Stop it from the same shell with `SIGINT` so BCU can close the CSV and write the statistics footer:

```sh
kill -INT "$bcu_pid"
wait "$bcu_pid"
```

### 2.7 OpenOCD remote debug usage

BCU can enable the remote JTAG path on i.MX8MP and i.MX8DXL EVK setups. The following example is for `imx8mpevk`.

1.  Install [OpenOCD](https://openocd.org/pages/getting-openocd.html) with the FTDI adapter driver. Use its i.MX8MP EVK [interface configuration](https://github.com/openocd-org/openocd/blob/master/tcl/interface/ftdi/imx8mp-evk.cfg) and [board configuration](https://github.com/openocd-org/openocd/blob/master/tcl/board/imx8mp-evk.cfg).
2.  Connect the FTDI debug USB cable. Enable remote control and keep it enabled after the reset:
    ```sh
    ./bcu reset sd -board=imx8mpevk -keep
    ```
3.  Start OpenOCD, then connect a local debugger. The OpenOCD build must contain the i.MX8MP EVK scripts in its script search path.
    ```sh
    openocd -f interface/ftdi/imx8mp-evk.cfg -f board/imx8mp-evk.cfg
    ```
4.  When finished, stop OpenOCD and run `./bcu deinit -board=imx8mpevk` to release remote control.

### 2.8 BCUsd-PTC temperature control

The `ptc_*` commands require a connected BCUsd-PTC controller and a board profile with a `ptc` mapping: `imx95evk19`, `imx943evk19b1`, `nxp_custom_revB`, or `val_board_12`. This is separate from the board's SoC reading from `temp`.

| **Option** | **Use** |
| --- | --- |
| `-ptc_temp=DEGREES` | Use an integer in °C. With `ptc_set_target`, this sets the target. With `ptc_set_curr_temp`, it supplies the feedback temperature. |
| `-ptc_sensor=INDEX` | Select the feedback source with `ptc_set_target`. Use `0` for externally supplied feedback; other indices depend on the controller. |
| `-ptc_onoff=0` or `-ptc_onoff=1` | Disable or enable control with `ptc_set_target`. Check the target and feedback source before enabling. |

For example, read controller status without changing its settings:

```sh
./bcu ptc_get_temp -board=imx95evk19
./bcu ptc_get_is_stable -board=imx95evk19
./bcu ptc_get_is_enable -board=imx95evk19
```

## 3 Supported Platforms

Use the exact profile name from `bcu lsboard` with `-board=MODEL`. The table lists the profiles in 1.1.135. Use `lsgpio` and `lsbootmode` to check a profile's GPIO and boot mode names. Not every profile supports reset, EEPROM, power, or temperature measurement.

| **`-board=` value** | **Board/Platform and capabilities** |
| --- | --- |
| `imx8mpevk` | 8MPLUS-BB with 8MPLUSLPD4-CPU: reset, ON/OFF, GPIO, and remote JTAG. No power measurement or board-identification EEPROM. |
| `imx8mpevkpwra0`, `imx8mpevkpwra1` | 8MPLUS-BB with 8MPLUSLPD4-PWR, A0 or A1: adds power measurement and I²C EEPROM for auto-detection. |
| `imx8mpddr4` | i.MX8MP DDR4 VDB: power measurement. |
| `imx8dxlevk`, `imx8dxlevkc1` | i.MX8DXL EVK with LPDDR4: reset, ON/OFF, GPIO, power measurement, and I²C EEPROM. |
| `imx8dxl_ddr3_evk` | i.MX8DXL EVK with DDR3: reset, ON/OFF, GPIO, and power measurement; no identification EEPROM. |
| `imx8dxl_obx` | i.MX8DXL OrangeBox: boot and GPIO control, with I²C EEPROM support; no power measurement. |
| `imx8ulpevkb2`, `imx8ulpevk9` | i.MX8ULP EVK variants: boot control, power measurement, FTDI EEPROM, and a temperature sensor on `imx8ulpevk9`. |
| `imx8ulpwatchval`, `imx8ulpwatchuwb` | i.MX8ULP Watch profiles: power measurement. Only `imx8ulpwatchval` has an identification EEPROM mapping. |
| `val_board_1`, `val_board_2`, `val_board_3` | Validation boards: named boot modes, power measurement, temperature, and FTDI EEPROM. |
| `imx93evk11`, `imx93evk11b1`, `imx93wevk` | i.MX93 11x11 EVK or i.MX93W EVK: remote control, power and temperature measurement, and FTDI EEPROM. |
| `imx93evk14` | i.MX93 14x14 EVK: remote control, power measurement, and FTDI EEPROM. |
| `imx93qsb` | i.MX93 QSB: boot and GPIO control; no power measurement or identification EEPROM. |
| `imx91evk11`, `imx91qsb` | i.MX91 11x11 EVK and QSB: remote control, power and temperature measurement, and FTDI EEPROM. |
| `imx95evk19`, `imx95evk15` | i.MX95 19x19 and 15x15 EVKs: remote control, power and temperature measurement, and FTDI EEPROM. `imx95evk19` also has a PTC mapping. |
| `imx943evk19a0`, `imx943evk19b1`, `imx943obx` | i.MX943 19x19 EVKs and OrangeBox: remote control, power and temperature measurement, and FTDI EEPROM. `imx943evk19b1` also has a PTC mapping. |
| `imx952evk19`, `imx952evk15` | i.MX952 19x19 and 15x15 EVKs: remote control, power and temperature measurement, and FTDI EEPROM. |
| `s32n79rdb` | S32N79-RDB: GPIOs, RCON boot EEPROM, FTDI identification EEPROM, domain power measurement, and SoC temperature. |
| `val_board_4`, `val_board_5`, `val_board_6`, `val_board_8`, `val_board_9` | Validation profiles with power and temperature measurement; no named boot modes. |
| `val_board_7`, `val_board_10`, `val_board_11`, `val_board_12`, `val_board_14` | Additional validation profiles. See [Section 3.12](#312-additional-board-profiles) for differences. |
| `nxp_custom`, `nxp_custom_revB` | Custom profiles with power and temperature measurement. Rev B also has named boot modes and PTC control. |
| `bench_imx8qm`, `bench_imx8qm_revB`, `bench_imx8qxp`, `bench_imx8qxp_revB`, `bench_imx8mq`, `bench_imx6ull`, `bench_mcu` | Bench profiles with power and temperature measurement. Use `lsbootmode` to check which revisions provide named boot modes. |

FRDM EEPROM identifiers are reserved in the source but are not usable `-board=` profiles in 1.1.135.

### 3.1 i.MX8MP-EVK

Supported `BOOTMODE_NAME`:

| **SW4\[1/2/3/4\]** | **BOOTMODE_NAME** | **Boot mode** |
| --- | --- | --- |
| 0000 | fuse | Internal Fuses |
| 0001 | usb | USB Serial Download |
| 0010 | emmc | EMMC/USDHC3 |
| 0011 | sd | USDHC2 |
| 0100 | nand_256 | NAND 8-bit single device 256 page |
| 0101 | nand_512 | NAND 8-bit single device 512 page |
| 0110 | qspi_3b_read | QSPI 3B Read |
| 0111 | qspi_hyperflash | QSPI Hyperflash 3.3V |
| 1000 | ecspi | ecSPI Boot |
| 1110 | infinite_loop | Infinite Loop Mode |

The 8MPLUSLPD4-CPU profile (`imx8mpevk`) does not support `monitor` or identification `eeprom`. For 8MPLUSLPD4-PWR, select `imx8mpevkpwra0` or `imx8mpevkpwra1` according to the hardware revision. For example, on an A1 board:

```sh
./bcu monitor -board=imx8mpevkpwra1 -dump=power.csv
```

Alternatively, use `./bcu monitor -auto` when one board with a programmed EEPROM is connected.

### 3.2 i.MX8DXL-EVK

Supported `BOOTMODE_NAME`:

| **SW1\[1/2/3/4\]** | **BOOTMODE_NAME** | **Boot mode** |
| --- | --- | --- |
| 0000 | efuse | Internal Fuses |
| 1000 | usb | USB Serial Download |
| 0100 | emmc | EMMC |
| 1100 | sd | USDHC1 SD |
| 0010 | nand | NAND 128 page |
| 1010 | m4_infinite_loop | DFT BOOT MODE : M4 infinite loop |
| 0110 | spi | Flex SPI read  3b support |
| 1110 | dft_burnin_mode | DFT BURNIN MODE |

### 3.3 i.MX8ULP-EVK series

`imx8ulpevkb2` and `imx8ulpevk9` support the nine presets below. Use the named preset so BCU sets both the boot mode and configuration bits; `-boothex=` or `-bootbin=` alone does not set the configuration. The Watch profiles do not expose named boot modes.

| **BOOTMODE_NAME** | **BCU boot mode** | **BCU boot configuration** |
| --- | --- | --- |
| `fuse` | `0x00` | `0x00` |
| `usb` | `0x01` | `0x00` |
| `emmc_s` | `0x02` | `0x00` |
| `emmc_nor_lp` | `0x02` | `0x01` |
| `emmc_nor` | `0x02` | `0x02` |
| `nand_nor` | `0x02` | `0x12` |
| `nor_s` | `0x02` | `0x20` |
| `nor_nor_lp` | `0x02` | `0x21` |
| `nor_nor` | `0x02` | `0x22` |

### 3.4 val_board_1

val_board_1 supports 3 boot mode in BCU.

`BOOTMODE_NAME` for val_board_1:

| **BOOTMODE_NAME** | **Boot mode** |
| --- | --- |
| usb | USB Serial Download |
| emmc | Boot from EMMC |
| sd | Boot from SD |

### 3.5 val_board_2

val_board_2 supports 11 boot mode in BCU.

`BOOTMODE_NAME` for val_board_2:

| **SW1\[1/2/3/4\]** | **BOOTMODE_NAME** | **Boot mode** |
| --- | --- | --- |
| 0000 | fuse | Internal Fuses |
| 1000 | usb | USB Serial Download |
| 0100 | emmc | USDHC3(eMMC boot only, SD3 8-bit) |
| 1100 | sd | USDHC2(SD boot only, SD2) |
| 0010 | nand_256 | NAND 8-bit single device 256 page |
| 1010 | nand_512 | NAND 8-bit single device 512 page |
| 0110 | qspi_3b | QSPI 3B Read |
| 1110 | qspi_hyper | QSPI Hyperflash 3.3V |
| 0001 | ecspi | ecSPI Boot |
| 0111 | loop | Infinite Loop Mode |
| 1111 | test | Test Mode |

### 3.6 i.MX93 series

The i.MX93 11x11 EVK (A/B1), 14x14 EVK, QSB, and i.MX93W EVK profiles support 16 named boot modes. `val_board_3` uses the same mode list.

| **BOOTMODE_NAME** | **Boot mode** |
| --- | --- |
| fuse | Internal Fuses |
| usb | USB Serial Download |
| emmc | USDHC1 8-bit eMMC 5.1 |
| sd | USDHC2 4-bit SD3.0 |
| nor | FlexSPI Serial NOR |
| nand_2k | FlexSPI Serial NAND 2K page |
| infinite_loop |  |
| test_mode |  |
| m_fuse | Internal Fuses |
| m_usb | USB Serial Download |
| m_emmc | USDHC1 8-bit eMMC 5.1 |
| m_sd | USDHC2 4-bit SD3.0 |
| m_nor | FlexSPI Serial NOR |
| m_nand_2k | FlexSPI Serial NAND 2K page |
| m_infinite_loop |  |
| m_test_mode |  |

### 3.7 i.MX95 series

Support i.MX95-19x19-EVK(A) and i.MX95-15x15-EVK(A).

i.MX95 supports 12 boot modes in BCU. We usually use CORTEX-M boot.

`BOOTMODE_NAME` for i.MX95 boards:

| **BOOTMODE_NAME** | **Boot mode** |
| --- | --- |
| a_usb | USB Serial Download(Single boot) |
| a_emmc | USDHC1 8-bit eMMC 5.1 |
| a_sd | USDHC2 4-bit SD3.0 |
| a_nor | FlexSPI Serial NOR |
| a_nand_2k | FlexSPI Serial NAND 2K page |
| a_nand_4k | FlexSPI Serial NAND 4K page |
| usb | USB Serial Download (CORTEX-M boot) |
| emmc | USDHC1 8-bit eMMC 5.1 |
| sd | USDHC2 4-bit SD3.0 |
| nor | FlexSPI Serial NOR |
| nand_2k | FlexSPI Serial NAND 2K page |
| nand_4k | FlexSPI Serial NAND 4K page |

#### 3.7.1 i.MX95 M7 UART console usage

![i.MX95 M7 UART console and JTAG connections](images/imx95-m7-uart.png)

If this GPIO switch is connected to SxA by default, it will cause a continuous leakage current on the TDI and TMS pins.

To address this issue, we have now configured this GPIO switch to default to SxB during reset/init command. When M7 UART functionality is needed, BCU can be used to set FTA_SEL to enable UART functionality.

Keep remote control enabled with `-keep`, then select M7 UART. Replace `1-6` with the target board's location ID.

```sh
./bcu reset emmc -keep -board=imx95evk19 -id=1-6
./bcu set_gpio ft_fta_sel 0 -board=imx95evk19 -id=1-6
```

### 3.8 i.MX91 series

The i.MX91 11x11 EVK (`imx91evk11`) and 9x9 QSB (`imx91qsb`) support five named boot modes:

| **BOOTMODE_NAME** | **Boot mode** |
| --- | --- |
| fuse | Internal Fuses |
| usb | USB Serial Download |
| emmc | USDHC1 8-bit eMMC 5.1 |
| sd | USDHC2 4-bit SD3.0 |
| nor | FlexSPI Serial NOR |
| nand_2k | FlexSPI Serial NAND 2K page |

### 3.9 i.MX943 series

Supports i.MX943 19x19 EVK A0 (`imx943evk19a0`), EVK B1 (`imx943evk19b1`), and OrangeBox (`imx943obx`).

i.MX943 supports six named boot modes.

> **NOTE:**<br>*For the i.MX943-19x19-EVK(A0) board, the BCU can function properly only when the first pin of the SW7 DIP switch is set to ON.*
>
> *For the i.MX943-19x19-EVK(B1) board, set SW7-1 to OFF as reported by BCU. The documented EVK switch setting is `00xx` (`[0:3]`).*

`BOOTMODE_NAME` for i.MX943 boards:

| **BOOTMODE_NAME** | **Boot mode** |
| --- | --- |
| fuse | Internal fuse |
| usb | USB Serial Download |
| emmc | USDHC1 8-bit eMMC 5.1 |
| sd | USDHC2 4-bit SD3.0 |
| nor | Serial NOR |
| nand | XSPI Serial NAND |

### 3.10 i.MX952 series

The 19x19 (`imx952evk19`) and 15x15 (`imx952evk15`) EVKs support power and temperature measurement. The default power groups are `GROUP_SOC`, `GROUP_SOC_FULL`, and `GROUP_DRAM`; their rail membership differs by board. Both profiles support these boot modes:

| **BOOTMODE_NAME** | **Boot mode** |
| --- | --- |
| `usb` | USB Serial Download |
| `emmc` | eMMC |
| `sd` | SD card |
| `nor` | Serial NOR |
| `nand_2k` | Serial NAND, 2 KiB page |
| `nand_4k` | Serial NAND, 4 KiB page |

### 3.11 S32N79-RDB

Use `-board=s32n79rdb`. The board selects its boot source through the RCON EEPROM, not a boot-mode DIP switch. `set_boot_mode` programs the EEPROM; `get_boot_mode` reads back the boot setting. This is separate from the FTDI board-identification EEPROM managed by `eeprom`.

| **BOOTMODE_NAME** | **Boot source or configuration** |
| --- | --- |
| `mmc` | MMC |
| `octal-spi-nor` | Octal SPI NOR |
| `sd` | SD card |
| `custom` | Board-specific byte sequence. Supply a comma-separated list of `0xNN` bytes immediately after `custom`. |

For example, select SD and verify the persistent boot setting before resetting:

```sh
./bcu set_boot_mode sd -board=s32n79rdb
./bcu get_boot_mode -board=s32n79rdb
```

The presets write from offset `0x00`. Use `-cfg_addr=0xNN` only when the board's RCON layout calls for a different write offset; `get_boot_mode` still reads the preset offset. Add `-id=ID` when multiple boards are connected.

Use `./bcu monitor -board=s32n79rdb -temp` for PAC1934 rail readings and SA56004 SoC temperature, or `./bcu temp -board=s32n79rdb` for a single temperature reading. Power groups include `TOTAL`, `CORE_MAIN_0V77`, `APS0_1_RTU1_2_0V77`, `APS2_3_0V77`, `ALWAYS_ON`, `HKI`, `DDR`, `ANA_SD_1V5`, and `IO`. For GPIO names, use `./bcu lsgpio -board=s32n79rdb`.

### 3.12 Additional board profiles

| **Profile** | **Notes** |
| --- | --- |
| `val_board_7` | Uses the i.MX943 boot mode names and has power and temperature mappings. |
| `val_board_10` | Use the `*_imx8qm` or `*_imx8qxp` boot names as appropriate; for example, `sd_imx8qxp`. Has temperature sensing but no mapped power rails. |
| `val_board_11` | GPIO control, `emmc`/`sd`/`serial` boot modes, power measurement, and temperature sensing. |
| `val_board_12` | Power, temperature, and [BCUsd-PTC](#28-bcusd-ptc-temperature-control) support. No named boot modes. |
| `val_board_14` | Uses the i.MX95 boot mode names and the i.MX95 19x19 EVK power groups. Has FTDI EEPROM and temperature support. |

## 4 Monitor Usage

Run the power monitor on a profile with mapped power rails:

```sh
./bcu monitor -board=imx8dxlevk -dump=power.csv
```

Omit `-dump=power.csv` for display only. Add `-temp` only if the selected board has a mapped temperature sensor. See [monitor options](#24-options-for-specific-command).

### 4.1 Modify the measurement range

Press the case-sensitive letter shown next to a rail to switch its sense resistor when two ranges are available. The active range is marked with `*`.

![i.MX8DXL EVK measurement rail in the display](images/imx8dxl-measurement-range.png)

The screenshot illustrates the controls; use the live display for your board's key assignments and ranges. In the 1.1.135 `imx8dxlevk` defaults, `vdd_snvs_4p2` has one range (2000 mΩ, 50 mA full-scale magnitude). `vdd_main` has two (64 mΩ and 69800 mΩ, about 1562.5 mA and 1.4 mA).

Use `./bcu monitor -board=imx8dxlevk -autoranging` to switch automatically on rails with both sense resistors configured. Automatic switching runs during display refresh; it does not work with `-nodisplay`. If the hardware resistors have been reworked, update their actual values in [the YAML configuration](#45-yaml-config-file-usage).

### 4.2 Hot-keys support

| **Key** | **Action in the live monitor** |
| --- | --- |
| `1` | Reset averages (or RMS statistics). |
| `2` | Reset minimum and maximum values. |
| `3` | Reset both sets of statistics. |
| `4` | Cycle current units through mA, automatic, and µA. |
| `5` | On a board with reset support, prompt for a boot mode, reset the board, return range switches to their default state, and reset statistics. |
| `6` | Simulate a short ON/OFF press on a supported board without clearing statistics or changing sense resistors. |
| Rail letter | Switch that rail's measurement range if available. |
| `Ctrl+C` | Stop the monitor and close the CSV. |

### 4.3 Data display refresh rate

By default, the live table refreshes as samples are read. Set `-hz=` to limit how often the terminal is redrawn; for example, `-hz=0.5` sets a two-second refresh interval. This does not impose a sampling rate. Less frequent redraws can reduce terminal overhead, especially on Windows.

- Windows: `.\bcu.exe monitor -board=imx8dxlevk -hz=0.5`
- Linux: `./bcu monitor -board=imx8dxlevk -hz=0.5`

### 4.4 Dump data to .csv file

Use `-dump` to write `monitor_record.csv` or `-dump=power.csv` to choose a file. BCU overwrites an existing file at that path. Use `-pmt` with CSV output for PMT-compatible columns, or `-stats` on a standard CSV to add summary rows on exit.

Use `-nodisplay` to skip the live table while continuing to capture samples. For example:

```sh
./bcu monitor -board=imx8dxlevk -dump=power.csv -nodisplay -stats
```

Stop with `Ctrl+C` so the file is closed normally. For unattended Linux captures, see [Section 2.6](#26-power-measurement-and-dump-in-the-background-on-linux-host).

### 4.5 Yaml config file usage

BCU generates `bcu_config.yaml` when it first needs configuration. It is normally at `$HOME/bcu_config.yaml` on Linux/macOS or `%USERPROFILE%\bcu_config.yaml` on Windows, not next to the executable. Run `bcu conf_path` (or `bcu -cp`) with the same account and invocation you use for measurements to get the actual path, especially under `sudo` or Snap.

The following is an excerpt of the generated i.MX8DXL EVK configuration, not a standalone replacement file:

```yaml
config_version: bcu_1.1.135-0-ge17fa3f
boardname: imx8dxlevk
mappings:
    - on_board_5v0        : { rsense1: 10      , rsense2: 10      , show_id: 1  }
    - vdd_usb_3v3         : { rsense1: 1650    , rsense2: 1650    , show_id: 2  }
    - vdd_snvs_4p2        : { rsense1: 2000    , rsense2: 2000    , show_id: 7  }
    - vdd_main            : { rsense1: 64      , rsense2: 69800   , show_id: 8  } # Range: 1562.5 mA or 1.4 mA
    # Other generated mappings omitted here.
groups: # Keep this header.
    - GROUP_SOC           : "vdd_main,vdd_usb_3v3,3v3_enet,vdd_snvs_4p2,vdd_memc,vdd_ddr_vddq,vdd_ana,1v8_1,1v8_4,1v8_5"
    - GROUP_SOC_FULL      : "vdd_main,vdd_usb_3v3,3v3_enet,vdd_snvs_4p2,vdd_memc,vdd_ddr_vddq,vdd_ana,1v8_1,1v8_4,1v8_5,3v3_io,vdd_enet0_1p8_3p3,1v8_2,1v8_3"
    - GROUP_DRAM          : "ddr_vdd1,ddr_vdd2"
    - GROUP_PLATFORM      : "on_board_12v0"
    # Other generated groups omitted here.
```

If BCU rejects an edited file, move it aside as a backup and run BCU again to generate a clean file. Reapply the needed customizations to the new file.

**4.5.1 Re-config values of sensing resistances**

Use **milliohms** for both `rsense1` and `rsense2`. For a rail with one resistor, enter the same value in both fields. For example: `- on_board_5v0: { rsense1: 10, rsense2: 10, show_id: 1 }`.

For a switchable rail, use the actual resistance in each switch state. For example, on i.MX8MPEVK-PWR:

![Range switching circuit on i.MX8MPEVK-PWR](images/imx8mp-range-switching.png)

Fig. 1 Range switching circuit on i.MX8MPEVK-PWR

Example mapping: `- nvcc_snvs_1v8: { rsense1: 10000, rsense2: 509000, show_id: 10 }`.

When NCP45541 is enabled, R78 is bypassed. The sense resistance is R83 (10 Ω), corresponding to the wider range (`rsense1: 10000`). When it is disabled, the resistance is R78 + R83 (509 Ω), corresponding to the more sensitive range (`rsense2: 509000`). Preserve the structure and indentation of the generated file when editing it.

**4.5.2 Range selection**

Use the live monitor keys or `-autoranging` as described in [Section 4.1](#41-modify-the-measurement-range). The former `israngefixed` and `extra_sr` configuration fields are not used in 1.1.135.

**4.5.3 Re-config the display order of the rails**

Use positive `show_id` values to order the rails. Set `show_id: 0` to hide a rail from the live table and CSV instead of deleting its mapping.

**4.5.4 Re-config the group settings**

Edit the list under the board's `groups:` header to add, change, or remove power sums. Each group uses a quoted, comma-separated list of rail names from the same board's `mappings`. The limit is 10 groups per profile, including defaults. For example, add `- GROUP_INPUT: "on_board_5v0,vdd_usb_3v3"` to the i.MX8DXL EVK group list.

**4.5.5 Version information check**

On compatible upgrades, BCU updates the `config_version` header without refreshing your existing mappings or groups. If BCU reports incompatible configuration, or if you need the new default rails and groups for i.MX952 or S32N79-RDB, back up `bcu_config.yaml`, let BCU generate a new file, and merge only the customizations you still need.

### 4.6 Some other options

See [Section 2.4](#24-options-for-specific-command) for statistics and sampling options.

#### 4.6.1 Server function

`./bcu server -board=imx8dxlevk` listens on TCP port `65432` on all IPv4 interfaces. Connect to the host's address, or `127.0.0.1:65432` from the same host. The server has no authentication; restrict access to trusted clients. Use a standalone binary or build for this function rather than a strictly confined Snap.

Only one client is served at a time. The server starts sampling on connection and waits for another connection if the client disconnects. It does not show the live monitor table. Use `monitor -dump` for CSV capture.

| **Request (exact text, no line ending)** | **Response** |
| --- | --- |
| `data request` | Return the timestamp and average power in mW for each displayed rail since the previous data request (or connection). Format: `ISO8601;rail1:average_mW;rail2:average_mW;` |
| `quit` | Stop the server. |

## 5 Build Steps

Check out the documented version and initialize its submodules before building:

```sh
git clone --branch bcu_1.1.135 --recurse-submodules https://github.com/nxp-imx/bcu.git
cd bcu
```

### 5.1 Windows Version

Install Visual Studio with Desktop development with C++, the MSVC `v143` toolset, and a Windows SDK. For ARM64, install the ARM64 C++ build tools as well. Open `Board_Control_Utilities.sln` and select `Release` with `x64` or `ARM64`, or use a Visual Studio Developer Command Prompt:

```bat
msbuild Board_Control_Utilities.sln /p:Configuration=Release /p:Platform=x64
```

Use `/p:Platform=ARM64` for ARM64. The executable is `x64\Release\Board_Control_Utilities.exe` or `ARM64\Release\Board_Control_Utilities.exe`. Hardware access requires the matching FTDI D2XX driver.

### 5.2 Linux Version

The release workflow builds both Linux architectures on Ubuntu 20.04. On Debian/Ubuntu, install the development packages and run CMake from the source checkout:

```sh
sudo apt-get update
sudo apt-get install build-essential cmake pkg-config libftdi1-dev libusb-1.0-0-dev libyaml-dev
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
./build/bcu version
```

### 5.3 macOS (Intel)

Build locally on Intel because the published `bcu_mac` is ARM64. Use Xcode Command Line Tools and Intel Homebrew (usually `/usr/local`). Install the dependencies with the same Homebrew architecture as the compiler and target binary.

```sh
brew install cmake pkgconfig libftdi libusb libyaml
export PKG_CONFIG_PATH="$(brew --prefix)/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
./build/bcu_mac version
```

### 5.4 macOS (Apple Silicon)

Run the [same CMake commands](#53-macos-intel) in a native ARM64 terminal with ARM64 Homebrew (usually `/opt/homebrew`). The resulting binary is `build/bcu_mac`. Rosetta and x86 Homebrew libraries are not required for this native build.

## 6 Release Notes

### Bcu_1.1.135

- Removes repeated PCT2075 temperature-sensor initialization messages without changing temperature readings.
- Generates `BCU.pdf` from the Wiki in GitHub Actions and attaches it to the draft release. The workflow checks that the Wiki version matches the release tag before generating the PDF.
- Migrates the Snap package to `core24`, builds it from the same checkout as the recipe, and bundles the runtime libraries and FTDI udev rule. The devmode install and refresh hooks provision the rule without overwriting an existing one.
- Fixes a build warning and generates the version header in the CMake build directory.

### Bcu_1.1.132

- Adds native Linux and Windows ARM64 release binaries: `bcu_ubuntu_arm64` and `bcu_windows_arm64.exe`.
- Includes the S32N79-RDB PAC1934 rails and SoC power-domain groups from the 1.1.131 tag. Adds SA56004 SoC temperature to `temp` and `monitor -temp`, and corrects SFP4 GPIO names.
- Fixes Linux `lsftdi` enumeration so listing does not detach the kernel serial driver. EEPROM probing with `-auto` can still interrupt serial ports.
- Corrects PAC193x bus-voltage conversion and releases the I²C bus on relevant PAC193x or mux transfer errors. Fixes a build error on newer Ubuntu releases.

### Bcu_1.1.130

- Adds `val_board_14` with i.MX95 boot modes, 19x19 EVK power groups, a temperature sensor, and FTDI EEPROM support.

### Bcu_1.1.129

- Adds S32N79-RDB GPIO and RCON EEPROM boot-mode support, including named presets, custom configuration bytes, and configurable write offsets. Returns the board's I²C enable pins to their required state after applicable operations.
- Extends `lsftdi` to show serial numbers and product descriptions; adds `eeprom -w_ftdi_sn=` for updating the FTDI USB serial number.
- Reserves FRDM EEPROM identifiers in source comments only. This does not add FRDM board control to BCU.

### Bcu_1.1.128

- Includes i.MX952 power-group rail name and membership corrections from the 1.1.126 and 1.1.127 tags. Removes `nvcc_ld_3v3` from the 15x15 EVK's `GROUP_SOC` while keeping it in `GROUP_SOC_FULL`.

### Bcu_1.1.125

- Adds the i.MX952 15x15 EVK (`imx952evk15`) with remote control, power measurement, temperature sensing, and FTDI EEPROM.

### Bcu_1.1.124

- Adds the i.MX952 19x19 EVK (`imx952evk19`) and the `val_board_12` profile. Extends `val_board_11` GPIO and `val_board_10` i.MX8QXP boot support.
- Adds BCUsd-PTC commands and `monitor -autoranging` for boards with switchable sense resistors.
- Fixes a Windows build error.

### Bcu_1.1.123

- Add i.MX93W EVK board support
- Add i.MX943 Orange Box board support
- remove sd_card_3v3 from the GROUP_SOC_FULL of imx943evk
- fix the issue that -auto does not work in the Windows platform

### Bcu_1.1.120

- Remove “upgrade” and “uuu” commands.

### Bcu_1.1.118

- correct the gpio name for imx943evk19a0 and imx943evk19b1

### Bcu_1.1.117

- fix eeprom content of imx943evk19b1

### Bcu_1.1.115

The “onoff” and "reset" commands of this version behave differently from the previous official version. Please pay attention to [NOTE in List of available commands & their functions](#22-list-of-available-commands--their-functions)

New fetures:

- Add i.MX943 19x19 EVK proto1(imx943evk19a0) and proto2(imx943evk19b1) support
- All BCU settings will be cleared by default after running “onoff” and "reset" commands. Can use \[-keep\] option to keep the BCU setting after BCU exits.

Fixes:

- pcal6524: Fix the issue where the pad is set to output when reading the input level

### Bcu_1.1.100

- Some bug fixes
- Please pay attention for [the usage of M7 UART on i.MX95](#371-imx95-m7-uart-console-usage).

### Bcu_1.1.92

New feature

- Add imx8ulpwatchuwb board support

Fix

- Fix group power shows issue when use uW unit
- Fix onoff disables remote control issue
- Fix the reset time when using -hold= in reset command
- Change the reset time to 9s for imx91 qsb board

### Bcu_1.1.89

Fix

- Fix imx91 11x11 evk bootmode list issue

### Bcu_1.1.88

New Feature

- Add Ubuntu 22 support
- Add i.MX93 14x14 EVK board support

Fixes

- Fix imx95evk15 power group setting issue
- Fix buffer overflow issue
- Fix -auto function on Linux
- Fix 95 get_boot_mode issue
- Fix imx91/93/95 board reset issue

### Bcu_1.1.79

New Feature

- Add i.MX95 15x15 EVK board support
- Add i.MX91 11x11 EVK board support
- Add i.MX91 QSB board support

### Bcu_1.1.75

New Feature

- Add i.MX95 19x19 EVK board support
- Show Serial Number when use lsftdi command

### Bcu_1.1.68

Bug Fix

- Remove the unsupported gpio pins on imx93qsb.

### Bcu_1.1.67

New Feature

- Add imx93 qsb board support
- Add imx93evk11b1 support
- Add 8dxl orangebox support
- Add val_board_3 support

Bug Fix

- fix incorrect device list when open port with putty on Windows
- fix segment fault issue when reset board in monitor
- fix reset failed issue when do not provide boot mode option in reset command
- fix rail name incomplete display when show uA/uW data

### Bcu_1.1.52

New Feature

- Add imx93 11x11 evk board support

### Bcu_1.1.47

New Feature

- Add imx8ulp watch val board support

### Bcu_1.1.45

New Feature

- Add imx8ulp-evkb2 board support

### Bcu_1.1.38

Bug Fix

- Fix imx8dxlevk’s segfault.

### Bcu_1.1.37

New Features

- Add imx8ulp-evk9 board support

Bug Fix

- keep FTDI bus B open when exiting BCU, if no UART uses it.

### Bcu_1.1.36

New Features

- Add temperature sensor support
- Add temperature sensor support in monitor function

Bug Fix

- Fix some display issues

### Bcu_1.1.35

New Features

- Support server function
- Support option -pre to download pre-released bcu

### Bcu_1.1.30

New Features

- Support val_board_2

### Bcu_1.1.29

New Features

- improve the sampling rate
- remove imx8mpddr3l board

### Bcu_1.1.28

New Features

- Add an install hook to create udev rules file in snap packet
- Add reset waiting times for imx8ulpevk
- Remove the letter before the line if this rail does not support SR
- Fix the reset issue in monitor
- Add support for DXL EVK C1

Bug Fix

- Fix 8ulp's power rail number
- Fix imx8ulp cannot reset issue

### Bcu_1.1.26

New Features

- add conf_path or -cp to print config file path
- add imx8ulp-evk eeprom support by referring driver's guide
- Fix the path of bcu_config.yaml to user folder

Bug Fix

- clean cache for mac when getchar()
- clean cache for mac when getchar()

### Bcu_1.1.25

This version has no new feature.

In order to ensure the normal release of BCU, we reviewed the license and made the following changes in this version.

- Remove ftd2xx.h file.
- Remove libftdi static include, because its license is LGPL.
  - The version of libftdi installed using apt-get in Ubuntu16 is too low to support eeprom reading and writing. Therefore, in the previous version of BCU, in order to be compatible with both Ubuntu16 and 18, BCU statically linked libftdi.)

The following features are affected:

- The Windows version of BCU does not support imx8ulpevk's EEPROM read and write.
  - Imx8mpevkpwr's eeprom function is not affected, because its eeprom is located on the FTDI I2C bus, rather than directly connected to the FTDI chip (such as imx8ulpevk).
  - This feature will be added back in next version by using open source libraries.
- Ubuntu1618 binary file is no longer provided. Just provide Ubuntu18 binary file.
  - All Linux users, include Ubuntu16 users, can install BCU through Snap.
    - `$ sudo snap install --devmode bcu-nxp; sudo snap alias bcu-nxp bcu`

### Bcu_1.1.24

New Features

- Linux version can be installed from Snap Store by using command:
  - \$ sudo snap install bcu-nxp

Bug Fix

- fix upgrade extension name issue
- remove the comma at the end of every line of csv file

### Bcu_1.1.18

New Features

- Generate executable files separately for Ubuntu20

Bug Fix

- fix 8ulp-evk pmic name
- fix buffer overflow with long dump file names
- fix tag name

### Bcu_1.1.7

New Features

- Support imx8ulp-evk board
- Improve get_boot_mode print context
- Add -boothex= and -bootbin= to support setting more boot mode

### Bcu_1.1.1

New Features

- Support Mac OS 11.x Big Sur, x64/arm64

Bug Fix

- improve yaml config file version update function (Need to manually delete config.yaml)

### Bcu_1.0.253

New Features

- add -force to force change -avg to -stats to dump all avg/max/min values in dump file
- add board model correction

Bug Fix

- update 8ulpevk's mapping table
- fix dump name missing when -dump= is before -nodisplay

### Bcu_1.0.246

New Features

- add imx8ulpevk board support (just for base board test)
- add imx8mpevkpwra1 support
- Please use -board=imx8mpevkpwra0/imx8mpevkpwra1 to choose which version of board to use.
- add eeprom check when use reset/monitor functions
- improve lsftdi function, can use -auto to find board's id number

Bug Fix

- fix reset function failed warning
- use the value in eeprom to verify the -board= provided
- disable getchar() when use nodisplay, to let it run in background

### Bcu_1.0.237

New Features

- add dump_avg when dump data to csv file in monitor function
- disable auto find board function in default
- Auto find board function will connect every boards pulgged in the host. This may cause the tty of the other board disconnect from the host. So disable this function by default. Can enable it by using option \[-auto\].
- Bug Fix
- fix warning: ‘ftdi_usb_purge_tx_buffer’ is deprecated

### Bcu_1.0.230

New Features

- add download status for both versions in command upgrade
- add -pmt option to dump csv files which can be imported to PMT
- add FTDI and AT24Cxx EEPROM support for Linux and Windows version
- support auto recognize board by reading eeprom data
- link libftdi static library because libftdi1 in 16.04 do not support reading/programing user area in FTID EEPROM

### Bcu_1.0.220

New Features

- add the get_boot_mode command to read the boot mode set by BCU

Bug fix

- disable bootmode_sel when using the command deinit
- fix the https access issue when use command upgrade in linux

### Bcu_1.0.216

Bug fix

- fix the missing rail name print in dump file
- fix the problem of low data accuracy of GROUP in dump file

### Bcu_1.0.212

New Features

- add \[-hold=\] option for reset command

Bug fix

- fix channel name order issue in dump file

### Bcu_1.0.209

New Features

- add get_level function to get level state of a pin

Bug fix

- fix the deinit command cannot work issue on imx8dxl
- fix issue that cannot use uart after closing ftdi on Windows

### Bcu_1.0.205

New Features

- improve the terminal refresh method
- print hot-key pressed state in csv dump file

Bug fix

- fix imx8dxl sense resistors’ value

### Bcu_1.0.203

New Features

- replace command ‘resume’ by ‘onoff’, which can adjust the time to hold ON/OFF button by using option \[-hold=\](unit: ms)
- drop imx8dxlevk rev A. The MODEL imx8dxlevk only support the imx8dxlevk-proto1B board now. The resistance of some sense resistors has been updated on the 1B board. If you are still using an old Rev A board, please use 1.0.195 or older BCU version.

Bug fix

- fix read unexpected data for Windows version

### Bcu_1.0.195

New Features

- show rms values for power as well when set \[-rms\] options
- add config.yaml version check
- add 'uuu' command to download the latest UUU from GitHub
- add set 'chmod a+x' for the new BCU after upgrade

Bug fix

- remove board autodetect when using some of cmds
- fix the error output of the auto-detect function
- handle the impact of BCU downgrade on version info in config.yaml
- hide the bootmode id when use command "lsbootmode"

### Bcu_1.0.184

Bug fix

- fix the bipolar flag lost issue.

### Bcu_1.0.179

New Feature

- add release note display when upgrade bcu.
- add function to download PDF version of release note

### Bcu_1.0.177

New Feature

- add version compare function to avoid unnecessary upgrade.

### Bcu_1.0.175

New Feature

- use bipolar as default, \[-unipolar\] to limit the measure range.

### Bcu_1.0.173

Bug fix

- Link libcurl as a static library, so that 1604 and 1804 both can use it without installing other libs.

### Bcu_1.0.166

New Features

- get latest BCU from github release by using command upgrade
- add PAC1934 bipolar measurement function by using option `[-bipolar]`
- add pac1934 hardware filter enable option by using option `[-hwfilter]`
- remove function "force using sudo to run BCU in linux version"

Bug fix

- fix the uA display when current is negative
- fix ftdi-\>info NULL issue

### Bcu_1.0.158

New Features

- the hot-key to reset avg/min/max will reset value in group too
- remove all isfixedrange function
- add groups editing function in the configuration file
- force using sudo to run BCU in linux version
- add group power in the dump .csv file
- some display layout improvements

Bug fix

- fixed high current resistor values for DXL board(by Seb Haezebrouck)
- fix cannot choose reset boot mode on Win version
- fix "stack smashing detected" issue on Linux version

### Bcu_1.0.153

New Features

- display all rails as unit mA as default
- add reset board hot-key in monitor function
- set all sense resistor to the small one when reset the board
- disable "isfixedrange" function. Now BCU can change sense resistor when runs with the max read speed
- add resume function for BCU CMD and monitor
- add four groups for imx8dxl and imx8mp evk boards

Bug Fix

- fix max_length uninitialized problem
- fix the issue when switch between two ports

### Bcu_1.0.151

New Features

- Switch libyaml to submodule. Need install libyaml-dev on Linux environment.

### Bcu_1.0.139

New Features

- support change rails display order by set show_id in config.yaml.
- support pcal6524h of imx8mpddr3l and imx8mpddr4.
- support fixed extra SR in config.yaml to make BCU read faster.
- Keep different i2c channels of ft4232 opened to save time for build dev list.

Bug fix

- fix the group value when rails use uA to display.
- fix boot mode read issue when board doesn't support boot mode.
- fix the letter before rail when rail number is greater than 26.
- fix reset function.

### Bcu_1.0.133

New Features

- add yaml config file support, can modify rsense value in the config file. “show_id” function is not ready now.
- add hotkey “4” to switch Auto/uA/mA display.

Bug fix

- try more times when PAC1934 cannot access.

### Bcu_1.0.130

New Features

- sensing resistors changes after rework on i.MX8MPEVK-PWR

**NOTE:**

Please make sure your imx8mp power cpu board has done this rework:

- Replace R76 from 0.4Ohm to 1.0Ohm
- Replace R129 from 0.1Ohm to 0.05Ohm
- Replace R208 from 1.0Ohm to 0.4Ohm
- Replace R225 from 2.0Ohm to 1.0Ohm
- Replace R227 from 2.0Ohm to 1.0Ohm

Or please use the old version of BCU.

- exit BCU when cannot reach PAC1934
- option \[-hz\] support float number now
- support option -hz= when use option -nodisplay
- add "\*" before the location name if it shows uA/uWatt at this time
- add option \[-rms\] for function monitor to show Root-mean-square instead of average
- add i.MX8MPDDR3L board support
- add i.MX8MPDDR4 board support

Bug Fix

- fix issue of cannot use csv name length \< 3
- reduce display rows

### Bcu_1.0.128

New Features

- split imx8mpevk and imx8mpevkpwr. imx8mpevk does not support power measurement
- add auto detect board function for imx8mpevkpwr and imx8dxlevk
- add 8DXL DDR3 board support

Bug Fix

- update the res value of vdd_pll_ana_1v8
- fix reseting from sd for imx8dxlevk and imx8dxl_ddr3_evk

### Bcu_1.0.119

New Features

- change measure voltage from VSENSE+ to VSENSE-
- show the value with unit uA when the current avg is less than 1mA
- add -nodisplay option
- add hot key to refresh avg and maxmin value
- add refresh frequence option -hz
- improve dump speed

Bug Fix

- fix the "Cannot read ACK" issue for Windows version

### 1.0.115-1.0.117

New Features

- support imx8mp power measurement board
- improve the speed of reading power values for Linux version
- add current range display
- add dump filename option

Bug fix

- fix the res value of 1v8_1 on imx8dxl

## 7 Known issue

- If `lsftdi` does not find a just-connected cable, wait for the OS to enumerate it and try again. On Linux, also check FTDI USB permissions.
- `-auto` can temporarily interrupt other FTDI serial connections while probing EEPROMs. To avoid scanning other devices, use `-board=MODEL -id=ID`.
- Use a named boot mode on boards with separate boot configuration, such as i.MX8ULP EVK. `-boothex=` and `-bootbin=` alone do not set the configuration bits.
- `monitor -autoranging` requires the live display; it has no effect with `-nodisplay`.
