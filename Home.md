# Home

Capture anything into [[Inbox]]. Sort it during the weekly review.

## Coming up (next 14 days)

```base
filters:
  or:
    - 'due <= today() + "14d"'
    - 'renews <= today() + "14d"'
views:
  - type: table
    name: Upcoming
    order:
      - file.name
      - type
      - due
      - renews
      - next
```

## Active projects

```base
filters:
  and:
    - file.inFolder("Projects")
    - 'status != "done"'
    - 'status != "dropped"'
views:
  - type: table
    name: Projects
    order:
      - file.name
      - status
      - next
      - due
    sort:
      - property: status
        direction: ASC
      - property: due
        direction: ASC
```

## What runs where

```base
filters:
  and:
    - file.inFolder("Services")
views:
  - type: table
    name: Services
    order:
      - server
      - file.name
      - status
      - url
      - port
    sort:
      - property: server
        direction: ASC
```

## Servers

```base
filters:
  and:
    - file.inFolder("Servers")
views:
  - type: table
    name: Servers
    order:
      - file.name
      - provider
      - ip
      - os
      - cost
      - renews
```

## Weekly review (~10 min)

- Empty [[Inbox]] into projects, services or notes
- Update `status` and `next` on each active project
- Check *Coming up* above
- Set finished projects to `status: done`

---
Status values: `idea` · `active` · `waiting` · `done` · `dropped`
Never store passwords, keys or tokens here. Point to the password manager entry instead.
