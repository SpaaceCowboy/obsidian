---
type: note
tags: [fix, network, home]
service: "[[]]"
---
# Home internet slow (Mobinnet LTE)

Home connection: Mobinnet ZTE MN-4300 LTE modem-router at http://192.168.1.1, Wi-Fi only (PC "SpaceCowboy").
Admin login: router admin password (not stored here).

## Error

```text
Ping to 1.1.1.1 / 8.8.8.8 swinging 120–1100 ms (avg 523–841 ms), downloads ~1 Mbps.
Router API: sub_network_type FDD_LTE, nv_band 3, nv_sinr 0..-1, nv_cqi0 0, cereg_stat 5
```

## Cause

- Steam was auto-updating ~6.2 GB (Dota 2, Path of Exile, …) and saturating the link → bufferbloat (huge ping).
- Modem camped on band 3 (EARFCN 1500, PCI 487, eNB 90749) with SINR ~0 dB → ~0.7–1.3 Mbps. Same speed to Iranian and foreign servers, so it's the radio link, not DNS or the gateway.
- Wi-Fi DNS had 1.1.1.1 as primary: slow (~124 ms) and dropped queries. Mobinnet injects block answers (10.10.34.35) on port 53 for every resolver, and resets DoH to 1.1.1.1.

## Fix

```sh
# 1. Steam: auto-updates only 01:00–08:00 (config\config.vdf: AutoUpdateWindowEnabled/Start/End; backup config.vdf.bak-20261128)
# 2. Router band lock → band 7 only (goformId=SET_LOCK_LTE_BAND_MODE band7=1, others 0), then REBOOT_DEVICE
#    original bands: 1,3,7,8,20,38,40,41 — backup in Documents\router-backup\bandlock-2026-11-28.json
# 3. Wi-Fi DNS (elevated):
Set-DnsClientServerAddress -InterfaceAlias "Wi-Fi" -ServerAddresses 178.22.122.100,78.157.42.100,192.168.1.1
```

Band tests on 2026-11-28 ~19:45: band 3 = 0.7–1.3 Mbps; band 40 (TDD, PCI 112) = 0.27 Mbps + 6% loss; band 7 (PCI 487) = 1.5–2.4 Mbps, 0% loss.
Network is actually MCI (432-11) via national roaming, not Mobinnet's own network. Serving tower MCI eNB 90749, about 0.5 km north (CellMapper estimate).
Don't cell-lock: locking to MCI eNB 91520 PCI 179 / EARFCN 1423 gave "No Service". Undo with SET_LOCK_LTE_CELL_MODE actionlte=0, then reboot.
If internet dies (band 7 down): re-enable band 3 in router UI → Network → Band lock, or restore the backup.

## Verify

- Ping 1.1.1.1 avg ~120 ms, max ~270 ms, 0% loss with Steam idle.
- DNS lookups 30–70 ms (Shecan 34 ms, Electro 36 ms vs router 109 ms, Cloudflare 124 ms).

Fixed on 2026-11-28
