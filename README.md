# Cudy Router Lovelace Dashboard

A clean, fully functional Home Assistant dashboard for Cudy routers using the [hass-cudy-router](https://github.com/corebonts/hass-cudy-router) integration.

![Dashboard preview](screenshot.png)

## Features

- Real-time download/upload speed with 1h chart
- Top downloader/uploader device (hostname + MAC + speed)
- WAN, LAN and DHCP details
- System info (firmware, CPU, RAM, uptime)
- VPN status toggle
- Reboot button with confirmation dialog
- Direct link to router admin panel
- Clean two-row grid layout using layout-card

## Requirements

Install the following via [HACS](https://hacs.xyz):

| Plugin | Repository |
|--------|-----------|
| [hass-cudy-router](https://github.com/corebonts/hass-cudy-router) | Integration |
| [layout-card](https://github.com/thomasloven/lovelace-layout-card) | Lovelace card |
| [apexcharts-card](https://github.com/RomRider/apexcharts-card) | Lovelace card |
| [Mushroom](https://github.com/piitaya/lovelace-mushroom) | Lovelace card (optional) |

## Installation

1. Install all requirements above via HACS
2. In Home Assistant go to **Settings → Dashboards → Add Dashboard** (or open an existing one)
3. Click the three-dot menu → **Edit Dashboard** → three-dot menu → **Edit raw configuration editor**
4. Paste the contents of `dashboard.yaml`
5. Save

## Entity ID prefix

This dashboard assumes your Cudy router entity prefix is `sensor.r700_v1_0_`.

If your device has a different name, find and replace `r700_v1_0` with your actual prefix throughout `dashboard.yaml`.

To find your prefix: go to **Settings → Devices & Services → your Cudy integration → click the device → open any entity** and check the Entity ID.

## Known issues

### WAN status always shows "Offline"

The `sensor.r700_v1_0_wan1_status` entity reflects the **load balancing WAN1** state, not the actual internet connection status. If you have a single-WAN setup (no dual-WAN / failover configured), this sensor will always return `Offline` even when the internet connection is working perfectly.

**Workaround:** Use `sensor.r700_v1_0_wan1_public_ip` to determine connectivity — if it contains a valid IP address, the connection is up. This dashboard displays the public IP directly in the WAN card and in the top status bar so you can verify connectivity at a glance.

This appears to be a bug or design limitation in the `hass-cudy-router` integration. See the [related issue](https://github.com/corebonts/hass-cudy-router/issues) for updates.

### Update entity missing icon

The `update.cudy_router_update` entity uses a PNG logo that may not render correctly inside an `entities` card, showing a blank white rectangle instead. This dashboard overrides it with `icon: mdi:update` to avoid the issue.

### Uptime displayed in seconds

The integration exposes uptime as raw seconds (`sensor.r700_v1_0_uptime`). To display it in a human-readable format (e.g. `2d 7h 15m`), create a Template Sensor helper:

**Settings → Devices & Services → Helpers → + Create helper → Template → Template sensor**

```
{% set s = states('sensor.r700_v1_0_uptime') | float(0) | int %}
{% set d = s // 86400 %}
{% set h = (s % 86400) // 3600 %}
{% set m = (s % 3600) // 60 %}
{{ d }}d {{ h }}h {{ m }}m
```

Then replace `sensor.r700_v1_0_uptime` with `sensor.uptime_routera` (or whatever name you chose) in `dashboard.yaml`.

## License

MIT
