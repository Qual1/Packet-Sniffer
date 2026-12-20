# 🕵️ Packet Sniffer

A **Python 3** HTTP packet sniffer that captures visited URLs and potential login credentials transmitted over unencrypted HTTP traffic.

## ✨ What It Does

* **Live Interface Capture:** Listens on a specified network interface (`-i` / `--interface`) for HTTP traffic.

* **URL Extraction:** Logs visited HTTP endpoints and request paths as they occur.

* **Credential Detection:** Inspects HTTP payloads for potential login fields or credentials sent in plaintext.

## 🛠️ Requirements

* **🐍 Python:** Python 3

* **🐧 Operating System:** Linux

* **🔐 Permissions:** Root / `sudo` privileges

* **📦 Dependencies:** Install required packages from `requirements.txt`

```
pip install -r requirements.txt
```

## 🚀 Usage

Run the sniffer with `sudo` and specify the target network interface:

```
sudo python3 packet_sniffer.py -i eth0
```

| Flag | Option | Description |
| ----- | ----- | ----- |
| 📡 `-i` | `--interface` | Network interface to sniff on (for example, `eth0`) |

## 📝 Notes

* ⚠️ **Root Required:** Must be executed with `sudo` / root privileges to capture packets on a network interface.

* 🔓 **HTTP Only:** Only captures unencrypted HTTP traffic (port `80`); HTTPS traffic is not decrypted or affected.

* 🖥️ **Linux Only:** Designed for Linux networking environments.

* 🔒 **Authorized Testing Only:** Only capture traffic on networks and hosts you own or have explicit permission to monitor.