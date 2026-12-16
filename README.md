# Packet Sniffer

A Python 3 HTTP packet sniffer that captures visited URLs and potential login credentials sent over unencrypted HTTP.

## Requirements

```
pip install -r requirements.txt
```

## Usage

```bash
sudo python3 packet_sniffer.py -i eth0
```

| Argument | Description |
|---|---|
| `-i`, `--interface` | Network interface to sniff on (e.g. `eth0`) |

## Notes

- Must be run as root (`sudo`)
- Only captures unencrypted HTTP traffic (port 80) — HTTPS is not affected
- Linux only
