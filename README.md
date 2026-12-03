# ArduinoPWM: DWE OS Sync Board firmware

Firmware for the DWE OS **Sync Board**, an Arduino Uno–based board that outputs a PWM signal with a floating-point frequency. You set the frequency and duty cycle over USB serial.

The sketch is in [`dweos_arduino/`](dweos_arduino/). This repository is also the PWM library the sketch uses. For the original library documentation and credits, see [README-PWM-library.md](README-PWM-library.md).

Everything below runs from a terminal using [`arduino-cli`](https://arduino.github.io/arduino-cli/). The Arduino IDE isn't needed.

## What you need

- A **USBtiny ISP programmer** with a TC2030-IDC (Tag-Connect) cable. You only need this to burn the bootloader.
- A USB cable for the Sync Board (it connects through an FTDI USB-serial chip).
- `git`

## 1. Clone the repository

```bash
git clone https://github.com/DeepWaterExploration/ArduinoPWM.git
```

```bash
cd ArduinoPWM
```

Run all the commands below from inside this folder.

## Quick Start (Ubuntu)

If you are on Ubuntu, automated scripts handle setup, bootloader burning, and flashing with automatic hardware detection:

```bash
# 1. Install dependencies, udev rules, and AVR core
./setup.sh

# Option A: One-step full flash (burns bootloader + flashes sketch)
# Connect both USBtiny and Sync Board USB; fails immediately if either is missing:
./flash-all.sh

# Option B: Individual step-by-step scripts
./flash-bootloader.sh     # Autodetects USBtiny / 1781:0c9f and burns bootloader
./flash-program.sh        # Autodetects Sync Board FTDI / 0403:6001 and flashes sketch

# Open serial monitor (autodetects port, no flashing):
./flash-program.sh -monitor
# or:
./monitor.sh
```

---

## Manual Setup and Instructions

The sections below explain the manual process and instructions for other platforms (macOS, Windows).

## 2. Install the command-line tools

### macOS

```bash
brew install arduino-cli
```

### Linux

```bash
curl -fsSL https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh | BINDIR=$HOME/.local/bin sh
```

Make sure `~/.local/bin` is on your `PATH`.

Give your user access to serial ports, then log out and back in:

```bash
sudo usermod -aG dialout $USER
```

Let your user access the USBtiny without `sudo`:

```bash
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="1781", ATTR{idProduct}=="0c9f", MODE="0666"' | sudo tee /etc/udev/rules.d/99-usbtiny.rules
```

```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
```

### Windows (PowerShell)

```powershell
winget install ArduinoSA.CLI
```

Then close and reopen PowerShell so `arduino-cli` is on your `PATH`.

The USBtiny needs a USB driver on Windows. Plug it in, run [Zadig](https://zadig.akeo.ie/), select the USBtiny, and install the **libusb-win32** driver. The Sync Board's FTDI driver normally installs automatically through Windows Update.

### All platforms: install the AVR core

```bash
arduino-cli core update-index
```

```bash
arduino-cli core install arduino:avr
```

## 3. Burn the bootloader (once per board)

You only need to do this on a new board, or if the bootloader has been erased. It also erases any sketch on the board.

### Find the USBtiny (optional)

The USBtiny is found over USB automatically, so you don't need a port for it. If you want to confirm the computer sees it:

| Platform | Command |
|---|---|
| macOS | `system_profiler SPUSBDataType \| grep -i -A3 usbtiny` |
| Linux | `lsusb \| grep 1781:0c9f` |
| Windows | `Get-PnpDevice -PresentOnly \| Where-Object InstanceId -match 'VID_1781'` |

### Flash the bootloader

1. Plug the TC2030-IDC cable into the USBtiny.
2. Press the pogo head onto the Sync Board's TC2030 pads, with the red stripe on pin 1.
3. If the Sync Board is also powered over its own USB, remove the USBtiny's power jumper.
4. Hold the pogo head steady and run:

```bash
arduino-cli burn-bootloader -b arduino:avr:uno -P usbtinyisp
```

It prints nothing if it succeeds. If it fails with `initialization failed` or a signature error, re-seat the pogo head and run it again.

## 4. Flash the sketch

Unplug the USBtiny, then connect the Sync Board over USB.

### Find the Sync Board

```bash
arduino-cli board list
```

The Sync Board is listed as `Serial Port (USB)` with board name `Unknown`. Its port looks like this:

| Platform | Port |
|---|---|
| macOS | `/dev/cu.usbserial-XXXXXXXX` |
| Linux | `/dev/ttyUSB0` |
| Windows | `COM3` (any `COM` number) |

### Flash the sketch

Replace `<PORT>` with the Sync Board's port:

```bash
arduino-cli compile --upload -b arduino:avr:uno -p <PORT> --library . dweos_arduino
```

It prints the sketch size and nothing else if it succeeds.

> **Don't flash the sketch through the USBtiny** (`-P usbtinyisp` on an upload, or "Upload Using Programmer" in the IDE). That erases the bootloader, and you'd have to burn it again.

## 5. Check it

```bash
arduino-cli monitor -p <PORT> -c baudrate=9600
```

You should see `PWM frequency and initial duty cycle set.` (it may print twice when the monitor connects). The board starts at 60 Hz and about 50% duty cycle.

Send `frequency,duty` and press Enter. For example, `60,50`:

```
Set frequency to: 60.00 Hz, duty cycle to: 50%
```

Frequency is in Hz, between 1 and 2,000,000, and can have decimals. Duty cycle is a whole-number percentage from 0 to 100. Press Ctrl+C to exit the monitor.

## Troubleshooting

### Linux: the Sync Board shows in `lsusb` but `/dev/ttyUSB0` never appears

On Ubuntu, the `brltty` braille-display package grabs FTDI chips (`0403:6001`) and disconnects the serial port right after it's created. `sudo dmesg | tail` shows:

```
ftdi_sio 1-4.4.3:1.0: FTDI USB Serial Device converter now attached to ttyUSB0
usb 1-4.4.3: usbfs: interface 0 claimed by ftdi_sio while 'brltty' sets config #1
ftdi_sio ttyUSB0: FTDI USB Serial Device converter now disconnected from ttyUSB0
```

This happens even if `systemctl status brltty` says inactive, because brltty is started by its udev rule. Remove it, then unplug and replug the Sync Board:

```bash
sudo apt remove -y brltty
```

`./setup.sh` does this for you.
