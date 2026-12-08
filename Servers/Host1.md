---
type: server
provider: LiquidWeb
ip: 69.167.169.231
os: 
cost: $186/mo
renews:
access: password manager → 
---
# Host1

Main Roco host (Apache): mail, rocobroker.com, Chatwoot and the Chatwoot bot.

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
