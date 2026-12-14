# pihole-dns-detection

A hardened Raspberry Pi running Pi-hole as the DNS server for my home network. I use it to collect DNS logs, test what the logs can't see, and next I'll write detection rules from my own data. Personal project for learning SOC work and understanding how DNS traffic in a real network looks.

## Network

```mermaid
flowchart LR
    H[Home devices] --> R[Router] --> I[Internet]
    H -->|DNS| P[Pi-hole]
    P -->|upstream| C[Cloudflare]
    H -.->|"bypasses: VPN, browser DoH, hardcoded 8.8.8.8"| I
```

The router tells devices to use Pi-hole for DNS, but the Pi isn't in the traffic path, so anything that picks its own DNS goes around it.

## Tools

- Raspberry Pi 4 (2gb ram)
- Pi-hole (upstream Cloudflare, StevenBlack blocklist)
- SSH (key only)

## Setup

Full steps are in docs/setup.md and the reasons in docs/decisions.md. Roughly:

1. Flash Raspberry Pi OS Lite and set up an SSH key
2. Lock down SSH (key only, no root) and turn on ufw
3. Make the logs survive reboots
4. Give the Pi a fixed IP in the router
5. Install Pi-hole (read the script and saved its hash first)
6. Point the router's DHCP DNS to the Pi
7. Check from another device with dig example.com that the Pi answers and the query shows up in Pi-hole

## Status

Done: 

- Setup, hardening and Pi-hole as the DNS for the whole home network
- Tested what bypasses the Pi: VPN, browser DNS over HTTPS, hardcoded DNS.

In progress:

- Two detection rules based on my own DNS data
- Findings report
