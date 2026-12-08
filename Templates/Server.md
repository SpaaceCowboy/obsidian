---
type: server
provider:
plan:
ip:
os:
region:
cost:
renews:
access: password manager → 
---
# {{title}}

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

- {{date}}: Created
