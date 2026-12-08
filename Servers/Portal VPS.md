---
type: server
provider: ParsPack
ip: 89.46.217.245
os: Ubuntu
cost: $5/mo
renews:
access: password manager → 
---
# Portal VPS

Runs the client portal.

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
