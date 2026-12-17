# detect-git-demo

Sample OCSF detection rules packaged for **Cribl Detect's Git rule source**.

## Layout

```
package.json                     # must contain "criblDetect": { "ruleSource": 1 }
data/detections/
  identity/okta/                 # single rule per file (YAML)
  identity/windows/              # { version, defaults, rules: [...] } (YAML)
  endpoint/windows/              # multiple YAML documents separated by ---
  cloud/aws/                     # list of rules (JSON)
  network/                       # scheduled_query rule (YAML)
```

Each folder deliberately uses a different supported rule-file shape so the demo
shows them all:

| File | Shape | Rules |
| --- | --- | --- |
| `identity/okta/okta_failed_sign_in.yaml` | one rule | Okta failed sign-in |
| `identity/okta/okta_mfa_factor_reset.yaml` | one rule | Okta MFA factor reset |
| `identity/windows/account_changes.yaml` | `{ version, defaults, rules }` | user added to admin group, account created, account enabled |
| `endpoint/windows/suspicious_processes.yaml` | `---` documents | Office spawning shell, LOLBin certutil, PsExec service |
| `cloud/aws/cloudtrail_api.json` | JSON list | root console login, CloudTrail stopped, S3 bucket made public |
| `network/brute_force_by_source.yaml` | scheduled query | ≥10 failed logons from one source in 15m |

## Demo workflow

1. Point Detect's Git rule source at this repo (Path: repo root).
2. Make a change under `data/detections/`.
3. **Bump `version` in `package.json`** — the leader installs a new commit only
   when its version is higher than the one already installed.
4. Commit and push; Detect picks up the new rules.

## Rules of the road

- Rule ids: start with a letter or digit; only letters, digits, `_`, `.`, `-`; ≤ 128 chars.
- Stream rules need `condition`. Scheduled query rules (`rule_type: scheduled_query`)
  need `correlation.query`, `correlation.schedule`, and `correlation.lookback`.
- Never put pipelines/routes or other config under `default/` — Detect removes a pack that has it.
- Files outside `data/detections/` are ignored.
- Limits: 8 MiB of rule files total, 1 MiB per rule file, 32 MiB pack, 20,000 files.
