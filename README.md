# Home Automation

> [!WARNING]
> **DEPRECATED.** This repo described a planned Proxmox + HAOS VM setup that was never
> deployed. The actual Home Assistant setup lives at
> **[abhinavb66/home-assistant](https://github.com/abhinavb66/home-assistant)** —
> the useful parts of this repo (scenes, movie-mode and presence automations,
> good-night script) have been ported there.

Home Assistant configuration for a Proxmox + HAOS VM setup running on an HP EliteDesk 800 G3 SFF.

## Hardware

| Component | Details |
|---|---|
| Server | HP EliteDesk 800 G3 SFF (i5-6500, 8GB RAM, 256GB NVMe) |
| Hypervisor | Proxmox VE |
| HA Install | Home Assistant OS (VM) |
| Zigbee Radio | Sonoff Zigbee 3.0 USB Dongle Plus (USB passthrough to HA VM) |
| Networking | Wired ethernet |

## Devices

| Device | Integration | Protocol |
|---|---|---|
| Philips Hue Bridge + ~10 lights/strips | Philips Hue | Zigbee (via bridge) |
| 2x TP-Link Kasa Smart Plugs | TP-Link Kasa | Wi-Fi |
| TCL Fire TV | Android TV Remote (ADB) | Wi-Fi |
| TCL Roku TV | Roku | Wi-Fi |
| Sonos Beam | Sonos | Wi-Fi |
| 2x Amazon Echo Dot | Alexa Media Player (HACS) | Wi-Fi |

## Repo Structure

```
ha-config/
├── configuration.yaml        # Main HA config entry point
├── automations.yaml          # All automations
├── scenes.yaml               # Named lighting/device states
├── scripts.yaml              # Reusable action sequences
├── secrets.yaml              # API keys and credentials (gitignored)
├── secrets.yaml.example      # Template — copy to secrets.yaml and fill in
├── ui-lovelace.yaml          # Lovelace dashboard (YAML mode)
└── packages/
    ├── lighting.yaml         # Hue lights, helpers, input selects
    ├── media.yaml            # Fire TV, Roku, Sonos config and helpers
    ├── voice.yaml            # Alexa Media Player config and helpers
    └── plugs.yaml            # Kasa plugs, schedules
docker-compose.yml            # Local dev environment (HA in Docker)
```

## Local Dev Setup

Run Home Assistant locally on Windows/Mac/Linux for testing config before deploying:

```bash
# 1. Copy and fill in secrets
cp ha-config/secrets.yaml.example ha-config/secrets.yaml

# 2. Start HA
docker compose up -d

# 3. Open HA at http://localhost:8123
```

> Note: Physical device integrations (Hue, Kasa, Fire TV, etc.) won't connect
> from a local dev instance unless your machine is on the same network as the devices.

## First-Time Setup (Production)

1. Install Proxmox VE on the EliteDesk (replaces existing Linux install)
2. Run the [HA Proxmox community script](https://tteck.github.io/Proxmox/) to create the HAOS VM
3. Pass through the Sonoff Zigbee USB dongle to the HA VM in Proxmox
4. Copy this repo's `ha-config/` to `/config` on the HA instance
5. Copy `secrets.yaml.example` → `secrets.yaml` and fill in real values
6. Set up integrations in order: Hue → Kasa → Roku → Fire TV → Sonos → Alexa Media Player (HACS)
7. Update entity IDs in `scenes.yaml`, `automations.yaml`, and `ui-lovelace.yaml`
   to match what HA assigns after discovery

## Key Integrations

| Integration | Type | Notes |
|---|---|---|
| Philips Hue | Built-in | Auto-discovered |
| TP-Link Kasa | Built-in | Auto-discovered |
| Roku | Built-in | Auto-discovered |
| Android TV Remote | Built-in | Requires ADB enabled on Fire TV |
| Sonos | Built-in | Auto-discovered |
| Alexa Media Player | HACS | Requires HACS install first |
