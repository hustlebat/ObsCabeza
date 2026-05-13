### Hammer CLI Cheatsheet

_(for Red Hat Satellite / Foreman 6.x, tested on 6.15)_

---

#### 1 Global anatomy

```bash
hammer [GLOBAL-OPTIONS] <sub-command> <action> [OPTIONS]
```

|GLOBAL OPTION|Purpose|Note|
|---|---|---|
|`-u`, `-p`|Username / password|**Must come before** the sub-command when used on the CLI.|
|`--server`, `--no-verify-ssl`|Target a specific Satellite and skip SSL verify (CI use).||
|`--output table|csv|json|
|`--per-page N`|Increase page size when listing lots of objects.||
|`--help` or `hammer <sub-command> --help`|Context-sensitive help.||

**Config file** (`~/.hammer/cli.modules.d/foreman.yml`):

```yaml
:foreman:
  :username: admin
  :password: 'YourP@ss'
  :host: 'https://satellite.example.com'
  :use_sessions: true      # caches a ticket for 1 hour
```

Use `hammer auth login` once per session when `:use_sessions` is on.

---

#### 2 Hosts & host collections

```bash
hammer host list --search 'lifecycle_environment = PROD_PM'
hammer host info --id 42
hammer host update --id 42 --comment 'retired'
hammer host delete --name srv-old01
hammer host-collection add-host --host-collection "Patch Group" --host srv01
```

Power operations (requires Smart Proxy features):

```bash
hammer host power --name srv01 --action status|start|stop|reboot
```

---

#### 3 Content & patching

```bash
# Content view publish + promote
hammer content-view publish --name CV_RHEL9 --description "June 2025"
hammer content-view version promote \
       --content-view CV_RHEL9 --to-lifecycle-environment PROD_PM

# Sync plans
hammer sync-plan list
hammer sync-plan create --name "Daily Upstream" --interval daily --sync-date "23:00"

# Errata examples
hammer erratum list --search 'security = true and type = bugfix'
hammer host errata apply --host srv01 --errata-ids 12345,67890
```

---

#### 4 Job templates

```bash
# Discover templates
hammer job-template list --per-page 999
hammer job-template info --name "Arendt Ansible - Patching with snapshot"

# Import / export (good for Git):
hammer job-template dump --id 217 > template.erb
hammer job-template create --file template.erb --name "New Template" --job-category Ansible
```

Add an input to a template:

```bash
hammer job-template update --id 217 \
  --inputs '{"snapshot_name":{"required":false,"default":""}}'
```

---

#### 5 Job invocations (runbooks, Ansible, remote commands)

**Run now on selected hosts**

```bash
hammer job-invocation create \
  --job-template "Run yum update" \
  --search-query 'name ~ srv* and lifecycle_environment = PROD_PM' \
  --inputs '{"package":"httpd"}'
```

**Schedule once in the future**

```bash
hammer job-invocation create \
  --job-template "Arendt Ansible - Patching with snapshot" \
  --search-query 'id ^ (1)' \
  --start-at "2025-06-28 10:00:00 +0200" \
  --inputs '{"lifecycle_environment":"PROD_PM"}'
```

**Recurring (cron-like)**

```bash
--cron-line "0 3 * * 6"     # every Saturday 03:00
```

Other handy options

|Option|What it does|
|---|---|
|`--max-concurrency N`|Limit parallel hosts.|
|`--timeout MINUTES`|Hard stop after X minutes.|
|`--randomized-ordering true`|Shuffle host order.|

Monitor:

```bash
hammer job-invocation output --id 555 --host srv01
hammer job-invocation cancel --id 555
```

---

#### 6 Subscriptions & lifecycle

```bash
# Import manifest
hammer subscription upload --file manifest.zip

# Activate a key for onboarding
hammer activation-key create \
   --name "RHEL9_PROD" --lifecycle-environment PROD_PM \
   --content-view CV_RHEL9
hammer activation-key add-subscription --name "RHEL9_PROD" --subscription-id 123
```

---

#### 7 Search language quick-ref

```
name ~ web*                   # wildcard
environment = Library         # exact
errata_status = security      # enum
(hostgroup ~ 'Windows' or os = 'RedHat 9')
```

`hammer <entity> list --search '<expression>'`

---

#### 8 Reporting & scripting tricks

```bash
# CSV ready for Excel
hammer host list --fields "Id,Name,Operating System,Content View" --output csv > hosts.csv

# JSON + jq
hammer content-view version list --json | jq '.[] | {id,name,version}'
```

---

#### 9 Handy one-liners

```bash
# Show last published CV version
hammer content-view version list --content-view CV_RHEL9 \
       --order "created desc" --limit 1

# Bulk reboot a host collection
hammer --csv host-collection list | \
  awk -F, '$2=="Patch Group"{print $1}' | \
  xargs -I{} hammer host power --id {} --action reboot
```

---

#### 10 Useful environment variables

```bash
export HAMMER_USERNAME=admin
export HAMMER_PASSWORD='YourP@ss'
export HAMMER_REFRESH=1               # always renew the session ticket
```

---

### Quick checklist before running a production job invocation

1. **Template inputs** match? → `hammer job-template info …`
    
2. Correct **host search** returns what you expect? → `hammer host list --search …`
    
3. Non-interactive auth ready? (`foreman.yml` or `HAMMER_*` env vars)
    
4. Dry-run first if possible (`--noop` for Ansible jobs).
    
5. Log output: `/var/log/foreman/production.log` and `/var/log/foreman-proxy/proxy.log`.
    

Keep this cheatsheet close; most day-to-day Satellite automation fits into these patterns. Happy hammering!

-------------------------------------

AM UseCases


hammer job-invocation create \
  --job-template "Arendt Ansible - Patching with snapshot" \
  --organization "Arendt" \
  --location "Luxembourg" \
  --search-query "id ^ (1)" \
  --start-at "2025-06-28 07:00:00 +0200" \
  --inputs '{"lifecycle_environment":"PROD_AM"}'


hammer job-invocation create \
  --job-template "Arendt Ansible - Patching with snapshot" \
  --organization "Arendt" \
  --location "Luxembourg" \
  --search-query "id ^ (1)" \
  --start-at "2025-06-28 10:00:00 +0200" \
  --inputs '{"lifecycle_environment":"PROD_PM"}'



hammer job-invocation create   --job-template "Arendt Ansible - Manage snapshots"   --search-query 'id ^ (1)'   --inputs '{"snapshot-name":"before patching","snapshot-state":"absent","snapshot_target":"both","input_target":"env","lifecycle_environment":"DEV_QA_AM,UAT_AM"}'
Job invocation 10293 created
vf