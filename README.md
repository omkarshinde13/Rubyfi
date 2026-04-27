

```
██████╗ ██╗   ██╗██████╗ ██╗   ██╗███████╗██╗
██╔══██╗██║   ██║██╔══██╗╚██╗ ██╔╝██╔════╝██║
██████╔╝██║   ██║██████╔╝ ╚████╔╝ █████╗  ██║
██╔══██╗██║   ██║██╔══██╗  ╚██╔╝  ██╔══╝  ██║
██║  ██║╚██████╔╝██████╔╝   ██║   ██║     ██║
╚═╝  ╚═╝ ╚═════╝ ╚═════╝    ╚═╝   ╚═╝     ╚═╝
```

**WiFi Penetration Testing Toolkit**

> ⚠️ **For authorized penetration testing and educational purposes only.**


***

## 📖 Overview

**RubyFi** is a Python-based WiFi penetration testing toolkit built for Kali Linux. It provides a unified CLI interface to perform common wireless security assessments including Evil Twin attacks, captive portal phishing, WPS PIN cracking, handshake capture, and targeted deauthentication — all from a single, structured tool.

***

## ✨ Features

| Attack Module | Description |
|---|---|
| 🎣 **WiFi Phishing** | Captive portal Evil Twin via `wifiphisher` (KARMA disabled, exact SSID cloning) |
| 🔌 **Targeted Deauth** | External terminal — unicast `aireplay-ng` per-client, no broadcast flooding |
| 🤝 **Handshake Capture** | Monitor mode capture with `airodump-ng`, crack with `hashcat` / `aircrack-ng` |
| 📡 **WPS Cracking** | Pixie Dust attack + brute-force PIN via `reaver` / `bully` |
| 🖥️ **Interactive CLI** | Coloured menu-driven interface with real-time credential streaming |
| 🧹 **Nuclear Cleanup** | Full wifiphisher state wipe before each run (interfaces, iptables, leases, logs) |
| 🔒 **Safe Teardown** | `Ctrl+C` stops all processes cleanly; external terminals stay open via `trap EXIT` |

***

## 🗂️ Project Structure

```
rubyfi/
│
├── main.py                     # Entry point — CLI menu
├── requirements.txt            # Python dependencies
│
├── attacks/
│   ├── __init__.py
│   ├── base.py                 # BaseAttack, BaseNonMonitorAttack, BaseMonitorAttack
│   ├── wifi_phishing.py        # Evil Twin + captive portal + targeted deauth
│   ├── handshake_capture.py    # WPA/WPA2 handshake capture + crack
│   ├── wps_attack.py           # Pixie Dust + PIN brute-force
│   └── deauth.py               # Standalone deauth module
│
├── utils/
│   ├── __init__.py
│   ├── interface.py            # Interface detection, mode switching
│   ├── scanner.py              # AP / client scanner (airodump-ng wrapper)
│   └── logger.py               # Logging setup
│
└── captures/                   # Auto-created — stores captured credentials & handshakes
```

***

## ⚙️ Requirements

### System Requirements

| Requirement | Version |
|---|---|
| OS | Kali Linux 2023.x+ (recommended) / any Debian-based |
| Python | 3.10+ |
| Wireless Adapter | Monitor mode + packet injection capable |
| Privileges | Root (`sudo`) |

### External Tools

Install all system tools in one command:

```bash
sudo apt update && sudo apt install -y \
    aircrack-ng \
    wifiphisher \
    hashcat \
    iw \
    wireless-tools \
    dnsmasq \
    hostapd \
    net-tools \
    reaver \
    pixiewps \
    macchanger \
    rfkill \
    hcxdumptool \
    hcxtools
```

***

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/omkarshinde13/Rubyfi.git
cd Rubyfi
```

### 2. Create a virtual environment (recommended)

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 4. Install system tools

```bash
sudo apt update && sudo apt install -y aircrack-ng wifiphisher hashcat iw \
    wireless-tools dnsmasq hostapd net-tools reaver pixiewps macchanger \
    rfkill hcxdumptool hcxtools
```

### 5. Run

```bash
sudo python3 main.py
```

***

## 🎯 Usage

```
sudo python3 main.py
```

You will be presented with an interactive menu:

```
╔══════════════════════════════════════╗
║         RubyFi — Main Menu           ║
╠══════════════════════════════════════╣
║  [1]  WiFi Phishing (Evil Twin)      ║
║  [2]  Handshake Capture & Crack      ║
║  [3]  WPS PIN Attack                 ║
║  [4]  Targeted Deauthentication      ║
║  [5]  Scan Networks                  ║
║  [0]  Exit                           ║
╚══════════════════════════════════════╝
```

### WiFi Phishing Attack Flow

```
1. Select target AP from scan results
2. RubyFi nukes all previous wifiphisher state
3. Creates rubifi_deauth_mon virtual monitor interface
4. Opens Terminal 1 → wifiphisher captive portal (-nK -nD)
5. Opens Terminal 2 → airodump-ng scan → aireplay-ng unicast deauth loop
6. Main terminal streams captured credentials live
7. Ctrl+C → both terminals show "Press Enter to close", all interfaces restored
```

***

## 🛡️ Attack Details

### WiFi Phishing (`wifi_phishing.py`)

- **Engine**: `wifiphisher` with `firmware-upgrade` scenario
- **KARMA**: Disabled (`-nK`) — only broadcasts the exact target SSID, never responds to victim probe requests
- **Deauth**: External terminal running `aireplay-ng --deauth 15 -c <CLIENT_MAC>` (unicast, not broadcast)
- **Client discovery**: `airodump-ng` 8-second scan → CSV parse → per-MAC targeting
- **Credentials**: Saved to `captures/wifiphisher_<SSID>.txt`

### Deauth Attack

- Creates a dedicated virtual monitor interface `rubifi_deauth_mon`
- Runs in a separate visible terminal window
- Continuous cycle: scan → deauth all found clients → rescan (catches newly connected devices)
- No broadcast frames — every `aireplay-ng` call targets a specific `-c <MAC>`

### Cleanup

RubyFi performs a **nuclear cleanup** before every run:

```
pkill -9 wifiphisher, hostapd, dnsmasq, lighttpd, airbase-ng
→ Delete wifiphishermon*, wfphshr-*, at0..at9 interfaces
→ Restore wlan0 to managed mode
→ iptables -F/-X/-Z on nat + filter + mangle
→ Truncate all DHCP lease files
→ ip neigh flush all (ARP cache)
→ echo 0 > /proc/sys/net/ipv4/ip_forward
→ systemctl restart NetworkManager
```

***

## 📋 Troubleshooting

| Problem | Fix |
|---|---|
| `wifiphisher` creates AP with wrong SSID | Already fixed — `-nK` flag disables KARMA |
| Terminal closes instantly | Already fixed — `trap EXIT` in both bash scripts |
| Interface cleanup crashes | Already fixed — each `iw`/`ip` step is individually `try/except` |
| `rubifi_deauth_mon` already exists | Pre-attack cleanup deletes it automatically |
| `wifiphisher` shows old credentials | Nuclear cleanup removes all temp files before each run |
| `No module named termcolor` | Run `pip install -r requirements.txt` |
| `wifiphisher: command not found` | Run `sudo apt install wifiphisher` |

***

## 📁 Captured Credentials

All captured data is saved in the `captures/` folder (auto-created):

```
captures/
├── wifiphisher_<SSID>.txt       # Phishing credentials
├── handshake_<SSID>.cap         # WPA handshake capture file
└── wps_<BSSID>.txt              # WPS PIN results
```

***

## ⚠️ Legal Disclaimer

> This tool is intended **strictly for authorized penetration testing, academic research, and educational purposes**. Using RubyFi against networks you do not own or do not have explicit written permission to test is **illegal** and may result in criminal prosecution under the Computer Fraud and Abuse Act (CFAA), the IT Act 2000 (India), or equivalent laws in your jurisdiction.
>
> The author assumes **no liability** for any misuse of this software.
>
> **Always obtain written authorization before testing any network.**

***

## 👨‍💻 Author

**Omkar Shinde**
B.E. Computer Science — Final Year Project
[GitHub](https://github.com/omkarshinde13/Rubyfi)

***


*Built with 🔴 for WiFi security research*
