# RealUptime: check monitor status

A composite GitHub Action that checks one or more of your
[RealUptime](https://realuptime.io) monitors and fails the
workflow (or just reports outputs) based on their current status. It calls the
same public REST API documented at
[realuptime.io/docs/api](https://realuptime.io/docs/api), so there is no extra
service and no polling infrastructure to run yourself.

Works on every RealUptime plan, including Free. Store a read-only RealUptime
API key as a GitHub Actions secret. Plans are Free, Pro and Business; see
[realuptime.io/pricing](https://realuptime.io/pricing).

Every plan includes [Monitoring](https://realuptime.io/monitor), with public
[status pages](https://realuptime.io/status), and
[Errors](https://realuptime.io/errors) for error tracking.
[Outages](https://realuptime.io/outages) is a free public outage tracker.

RealUptime is a GitHub Technology Partner.

This repository is a read-only publish surface and its history is rewritten
on release. For questions or problems, use the docs at
[realuptime.io/docs/github-action](https://realuptime.io/docs/github-action)
or contact support@realuptime.io; pull requests here cannot be merged.

## Usage

```yaml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      # ... your deploy steps ...

      - name: Confirm production is healthy before finishing
        uses: RealUptimeHQ/check-status-action@v1
        with:
          api-key: ${{ secrets.REALUPTIME_API_KEY }}
          check-ids: "11111111-1111-1111-1111-111111111111"
```

Pin to a release tag (`@v1`) or a commit SHA, not `@main`.

### Checking multiple monitors

```yaml
- name: Confirm all regions are healthy
  uses: RealUptimeHQ/check-status-action@v1
  with:
    api-key: ${{ secrets.REALUPTIME_API_KEY }}
    check-ids: |
      11111111-1111-1111-1111-111111111111
      22222222-2222-2222-2222-222222222222
```

Find a monitor's id from the dashboard (each monitor's detail view) or by
calling `GET /checks` yourself:

```bash
curl https://realuptime.io/api/v1/checks -H "Authorization: Bearer ru_live_..."
```

### Reporting instead of failing

Set `fail-on: ""` to never fail the step, and read the `all_operational` /
`results` outputs yourself:

```yaml
- name: Check status
  id: check
  uses: RealUptimeHQ/check-status-action@v1
  with:
    api-key: ${{ secrets.REALUPTIME_API_KEY }}
    check-ids: "11111111-1111-1111-1111-111111111111"
    fail-on: ""

- name: Notify on partial degradation
  if: steps.check.outputs.all_operational == 'false'
  run: echo "Degraded: ${{ steps.check.outputs.results }}"
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `api-key` | yes | | A read-only RealUptime API key, from any plan including Free. `read` scope is enough (this action never changes anything). Store as a secret, never inline. |
| `check-ids` | yes | | One or more monitor ids, comma- or newline-separated. |
| `fail-on` | no | `down,degraded` | Comma-separated statuses that fail the step: `operational`, `degraded`, `down`, `stale`, `unknown`. Pass `""` to never fail and only report outputs. |
| `base-url` | no | `https://realuptime.io/api/v1` | Override for testing against a non-production instance. |

## Outputs

| Output | Description |
|---|---|
| `all_operational` | `"true"` if every checked monitor's status was outside the `fail-on` list, `"false"` otherwise. |
| `failure_count` | Number of monitors that errored or matched a `fail-on` status. |
| `results` | JSON array, one entry per checked monitor: `{ checkId, ok, name?, url?, status?, error? }`. |

## Status meanings

| Status | Meaning |
|---|---|
| `operational` | No fresh region reports down. |
| `degraded` | Some fresh regions report down, or full down-coverage isn't confirmed yet. |
| `down` | All of the monitor's selected regions are fresh and reporting down. |
| `stale` | Every region has reported at least once, but none within two of the monitor's own intervals, never under 3 minutes. |
| `unknown` | No region has ever reported for this monitor. |

`stale` and `unknown` are excluded from the default `fail-on` list because
they mean "we don't have fresh data," not a confirmed outage.

## Rate limits and scope

One `GET /checks/:id` request per `check-ids` entry per run, against a
budget of 120 reads a minute per API key on Pro and Business, or 60 requests a
minute across the account on Free. A `read`-scope API key is sufficient
and recommended, since this action never creates, updates, or deletes a
monitor.

## License

MIT, see [LICENSE](./LICENSE).
