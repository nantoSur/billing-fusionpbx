# Billing FusionPBX

A billing and rate-management application for outbound calls on [FusionPBX](https://www.fusionpbx.com/). It reads CDRs from `v_xml_cdr`, calculates call costs based on the destination prefix and the gateway provider, and stores the results in `v_cdr_rated` for reporting and invoicing.

> Status: community/custom app, not part of the official FusionPBX distribution. Test it on a staging server before using it in production.

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Requirements](#requirements)
- [Database Schema](#database-schema)
- [Deployment Tutorial](#deployment-tutorial)
  - [1. Back Up First](#1-back-up-first)
  - [2. Download the Application](#2-download-the-application)
  - [3. Set File Ownership and Permissions](#3-set-file-ownership-and-permissions)
  - [4. Register the Application with FusionPBX](#4-register-the-application-with-fusionpbx)
  - [5. Add the provider_uuid Column to v_gateways](#5-add-the-provider_uuid-column-to-v_gateways)
  - [6. Verify the Installation](#6-verify-the-installation)
- [Initial Configuration](#initial-configuration)
  - [Call Types](#call-types)
  - [Providers](#providers)
  - [Rates](#rates)
  - [Map Gateway to Provider](#map-gateway-to-provider)
  - [Permissions and Groups](#permissions-and-groups)
- [CSV Import and Export](#csv-import-and-export)
- [CDR Rating](#cdr-rating)
  - [Manual Rating from the UI](#manual-rating-from-the-ui)
  - [Automatic Rating with Cron](#automatic-rating-with-cron)
  - [Calculation Logic](#calculation-logic)
- [Reports and Invoices](#reports-and-invoices)
- [Deployment Checklist](#deployment-checklist)
- [Troubleshooting](#troubleshooting)
- [Backup, Upgrade, and Uninstall](#backup-upgrade-and-uninstall)
- [Security](#security)
- [File Structure](#file-structure)
- [License](#license)

## Features

- Dashboard summary: total calls, outbound calls, unrated CDRs, and current-month cost.
- Multi-domain master data: providers, call types, and per-prefix rates.
- Automatic rating from `v_xml_cdr` to `v_cdr_rated`, either through the UI or a CLI cron job.
- Longest-prefix-match rate selection.
- Purchase cost, sale price, and profit calculation per call.
- CSV import for providers, call types, and rates.
- CSV export for providers, call types, rates, reports, and invoices.
- Invoices in HTML, with CSV and PDF export.
- Mark CDRs as `invoiced` so they are not billed twice.
- Domain filter support for superadmins with the `domain_select` permission.

## How It Works

```text
FreeSWITCH
   |  stores CDRs
   v
v_xml_cdr
   |  billing_cron.php / "Rate CDRs" button
   |  1. select outbound calls with billsec > 0
   |  2. extract the gateway name from last_arg
   |  3. map gateway -> provider (v_gateways.provider_uuid)
   |  4. find the rate with the longest matching prefix
   |  5. calculate cost, sale price, and profit
   v
v_cdr_rated
   |
   +--> Billing Report  (details + profit)
   +--> Invoice         (cost + invoiced flag + CSV/PDF export)
```

## Requirements

| Component | Requirement |
|---|---|
| FusionPBX | 5.x (5.4 / 5.5 / recent master recommended) |
| Database | PostgreSQL (recommended). The rating query uses the `||` operator, so it is not compatible with MySQL. |
| PHP | 7.4+ (8.1/8.2 recommended), with `pdo_pgsql`, `mbstring`, and `json` extensions |
| Web server | Nginx or Apache, matching your FusionPBX installation |
| FreeSWITCH | CDR logging enabled and CDRs stored in `v_xml_cdr` |
| Access | A FusionPBX `superadmin` user |
| TCPDF | `resources/tcpdf/tcpdf.php` (usually bundled with FusionPBX) for PDF export |
| Example OS | Debian 12 / Ubuntu 22.04 / 24.04, web user `www-data` |

Make sure the **xml_cdr** application is running and outbound CDRs are actually being written to `v_xml_cdr`. Without CDRs, the billing application has no data to process.

## Database Schema

The application creates the following four tables during the schema upgrade:

| Table | Purpose |
|---|---|
| `v_providers` | Provider / carrier master data |
| `v_call_types` | Call categories (for example: National, International) |
| `v_provider_rates` | Rates per provider and destination prefix |
| `v_cdr_rated` | Rating result per CDR |

Important columns:

- `v_provider_rates`: `provider_uuid`, `call_type_uuid`, `rate_prefix`, `rate_name`, `rate_cost`, `rate_sale_cost`, `rate_setup_fee`, `rate_increment`, `rate_currency`, `rate_enabled`.
- `v_cdr_rated`: `xml_cdr_uuid`, `provider_uuid`, `provider_rate_uuid`, `rate_prefix`, `rate_cost`, `rate_increment`, `billable_seconds`, `setup_fee`, `total_cost`, `sale_cost`, `profit`, `currency`, `invoiced`.

The application does **not** add columns to built-in FusionPBX tables. However, rating requires one extra column in `v_gateways`, namely `provider_uuid`, which must be created manually (see [step 5](#5-add-the-provider_uuid-column-to-v_gateways)).

## Deployment Tutorial

The examples below assume a standard FusionPBX installation at `/var/www/fusionpbx` with the web server user `www-data`. Adjust the path, database name, and user if your installation differs.

### 1. Back Up First

Always back up the database and application folder before changing the schema.

```bash
# Back up the database (adjust the database name)
sudo -u postgres pg_dump fusionpbx > /root/fusionpbx-$(date +%F).sql

# Back up the FusionPBX folder (at minimum the app folder)
sudo tar czf /root/fusionpbx-app-$(date +%F).tar.gz /var/www/fusionpbx/app
```

Check the backups:

```bash
ls -lh /root/fusionpbx-*.sql /root/fusionpbx-app-*.tar.gz
```

### 2. Download the Application

The application must live in the `app/billing` folder so the URLs and `require` statements inside the code work correctly.

**Option A - Git clone (recommended):**

```bash
cd /var/www/fusionpbx/app

# If a billing folder already exists, move it aside first
sudo mv billing billing.bak.$(date +%F) 2>/dev/null || true

sudo git clone https://github.com/nantoSur/billing-fusionpbx.git billing
```

**Option B - Download the ZIP:**

```bash
cd /tmp
curl -L -o billing.zip https://github.com/nantoSur/billing-fusionpbx/archive/refs/heads/main.zip
unzip -o billing.zip
sudo mv billing-fusionpbx-main /var/www/fusionpbx/app/billing
```

The result should look like this:

```text
/var/www/fusionpbx/app/billing/
├── app_config.php
├── app_menu.php
├── billing.php
├── billing_cron.php
├── billing_invoice.php
├── billing_report.php
├── billing_providers.php
├── billing_rates.php
└── ...
```

Check the PHP syntax:

```bash
cd /var/www/fusionpbx/app/billing
for f in *.php; do php -l "$f" || break; done
```

### 3. Set File Ownership and Permissions

```bash
sudo chown -R www-data:www-data /var/www/fusionpbx/app/billing
sudo find /var/www/fusionpbx/app/billing -type d -exec chmod 755 {} \;
sudo find /var/www/fusionpbx/app/billing -type f -exec chmod 644 {} \;
```

If your web server user is not `www-data` (for example `nginx` or `apache`), use that user instead.

### 4. Register the Application with FusionPBX

FusionPBX reads `app_config.php` (schema + permissions) and `app_menu.php` (menu).

**Using the Web UI:**

1. Log in as `superadmin`.
2. Go to **Advanced > Upgrade**.
3. Check and run the following, in order:
   - **Schema** — creates `v_providers`, `v_call_types`, `v_provider_rates`, and `v_cdr_rated`.
   - **App Defaults** — scans application defaults (this app has no `app_defaults.php`, so nothing specific changes).
   - **Menu Defaults** — adds the Billing menu.
   - **Permission Defaults** — registers the application permissions.
4. Click **Execute**.
5. **Log out and log back in** so the session picks up the new permissions.

**Using the CLI (alternative):**

```bash
sudo -u www-data php /var/www/fusionpbx/core/upgrade/upgrade.php --schema
sudo -u www-data php /var/www/fusionpbx/core/upgrade/upgrade.php --defaults
sudo -u www-data php /var/www/fusionpbx/core/upgrade/upgrade.php --menu default
sudo -u www-data php /var/www/fusionpbx/core/upgrade/upgrade.php --permissions
```

> Note: `--menu default` restores the entire menu to its default state. If your FusionPBX menu is heavily customized, use the **Menu Defaults** checkbox in the UI instead, or add the Billing menu manually through **Advanced > Menu Manager**:
>
> - Title: `Billing`
> - Link: `/app/billing/billing.php`
> - Parent: `Reports`
> - Groups: `admin`, `superadmin`

Verify that the tables were created:

```bash
sudo -u postgres psql fusionpbx -c "\dt v_providers v_call_types v_provider_rates v_cdr_rated"
```

### 5. Add the provider_uuid Column to v_gateways

This is a **required** step and is easy to miss. When processing CDRs, the application runs:

```sql
select provider_uuid from v_gateways where gateway = ...
```

A standard FusionPBX installation does not have a `provider_uuid` column in `v_gateways`. Without it, the cron job and the rating button fail with `column "provider_uuid" does not exist`.

Run the following SQL (through **Advanced > SQL Query** or `psql`):

```bash
sudo -u postgres psql fusionpbx <<'SQL'
ALTER TABLE v_gateways ADD COLUMN IF NOT EXISTS provider_uuid uuid;
CREATE INDEX IF NOT EXISTS idx_v_gateways_provider_uuid ON v_gateways (provider_uuid);
SQL
```

Verify it:

```bash
sudo -u postgres psql fusionpbx -c "\d v_gateways" | grep provider_uuid
```

This column is not populated automatically. Map gateways to providers after creating the provider master data; see [Map Gateway to Provider](#map-gateway-to-provider).

### 6. Verify the Installation

1. Log in as superadmin.
2. Confirm that the **Reports > Billing** menu appears.
3. Open the Billing page. The dashboard should load without errors.
4. Check the tables with psql:

```bash
sudo -u postgres psql fusionpbx -c "select count(*) from v_providers;"
sudo -u postgres psql fusionpbx -c "select count(*) from v_provider_rates;"
sudo -u postgres psql fusionpbx -c "select count(*) from v_cdr_rated;"
```

If the page is blank or returns a 500 error, see [Troubleshooting](#troubleshooting).

## Initial Configuration

The correct data-entry order is:

```text
Call Types  ->  Providers  ->  Rates  ->  Gateway Mapping  ->  Rating
```

### Call Types

Menu: **Reports > Billing > Call Types**.

Fields:

| Field | Description |
|---|---|
| `call_type_name` | Type name, for example `National`, `International`, `SMS` |
| `call_type_description` | Optional description |
| `call_type_enabled` | `true` / `false` |

Call types are only used to group data for reports. They do not affect prefix matching.

### Providers

Menu: **Reports > Billing > Providers**.

Fields:

| Field | Description |
|---|---|
| `provider_name` | Provider name; must be unique per domain because it is used during rate import |
| `provider_description` | Optional description |
| `provider_enabled` | `true` / `false` |

A provider represents a carrier or terminating partner. One provider is usually paired with one outbound gateway.

### Rates

Menu: **Reports > Billing > Rates > Add**.

| Field | Description |
|---|---|
| `provider_uuid` | Rate owner (required) |
| `call_type_uuid` | Call type (optional) |
| `rate_prefix` | Destination prefix, for example `62812`, `021`, `1415` (required) |
| `rate_name` | Rate name, for example `Indonesia Mobile` |
| `rate_cost` | Purchase price per minute in IDR (required) |
| `rate_sale_cost` | Sale price per minute in IDR (optional) |
| `rate_setup_fee` | One-time connection fee per call (IDR) |
| `rate_increment` | Billing rounding increment in seconds: `1`, `6`, `10`, `30`, `60` |
| `rate_currency` | Currency code, defaults to `IDR` |
| `rate_enabled` | `true` / `false` |

Matching rules:

- A rate matches when `destination_number LIKE '<prefix>%'`.
- When multiple prefixes match, the **longest prefix wins**.
- If the gateway is mapped to a provider, only that provider's rates are considered.
- If the gateway is not mapped, the application uses a rate from any provider with the longest matching prefix.

Example: a call to `628123456789` matches the prefix `62812` (more specific) before `62` or `628`.

### Map Gateway to Provider

List gateways and providers:

```bash
sudo -u postgres psql fusionpbx -c "select gateway_uuid, domain_uuid, gateway, provider_uuid from v_gateways order by gateway;"
sudo -u postgres psql fusionpbx -c "select provider_uuid, domain_uuid, provider_name from v_providers order by provider_name;"
```

Update by `gateway_uuid` (safest):

```bash
sudo -u postgres psql fusionpbx -c "update v_gateways set provider_uuid = '<PROVIDER_UUID>' where gateway_uuid = '<GATEWAY_UUID>';"
```

Or by gateway name and provider name within the same domain:

```bash
sudo -u postgres psql fusionpbx <<'SQL'
UPDATE v_gateways g
SET provider_uuid = p.provider_uuid
FROM v_providers p
WHERE g.domain_uuid = p.domain_uuid
  AND g.gateway = 'telkom-sip'
  AND p.provider_name = 'TELKOM';
SQL
```

The gateway name is taken from the CDR `last_arg` field using the pattern `sofia/gateway/<gateway-name>`. Make sure `v_gateways.gateway` exactly matches the gateway name used in your dialplan.

### Permissions and Groups

Default permissions from `app_config.php`:

| Permission | Default groups |
|---|---|
| `billing_view` | admin, superadmin |
| `billing_report` | admin, superadmin |
| `billing_invoice` | admin, superadmin |
| `billing_rates_add` | superadmin |
| `billing_rates_edit` | superadmin |
| `billing_rates_delete` | superadmin |
| `provider_add` | superadmin |
| `provider_edit` | superadmin |
| `provider_delete` | superadmin |
| `provider_rate_add` | superadmin |
| `provider_rate_edit` | superadmin |
| `provider_rate_delete` | superadmin |
| `call_type_add` | superadmin |
| `call_type_edit` | superadmin |
| `call_type_delete` | superadmin |

In practice, admins can only view the dashboard, reports, and invoices. To manage providers and rates, use superadmin or grant the permissions to other groups through **Advanced > Group Manager**.

After changing groups or permissions, **log out and log back in**, and if needed run **Status > SIP Status > Flush Cache**.

## CSV Import and Export

Each master page (Providers, Rates, Call Types) has a **CSV** button (export) and an **Import CSV** button.

General import rules:

- The first row **must be a header**. Import always starts from the second row.
- Save the file as **UTF-8**.
- Supported delimiters: comma `,`, pipe `|`, semicolon `;`, or tab.
- Header fields are mapped automatically when they match the field names; otherwise map them manually on the preview screen.
- Import runs for the domain currently active in the session.

### Import Call Types

```csv
call_type_name,call_type_description,call_type_enabled
National,National calls,true
International,International calls,true
```

### Import Providers

```csv
provider_name,provider_description,provider_enabled
TELKOM,PT Telkom Indonesia,true
XL AXIATA,PT XL Axiata Tbk,true
```

### Import Rates

```csv
provider_name,call_type_name,rate_prefix,rate_name,rate_cost,rate_setup_fee,rate_increment,rate_currency,rate_enabled
TELKOM,National,021,Jakarta,900,0,60,IDR,true
TELKOM,National,0813,Indonesia Mobile,900,0,6,IDR,true
XL AXIATA,National,0817,XL Mobile,850,0,6,IDR,true
```

Important notes:

- `provider_name` and `call_type_name` must exactly match existing records.
- `rate_cost` is required and must be numeric.
- Rate import **does not support `rate_sale_cost` yet**. After importing, fill in the sale price through the rate edit page, or update it via SQL if necessary.
- If a provider is not found, the rate is still imported with an empty `provider_uuid` and may match gateways that are not mapped.
- Import order: **Call Types -> Providers -> Rates**.

Rate export produces the same columns as the example above, so it can be used as a template.

## CDR Rating

Rating moves outbound CDRs from `v_xml_cdr` into `v_cdr_rated` together with the calculated costs.

### Manual Rating from the UI

1. Go to **Reports > Billing > Reports**.
2. Select the start and end dates.
3. Select a domain (superadmin) or caller ID if needed.
4. Click **Rate CDRs**.

This processes outbound CDRs that are not yet in `v_cdr_rated` for the selected date range and domain.

### Automatic Rating with Cron

CLI script: `/var/www/fusionpbx/app/billing/billing_cron.php`.

Run it manually for testing:

```bash
sudo -u www-data php /var/www/fusionpbx/app/billing/billing_cron.php
```

Backfill a specific period:

```bash
sudo -u www-data php /var/www/fusionpbx/app/billing/billing_cron.php \
  --start=2026-01-01 \
  --end=2026-01-31
```

Restrict to one domain:

```bash
sudo -u www-data php /var/www/fusionpbx/app/billing/billing_cron.php \
  --domain=<DOMAIN_UUID>
```

> Use the `--start=YYYY-MM-DD`, `--end=YYYY-MM-DD`, and `--domain=UUID` formats (with an equals sign). With no arguments, the script processes CDRs from the start of the current month through today.

Example cron entry every 15 minutes:

```bash
sudo mkdir -p /var/log/fusionpbx
sudo touch /var/log/fusionpbx/billing_cron.log
sudo chown www-data:www-data /var/log/fusionpbx/billing_cron.log
```

Create `/etc/cron.d/billing-fusionpbx`:

```cron
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
*/15 * * * * www-data flock -n /tmp/billing_cron.lock /usr/bin/php /var/www/fusionpbx/app/billing/billing_cron.php >> /var/log/fusionpbx/billing_cron.log 2>&1
```

`flock -n` prevents two rating processes from running at the same time. If `flock` is unavailable, remove that part.

Check the log:

```bash
sudo tail -f /var/log/fusionpbx/billing_cron.log
```

Example output:

```text
[2026-01-31 10:15:01] Rating CDRs from 2026-01-01 to 2026-01-31
[2026-01-31 10:15:01] Found 128 unrated CDRs
[2026-01-31 10:15:03] Rated 128 CDRs successfully.
```

### Calculation Logic

A CDR is processed only when:

- `direction = 'outbound'`
- `billsec > 0`
- `hangup_cause` is not `ORIGINATOR_CANCEL`, `CALL_REJECTED`, `NO_ANSWER`, or `UNALLOCATED_NUMBER`
- it is not already present in `v_cdr_rated`

Formulas:

```text
billable_seconds = ceil(billsec / rate_increment) * rate_increment
total_cost       = (rate_cost / 60) * billable_seconds + rate_setup_fee
sale_cost        = (rate_sale_cost / 60) * billable_seconds + rate_setup_fee   (if rate_sale_cost > 0)
profit           = sale_cost - total_cost                                      (if sale_cost > 0)
```

Example 1 - 60-second increment:

```text
billsec          = 65 seconds
rate_increment   = 60
billable_seconds = ceil(65 / 60) * 60 = 120 seconds
rate_cost        = IDR 900/minute
setup_fee        = IDR 0
total_cost       = (900 / 60) * 120 + 0 = IDR 1,800

rate_sale_cost   = IDR 1,200/minute
sale_cost        = (1200 / 60) * 120 + 0 = IDR 2,400
profit           = 2,400 - 1,800 = IDR 600
```

Example 2 - 6-second increment:

```text
billsec          = 65 seconds
rate_increment   = 6
billable_seconds = ceil(65 / 6) * 6 = 66 seconds
total_cost       = (900 / 60) * 66 = IDR 990
```

If **no rate matches**, the application still writes a row to `v_cdr_rated` with `total_cost = 0`. This prevents the CDR from being processed repeatedly. Therefore, after adding a new rate, delete the affected zero-cost rows from `v_cdr_rated` before rating them again.

## Reports and Invoices

### Billing Report

Menu: **Reports > Billing > Reports**.

Features:

- Filters for start/end date, domain, caller ID, and rows per page.
- Displays date, caller, destination, provider, call type, rate name, duration, billable seconds, rate, cost, sale, and profit.
- **Rate CDRs** button to process unrated CDRs.
- Delete button for selected rating rows (requires `billing_rates_delete`).
- Button to open the Invoice page with the same date/domain/caller filters.

### Invoice

Menu: **Reports > Billing > Invoice**.

Features:

- Filters for date, `invoiced` status, provider, domain, and caller ID.
- By default, only CDRs that are **not** invoiced are shown (`invoiced = false`).
- **CSV** and **PDF** export using the current filters.
- Select rows and click **Mark Invoiced** to mark them as billed.
- The grand total is displayed at the bottom.

Notes:

- The invoice uses `total_cost`, not `rate_sale_cost`. If you resell to customers at a sale price, use the **Sale** and **Profit** columns in the Billing Report.
- PDF export requires TCPDF at `/var/www/fusionpbx/resources/tcpdf/tcpdf.php`.
- Use the `invoiced = true` filter to browse records that have already been marked.

## Deployment Checklist

- [ ] Database and `app` folder backed up.
- [ ] Code is in `/var/www/fusionpbx/app/billing`.
- [ ] Owner is `www-data:www-data`, directories `755`, files `644`.
- [ ] `php -l` passes for every file.
- [ ] Schema upgrade succeeded; all 4 tables exist.
- [ ] `v_gateways.provider_uuid` column created and indexed.
- [ ] **Reports > Billing** menu appears after logout/login.
- [ ] Group permissions are correct.
- [ ] Call types, providers, and rates are populated.
- [ ] Gateways are mapped to providers.
- [ ] Cron is running and the log is being written.
- [ ] A test call is rated with the correct cost.
- [ ] Invoice page loads, and CSV/PDF export works.
- [ ] Web access uses HTTPS and is restricted.

## Troubleshooting

### `/app/billing/billing.php` returns 404

- Make sure the folder is named exactly `billing` inside `/var/www/fusionpbx/app/`.
- Make sure `billing.php` exists inside it.
- Check the Nginx/Apache configuration and web root.
- Check file permissions and ownership.

### "access denied"

- Permissions are not registered yet. Run **Permission Defaults** or `upgrade.php --permissions`.
- The user's group does not have the required permission.
- The session is stale. Log out and log back in.

### Blank page or HTTP 500

```bash
sudo tail -n 100 /var/log/nginx/error.log
sudo tail -n 100 /var/log/php*-fpm.log
```

Also check:

```bash
cd /var/www/fusionpbx/app/billing
for f in *.php; do php -l "$f"; done
```

Make sure the `pdo_pgsql` and `mbstring` extensions are enabled.

### Billing menu does not appear

- Run **Menu Defaults** (or add the menu manually through **Advanced > Menu Manager**).
- Make sure the parent `Reports` menu exists.
- Make sure the user's group includes `admin` or `superadmin`.
- In **Advanced > Menu Manager**, make sure the menu is not marked as *protected*.
- Log out and log back in.

### Cron fails with `column "provider_uuid" does not exist`

The `v_gateways.provider_uuid` column has not been created. Run the SQL from [step 5](#5-add-the-provider_uuid-column-to-v_gateways).

### CDRs are not being rated

Check each item:

1. The CDR exists with `direction = 'outbound'` and `billsec > 0`:

   ```bash
   sudo -u postgres psql fusionpbx -c "select xml_cdr_uuid, destination_number, billsec, hangup_cause from v_xml_cdr where direction = 'outbound' order by start_stamp desc limit 10;"
   ```

2. `hangup_cause` is not one of the excluded values.
3. The CDR is not already in `v_cdr_rated`:

   ```bash
   sudo -u postgres psql fusionpbx -c "select count(*) from v_xml_cdr c where c.direction = 'outbound' and c.billsec > 0 and not exists (select 1 from v_cdr_rated r where r.xml_cdr_uuid = c.xml_cdr_uuid);"
   ```

4. An enabled rate exists with a matching prefix.
5. The CDR date falls within the cron range (default: start of the current month through today).
6. PHP and database timezones are consistent. Check:

   ```bash
   php -r "echo date_default_timezone_get(), PHP_EOL;"
   sudo -u postgres psql fusionpbx -c "show timezone;"
   ```

### Cost is always IDR 0

- No rate matched, so the application wrote a zero-cost row.
- The rate prefix does not match the destination number.
- The rate is `disabled`.
- The CDR was already rated at zero; delete the related row from `v_cdr_rated` and rate it again.

### Profit is always IDR 0

- `rate_sale_cost` is not set. Remember that rate CSV import does not support this column.
- Fill in the sale price on the rate edit page, then re-rate the affected CDRs.

### PDF export fails

- Verify that `/var/www/fusionpbx/resources/tcpdf/tcpdf.php` exists.
- Verify the PHP extensions required by TCPDF are enabled (usually `gd` and `mbstring`).
- Check the PHP log for details.

### The wrong provider's rate is used

- Make sure `v_gateways.provider_uuid` is populated for that gateway.
- Make sure the gateway name in `v_gateways` matches the name in the CDR `last_arg`.
- If `provider_uuid` is empty, the application uses any provider's rate with the longest matching prefix.

## Backup, Upgrade, and Uninstall

### Regular Backups

Back up the billing tables and application folder:

```bash
sudo -u postgres pg_dump fusionpbx \
  -t v_providers -t v_call_types -t v_provider_rates -t v_cdr_rated \
  > /root/billing-$(date +%F).sql

sudo tar czf /root/billing-app-$(date +%F).tar.gz /var/www/fusionpbx/app/billing
```

### Upgrading the Application

```bash
cd /var/www/fusionpbx/app/billing
sudo -u www-data git pull
sudo chown -R www-data:www-data /var/www/fusionpbx/app/billing
sudo -u www-data php /var/www/fusionpbx/core/upgrade/upgrade.php --schema
sudo -u www-data php /var/www/fusionpbx/core/upgrade/upgrade.php --permissions
```

Log out and log back in after upgrading.

### Uninstalling

Remove the application from FusionPBX:

```bash
# Remove the application folder
sudo rm -rf /var/www/fusionpbx/app/billing

# Remove the Billing menu through Advanced > Menu Manager
```

To delete the data as well (**permanent, back up first**):

```bash
sudo -u postgres psql fusionpbx <<'SQL'
DROP TABLE IF EXISTS v_cdr_rated;
DROP TABLE IF EXISTS v_provider_rates;
DROP TABLE IF EXISTS v_call_types;
DROP TABLE IF EXISTS v_providers;
ALTER TABLE v_gateways DROP COLUMN IF EXISTS provider_uuid;
SQL
```

Also remove the `billing_*`, `provider_*`, and `call_type_*` permissions from Group Manager if they are no longer needed.

## Security

- Run FusionPBX behind HTTPS.
- Restrict access to admin pages and `/app/billing/` to office IPs or a VPN where possible.
- Use a superadmin account only for configuration; day-to-day admins can use the `admin` group.
- Never expose `billing_cron.php` through the web; it is intended for CLI use.
- Protect backup files that contain rate and CDR data.
- Review cron and web server logs regularly.

## File Structure

| File | Purpose |
|---|---|
| `app_config.php` | Application definition, permissions, and database schema |
| `app_menu.php` | FusionPBX menu (under Reports) |
| `app_languages.php` | Label translations (English/Indonesian) |
| `billing.php` | Summary dashboard |
| `billing_providers.php` | Provider list, CSV export, delete |
| `billing_provider_edit.php` | Add/edit provider |
| `billing_providers_import.php` | Import providers from CSV |
| `billing_call_types.php` | Call type list |
| `billing_call_type_edit.php` | Add/edit call type |
| `billing_call_types_import.php` | Import call types from CSV |
| `billing_rates.php` | Rate list, CSV export |
| `billing_rate_edit.php` | Add/edit rate |
| `billing_rates_import.php` | Import rates from CSV |
| `billing_rate_delete.php` | Delete rate |
| `billing_report.php` | Manual rating and detailed report |
| `billing_invoice.php` | Invoice, CSV/PDF export, mark invoiced |
| `billing_cron.php` | Automatic rating via CLI/cron |

## License

`app_config.php` declares the **Mozilla Public License 1.1**. This repository does not include a `LICENSE` file; confirm with the repository owner before redistributing.

---

Built for the FusionPBX community. Pull requests and documentation improvements are welcome.
