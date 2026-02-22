# Bluetooth Deauth CLI

**CLI for authorized Bluetooth discovery, testing, and deauth/jamming on Linux.**

Use only on devices you own or with explicit authorization. Intended for security research, penetration testing, and hardening your own Bluetooth devices.

---

## Purpose

This tool provides a single entry point for:

- **Discovery** — Scan and list nearby Bluetooth devices (classic and BLE) without performing any deauth.
- **Testing** — Run controlled deauth methods (L2CAP flood, connection storm, GATT bombardment, bluetoothctl disconnect) on your own devices to verify behavior and resilience.
- **Attack** — One-shot attack sequence (L2PING flood, connection storm, SDP bomb, RFCOMM scan) for authorized pentesting.
- **Jam** — Long-running constant jammer (parallel L2ping, inquiry flood, connection storm, SDP, pairing spoof, MAC conflict) until you press Ctrl+C.

**Legal disclaimer:** Only use on devices you own or have explicit permission to test. Unauthorized interference with Bluetooth devices may be illegal in your jurisdiction.

---

## Requirements

- **Linux** with a Bluetooth adapter
- **Root** (or `sudo`) — the script must run as root
- **Bluetooth stack:** bluez (hciconfig, hcitool, bluetoothctl, l2ping, sdptool, gatttool, rfcomm)

Optional: Realtek 0bda:a728 (e.g. ZEXMTE Bluetooth 5.4) is auto-detected; use `--adapter` or `BLUETOOTH_ADAPTER` to override.

---

## Install

Clone the repository and run the script with Python 3:

```bash
git clone https://github.com/YOUR_USER/project-linux-cli-bash_bluetooth-deauth.git
cd project-linux-cli-bash_bluetooth-deauth
```

Run with:

```bash
sudo python3 bluetooth-deauth --help
```

Or make it executable and run directly:

```bash
chmod +x bluetooth-deauth
sudo ./bluetooth-deauth --help
```

---

## Usage

All commands support:

- **`--adapter HCI`** — Use a specific adapter (e.g. `hci0`, `hci1`). Default: auto-detect Realtek 0bda:a728 or first available; you can also set `BLUETOOTH_ADAPTER`.
- **`--target MAC`** — Target device MAC address (repeat for multiple where applicable).

### Subcommands

| Command    | Description |
|-----------|-------------|
| **discover** | Scan and list nearby Bluetooth devices (no deauth). Optional `--target` to filter by MACs. |
| **test**     | One-shot tester on your own devices. Supports `--list-connected`, `--find-speaker`, and `--target`. Prompts for confirmation before running. |
| **attack**   | One-shot attack sequence. Requires at least one `--target`. Use `--no-scan` to skip scan/force-detection. |
| **jam**      | Constant jammer until Ctrl+C. Requires one `--target`. Use `--no-kill-bluetoothd` to keep bluetoothd running; `--log FILE` to set log path. |

### Examples

```bash
# List nearby devices (discovery only)
sudo ./bluetooth-deauth discover

# Discover and filter by MACs
sudo ./bluetooth-deauth --target AA:BB:CC:DD:EE:FF discover

# List connected devices and exit (test mode)
sudo ./bluetooth-deauth test --list-connected

# Find likely speakers in range (test mode)
sudo ./bluetooth-deauth test --find-speaker

# Run full test on specific MAC(s)
sudo ./bluetooth-deauth test --target AA:BB:CC:DD:EE:FF

# One-shot attack (will prompt for confirmation)
sudo ./bluetooth-deauth attack --target AA:BB:CC:DD:EE:FF

# Constant jammer (Ctrl+C to stop)
sudo ./bluetooth-deauth jam --target AA:BB:CC:DD:EE:FF

# Jam with custom log file and without killing bluetoothd
sudo ./bluetooth-deauth jam --target AA:BB:CC:DD:EE:FF --no-kill-bluetoothd --log /tmp/jam.log

# Use a specific adapter
sudo ./bluetooth-deauth --adapter hci1 discover
```

---

## Modes summary

| Mode       | Deauth? | Duration   | Use case |
|-----------|--------|------------|----------|
| discover  | No     | One-shot   | Find devices and MACs |
| test      | Yes    | One-shot   | Test your own devices (L2CAP, storm, GATT, bluetoothctl) |
| attack    | Yes    | One-shot   | Pentest sequence (L2PING, storm, SDP, RFCOMM) |
| jam       | Yes    | Until Ctrl+C | Continuous parallel jamming |

---

## License

Use at your own risk. Only test devices you own or have permission to test.

---

## Author

See repository contributors.
