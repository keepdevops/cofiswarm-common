# cofiswarm-common

Cofiswarm component: `common`.

- Layout: [REPO-STANDARD-LAYOUT](https://github.com/keepdevops/cofiswarm-docs/blob/main/REPO-STANDARD-LAYOUT.md)
- Migration: [MIGRATION-SPRINTS](https://github.com/keepdevops/cofiswarm-docs/blob/main/MIGRATION-SPRINTS.md)

## FHS paths

| Path | Purpose |
|------|---------|
| `/etc/cofiswarm/common/` | config |
| `/var/lib/cofiswarm/common/` | state |
| `/var/log/cofiswarm/common/` | logs |

## Test

```bash
./test/scripts/assert-layout.sh common
```
