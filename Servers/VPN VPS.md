---
type: server
provider: HostVDS
ip: 95.182.96.28
os: Ubuntu
cost: $5/mo
renews:
access: password manager → 
---
# VPN VPS

Roco V2Ray VPN server.

## Services on this server

```base
filters:
  and:
    - file.inFolder("Services")
    - file.hasLink(this.file)
views:
  - type: table
    name: Services
    order:
      - file.name
      - status
      - url
      - port
      - deployed
```

## Notes

- 

## Log

- 2026-10-25: Added
