---
type: server
provider: HostVDS
ip: 31.57.24.70
os: Ubuntu
cost: $5/mo
renews:
access: SSH root via local roco_deploy_v2 key and ssh-agent; provider console for recovery
---
# Crawler VPS

Runs the Roco SEO automation.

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
- 2026-10-26: Verified root SSH via the local deployment key. Reconciled [[Roco SEO]] main release c9a854f deployed without changing server IP, public URLs, database or unrelated applications. Access was previously unspecified in this note; private keys/passphrases are not stored in the vault.
