# Billing FusionPBX

Aplikasi billing dan manajemen tarif panggilan keluar (outbound) untuk [FusionPBX](https://www.fusionpbx.com/). Aplikasi ini membaca CDR dari `v_xml_cdr`, menghitung biaya panggilan berdasarkan prefix tujuan dan provider gateway, lalu menyimpan hasilnya ke `v_cdr_rated` untuk kebutuhan laporan dan invoice.

> Status: aplikasi komunitas (custom app), bukan bagian resmi dari distribusi FusionPBX. Uji dulu di server staging sebelum dipakai di produksi.

## Daftar Isi

- [Fitur](#fitur)
- [Alur Kerja](#alur-kerja)
- [Kebutuhan Sistem](#kebutuhan-sistem)
- [Struktur Database](#struktur-database)
- [Tutorial Deploy](#tutorial-deploy)
  - [1. Backup](#1-backup)
  - [2. Unduh Kode Aplikasi](#2-unduh-kode-aplikasi)
  - [3. Atur Kepemilikan dan Permission File](#3-atur-kepemilikan-dan-permission-file)
  - [4. Registrasi Aplikasi ke FusionPBX](#4-registrasi-aplikasi-ke-fusionpbx)
  - [5. Tambah Kolom provider_uuid di v_gateways](#5-tambah-kolom-provider_uuid-di-v_gateways)
  - [6. Verifikasi Instalasi](#6-verifikasi-instalasi)
- [Konfigurasi Awal](#konfigurasi-awal)
  - [Tipe Panggilan](#tipe-panggilan)
  - [Provider](#provider)
  - [Tarif (Rates)](#tarif-rates)
  - [Mapping Gateway ke Provider](#mapping-gateway-ke-provider)
  - [Permission dan Group](#permission-dan-group)
- [Import dan Export CSV](#import-dan-export-csv)
- [Rating CDR](#rating-cdr)
  - [Rating Manual dari UI](#rating-manual-dari-ui)
  - [Rating Otomatis dengan Cron](#rating-otomatis-dengan-cron)
  - [Logika Perhitungan](#logika-perhitungan)
- [Laporan dan Invoice](#laporan-dan-invoice)
- [Checklist Deploy](#checklist-deploy)
- [Troubleshooting](#troubleshooting)
- [Backup, Upgrade, dan Uninstall](#backup-upgrade-dan-uninstall)
- [Keamanan](#keamanan)
- [Struktur File](#struktur-file)
- [Lisensi](#lisensi)

## Fitur

- Dashboard ringkasan: total panggilan, panggilan outbound, CDR yang belum di-rating, dan biaya bulan berjalan.
- Master data multi-domain: provider, tipe panggilan, dan tarif per prefix.
- Rating otomatis dari `v_xml_cdr` ke `v_cdr_rated`, baik lewat UI maupun cron CLI.
- Pencocokan tarif dengan metode **longest prefix match** (prefix terpanjang menang).
- Perhitungan biaya beli, harga jual, dan profit per panggilan.
- Import CSV untuk provider, tipe panggilan, dan tarif.
- Export CSV untuk provider, tipe panggilan, tarif, laporan, dan invoice.
- Invoice dalam tampilan HTML, export CSV, dan PDF.
- Penandaan CDR sebagai `invoiced` agar tidak tertagih dua kali.
- Dukungan filter domain untuk superadmin dengan permission `domain_select`.

## Alur Kerja

```text
FreeSWITCH
   │  menyimpan CDR
   ▼
v_xml_cdr
   │  billing_cron.php / tombol "Rate CDRs"
   │  1. ambil panggilan outbound dengan billsec > 0
   │  2. cari nama gateway dari kolom last_arg
   │  3. cocokkan gateway -> provider (v_gateways.provider_uuid)
   │  4. cari rate dengan prefix terpanjang
   │  5. hitung biaya, harga jual, profit
   ▼
v_cdr_rated
   │
   ├── Billing Report  (rincian + profit)
   └── Invoice         (cost + flag invoiced + export CSV/PDF)
```

## Kebutuhan Sistem

| Komponen | Kebutuhan |
|---|---|
| FusionPBX | 5.x (disarankan branch 5.4 / 5.5 / master terbaru) |
| Database | PostgreSQL (disarankan). Query rating memakai operator `||` sehingga tidak kompatibel dengan MySQL. |
| PHP | 7.4+ (disarankan 8.1/8.2), ekstensi `pdo_pgsql`, `mbstring`, `json` |
| Web server | Nginx atau Apache sesuai instalasi FusionPBX |
| FreeSWITCH | CDR logging aktif dan CDR tersimpan di `v_xml_cdr` |
| Akses | User `superadmin` FusionPBX |
| TCPDF | `resources/tcpdf/tcpdf.php` (biasanya sudah ada di FusionPBX) untuk export PDF |
| OS contoh | Debian 12 / Ubuntu 22.04 / 24.04, web user `www-data` |

Pastikan aplikasi **xml_cdr** sudah berjalan dan CDR panggilan keluar benar-benar masuk ke tabel `v_xml_cdr`. Tanpa CDR, aplikasi billing tidak akan menghasilkan data.

## Struktur Database

Aplikasi membuat empat tabel berikut saat upgrade schema:

| Tabel | Fungsi |
|---|---|
| `v_providers` | Master provider / carrier |
| `v_call_types` | Kategori panggilan (contoh: Nasional, Internasional) |
| `v_provider_rates` | Tarif per provider dan prefix tujuan |
| `v_cdr_rated` | Hasil rating per CDR |

Kolom penting:

- `v_provider_rates`: `provider_uuid`, `call_type_uuid`, `rate_prefix`, `rate_name`, `rate_cost`, `rate_sale_cost`, `rate_setup_fee`, `rate_increment`, `rate_currency`, `rate_enabled`.
- `v_cdr_rated`: `xml_cdr_uuid`, `provider_uuid`, `provider_rate_uuid`, `rate_prefix`, `rate_cost`, `rate_increment`, `billable_seconds`, `setup_fee`, `total_cost`, `sale_cost`, `profit`, `currency`, `invoiced`.

Aplikasi **tidak** menambahkan kolom ke tabel bawaan FusionPBX. Namun rating membutuhkan satu kolom tambahan di `v_gateways`, yaitu `provider_uuid`, yang harus dibuat manual (lihat [langkah 5](#5-tambah-kolom-provider_uuid-di-v_gateways)).

## Tutorial Deploy

Contoh di bawah memakai instalasi FusionPBX standar di `/var/www/fusionpbx` dengan web server user `www-data`. Sesuaikan path, nama database, dan user jika instalasi Anda berbeda.

### 1. Backup

Selalu backup database dan folder aplikasi sebelum mengubah schema.

```bash
# Backup database (sesuaikan nama database)
sudo -u postgres pg_dump fusionpbx > /root/fusionpbx-$(date +%F).sql

# Backup folder FusionPBX (minimal folder app)
sudo tar czf /root/fusionpbx-app-$(date +%F).tar.gz /var/www/fusionpbx/app
```

Cek hasil backup:

```bash
ls -lh /root/fusionpbx-*.sql /root/fusionpbx-app-*.tar.gz
```

### 2. Unduh Kode Aplikasi

Aplikasi harus berada di folder `app/billing` agar URL dan `require` di dalam kode bekerja.

**Opsi A - Git clone (disarankan):**

```bash
cd /var/www/fusionpbx/app

# Jika folder billing sudah ada, pindahkan dulu
sudo mv billing billing.bak.$(date +%F) 2>/dev/null || true

sudo git clone https://github.com/nantoSur/billing-fusionpbx.git billing
```

**Opsi B - Download ZIP:**

```bash
cd /tmp
curl -L -o billing.zip https://github.com/nantoSur/billing-fusionpbx/archive/refs/heads/main.zip
unzip -o billing.zip
sudo mv billing-fusionpbx-main /var/www/fusionpbx/app/billing
```

Hasil akhirnya harus seperti ini:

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

Cek sintaks PHP:

```bash
cd /var/www/fusionpbx/app/billing
for f in *.php; do php -l "$f" || break; done
```

### 3. Atur Kepemilikan dan Permission File

```bash
sudo chown -R www-data:www-data /var/www/fusionpbx/app/billing
sudo find /var/www/fusionpbx/app/billing -type d -exec chmod 755 {} \;
sudo find /var/www/fusionpbx/app/billing -type f -exec chmod 644 {} \;
```

Jika web server user bukan `www-data` (misalnya `nginx` atau `apache`), ganti sesuai user tersebut.

### 4. Registrasi Aplikasi ke FusionPBX

FusionPBX akan membaca `app_config.php` (schema + permission) dan `app_menu.php` (menu).

**Lewat Web UI:**

1. Login sebagai `superadmin`.
2. Buka **Advanced > Upgrade**.
3. Centang dan jalankan berurutan:
   - **Schema** — membuat tabel `v_providers`, `v_call_types`, `v_provider_rates`, `v_cdr_rated`.
   - **App Defaults** — memindai default aplikasi (aplikasi ini tidak punya `app_defaults.php`, jadi tidak ada perubahan khusus).
   - **Menu Defaults** — menambahkan menu Billing.
   - **Permission Defaults** — mendaftarkan permission aplikasi.
4. Klik **Execute**.
5. **Logout lalu login kembali** agar session permission diperbarui.

**Lewat CLI (alternatif):**

```bash
sudo -u www-data php /var/www/fusionpbx/core/upgrade/upgrade.php --schema
sudo -u www-data php /var/www/fusionpbx/core/upgrade/upgrade.php --defaults
sudo -u www-data php /var/www/fusionpbx/core/upgrade/upgrade.php --menu default
sudo -u www-data php /var/www/fusionpbx/core/upgrade/upgrade.php --permissions
```

> Catatan: `--menu default` mengembalikan seluruh menu ke default. Jika menu FusionPBX Anda sudah banyak dikustomisasi, gunakan centang **Menu Defaults** di UI atau tambahkan menu Billing secara manual lewat **Advanced > Menu Manager**:
>
> - Title: `Billing`
> - Link: `/app/billing/billing.php`
> - Parent: `Reports`
> - Groups: `admin`, `superadmin`

Verifikasi tabel sudah dibuat:

```bash
sudo -u postgres psql fusionpbx -c "\dt v_providers v_call_types v_provider_rates v_cdr_rated"
```

### 5. Tambah Kolom provider_uuid di v_gateways

Ini langkah yang **wajib** dan sering terlewat. Saat memproses CDR, aplikasi menjalankan query:

```sql
select provider_uuid from v_gateways where gateway = ...
```

FusionPBX standar belum memiliki kolom `provider_uuid` di `v_gateways`. Jika kolom ini tidak ada, cron dan tombol rating akan gagal dengan error `column "provider_uuid" does not exist`.

Jalankan SQL berikut (lewat **Advanced > SQL Query** atau `psql`):

```bash
sudo -u postgres psql fusionpbx <<'SQL'
ALTER TABLE v_gateways ADD COLUMN IF NOT EXISTS provider_uuid uuid;
CREATE INDEX IF NOT EXISTS idx_v_gateways_provider_uuid ON v_gateways (provider_uuid);
SQL
```

Verifikasi:

```bash
sudo -u postgres psql fusionpbx -c "\d v_gateways" | grep provider_uuid
```

Kolom ini tidak otomatis terisi. Mapping gateway ke provider dilakukan setelah master provider dibuat, lihat [Mapping Gateway ke Provider](#mapping-gateway-ke-provider).

### 6. Verifikasi Instalasi

1. Login sebagai superadmin.
2. Pastikan menu **Reports > Billing** muncul.
3. Buka halaman Billing. Dashboard harus tampil tanpa error.
4. Cek tabel lewat psql:

```bash
sudo -u postgres psql fusionpbx -c "select count(*) from v_providers;"
sudo -u postgres psql fusionpbx -c "select count(*) from v_provider_rates;"
sudo -u postgres psql fusionpbx -c "select count(*) from v_cdr_rated;"
```

Jika halaman blank atau 500, lihat [Troubleshooting](#troubleshooting).

## Konfigurasi Awal

Urutan pengisian data yang benar:

```text
Tipe Panggilan  ->  Provider  ->  Tarif  ->  Mapping Gateway  ->  Rating
```

### Tipe Panggilan

Menu: **Reports > Billing > Call Types**.

Field:

| Field | Keterangan |
|---|---|
| `call_type_name` | Nama tipe, contoh `Nasional`, `Internasional`, `SMS` |
| `call_type_description` | Deskripsi opsional |
| `call_type_enabled` | `true` / `false` |

Tipe panggilan hanya bersifat pengelompokan untuk laporan. Tipe ini tidak memengaruhi pencocokan prefix.

### Provider

Menu: **Reports > Billing > Providers**.

Field:

| Field | Keterangan |
|---|---|
| `provider_name` | Nama provider, harus unik per domain karena dipakai saat import tarif |
| `provider_description` | Deskripsi opsional |
| `provider_enabled` | `true` / `false` |

Provider mewakili carrier / terminating partner. Satu provider biasanya berpasangan dengan satu gateway outbound.

### Tarif (Rates)

Menu: **Reports > Billing > Rates > Add**.

| Field | Keterangan |
|---|---|
| `provider_uuid` | Provider pemilik tarif (wajib) |
| `call_type_uuid` | Tipe panggilan (opsional) |
| `rate_prefix` | Prefix tujuan, contoh `62812`, `021`, `1415` (wajib) |
| `rate_name` | Nama tarif, contoh `Indonesia Mobile` |
| `rate_cost` | Harga beli per menit dalam IDR (wajib) |
| `rate_sale_cost` | Harga jual per menit dalam IDR (opsional) |
| `rate_setup_fee` | Biaya sambungan sekali per panggilan (IDR) |
| `rate_increment` | Pembulatan detik: `1`, `6`, `10`, `30`, `60` |
| `rate_currency` | Kode mata uang, default `IDR` |
| `rate_enabled` | `true` / `false` |

Aturan pencocokan:

- Tarif dicocokkan dengan `destination_number LIKE '<prefix>%'`.
- Jika beberapa prefix cocok, **prefix terpanjang yang dipakai**.
- Jika gateway berhasil dipetakan ke provider, hanya tarif milik provider tersebut yang dipertimbangkan.
- Jika gateway tidak terpetakan, aplikasi memakai tarif dari provider mana pun dengan prefix terpanjang.

Contoh: panggilan ke `628123456789` akan cocok dengan prefix `62812` (lebih spesifik) sebelum `62` atau `628`.

### Mapping Gateway ke Provider

Ambil daftar gateway dan provider:

```bash
sudo -u postgres psql fusionpbx -c "select gateway_uuid, domain_uuid, gateway, provider_uuid from v_gateways order by gateway;"
sudo -u postgres psql fusionpbx -c "select provider_uuid, domain_uuid, provider_name from v_providers order by provider_name;"
```

Update berdasarkan `gateway_uuid` (paling aman):

```bash
sudo -u postgres psql fusionpbx -c "update v_gateways set provider_uuid = '<PROVIDER_UUID>' where gateway_uuid = '<GATEWAY_UUID>';"
```

Atau berdasarkan nama gateway dan nama provider dalam domain yang sama:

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

Nama gateway diambil dari `last_arg` CDR dengan pola `sofia/gateway/<nama-gateway>`. Pastikan nama di `v_gateways.gateway` sama persis dengan nama gateway yang dipakai dialplan.

### Permission dan Group

Permission default dari `app_config.php`:

| Permission | Group default |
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

Artinya: admin hanya bisa melihat dashboard, laporan, dan invoice. Untuk mengelola provider/tarif, gunakan superadmin atau tambahkan permission ke group lain lewat **Advanced > Group Manager**.

Setelah mengubah group atau permission, **logout lalu login kembali**, dan jika perlu jalankan **Status > SIP Status > Flush Cache**.

## Import dan Export CSV

Setiap halaman master (Providers, Rates, Call Types) punya tombol **CSV** (export) dan **Import CSV**.

Aturan umum import:

- Baris pertama **wajib header**. Import selalu mulai dari baris kedua.
- Simpan file sebagai **UTF-8**.
- Delimiter yang didukung: koma `,`, pipe `|`, titik koma `;`, atau tab.
- Nama field di header otomatis dipetakan jika sama dengan nama field; jika tidak, petakan manual di layar preview.
- Import berjalan per domain yang sedang aktif di session.

### Import Tipe Panggilan

```csv
call_type_name,call_type_description,call_type_enabled
Nasional,Panggilan nasional,true
Internasional,Panggilan internasional,true
```

### Import Provider

```csv
provider_name,provider_description,provider_enabled
TELKOM,PT Telkom Indonesia,true
XL AXIATA,PT XL Axiata Tbk,true
```

### Import Tarif

```csv
provider_name,call_type_name,rate_prefix,rate_name,rate_cost,rate_setup_fee,rate_increment,rate_currency,rate_enabled
TELKOM,Nasional,021,Jakarta,900,0,60,IDR,true
TELKOM,Nasional,0813,Indonesia Mobile,900,0,6,IDR,true
XL AXIATA,Nasional,0817,XL Mobile,850,0,6,IDR,true
```

Catatan penting:

- `provider_name` dan `call_type_name` harus **sama persis** dengan data yang sudah ada.
- `rate_cost` wajib dan harus numerik.
- Import tarif **belum mendukung kolom `rate_sale_cost`**. Setelah import, isi harga jual lewat halaman edit tarif, atau update via SQL jika diperlukan.
- Jika provider tidak ditemukan, tarif tetap diimpor dengan `provider_uuid` kosong dan bisa ikut cocok untuk gateway yang belum dipetakan.
- Urutan import: **Tipe Panggilan -> Provider -> Tarif**.

Export tarif menghasilkan kolom yang sama seperti contoh di atas, sehingga bisa dipakai sebagai template.

## Rating CDR

Rating adalah proses memindahkan CDR outbound dari `v_xml_cdr` ke `v_cdr_rated` beserta hasil perhitungan biaya.

### Rating Manual dari UI

1. Buka **Reports > Billing > Reports**.
2. Pilih tanggal mulai dan tanggal akhir.
3. Pilih domain (superadmin) atau caller ID jika perlu.
4. Klik **Rate CDRs**.

Tombol ini memproses CDR outbound yang belum ada di `v_cdr_rated` sesuai filter tanggal dan domain.

### Rating Otomatis dengan Cron

Script CLI: `/var/www/fusionpbx/app/billing/billing_cron.php`.

Jalankan manual untuk uji coba:

```bash
sudo -u www-data php /var/www/fusionpbx/app/billing/billing_cron.php
```

Backfill periode tertentu:

```bash
sudo -u www-data php /var/www/fusionpbx/app/billing/billing_cron.php \
  --start=2026-01-01 \
  --end=2026-01-31
```

Domain tertentu:

```bash
sudo -u www-data php /var/www/fusionpbx/app/billing/billing_cron.php \
  --domain=<DOMAIN_UUID>
```

> Gunakan format `--start=YYYY-MM-DD`, `--end=YYYY-MM-DD`, dan `--domain=UUID` (tanda sama dengan). Tanpa argumen, script memproses CDR dari awal bulan berjalan sampai hari ini.

Contoh cron setiap 15 menit:

```bash
sudo mkdir -p /var/log/fusionpbx
sudo touch /var/log/fusionpbx/billing_cron.log
sudo chown www-data:www-data /var/log/fusionpbx/billing_cron.log
```

Buat file `/etc/cron.d/billing-fusionpbx`:

```cron
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
*/15 * * * * www-data flock -n /tmp/billing_cron.lock /usr/bin/php /var/www/fusionpbx/app/billing/billing_cron.php >> /var/log/fusionpbx/billing_cron.log 2>&1
```

`flock -n` mencegah dua proses rating berjalan bersamaan. Jika `flock` tidak tersedia, hapus bagian tersebut.

Cek log:

```bash
sudo tail -f /var/log/fusionpbx/billing_cron.log
```

Contoh output:

```text
[2026-01-31 10:15:01] Rating CDRs from 2026-01-01 to 2026-01-31
[2026-01-31 10:15:01] Found 128 unrated CDRs
[2026-01-31 10:15:03] Rated 128 CDRs successfully.
```

### Logika Perhitungan

CDR yang diproses harus memenuhi:

- `direction = 'outbound'`
- `billsec > 0`
- `hangup_cause` bukan `ORIGINATOR_CANCEL`, `CALL_REJECTED`, `NO_ANSWER`, atau `UNALLOCATED_NUMBER`
- belum ada di `v_cdr_rated`

Rumus:

```text
billable_seconds = ceil(billsec / rate_increment) * rate_increment
total_cost       = (rate_cost / 60) * billable_seconds + rate_setup_fee
sale_cost        = (rate_sale_cost / 60) * billable_seconds + rate_setup_fee   (jika rate_sale_cost > 0)
profit           = sale_cost - total_cost                                       (jika sale_cost > 0)
```

Contoh 1 - increment 60 detik:

```text
billsec          = 65 detik
rate_increment   = 60
billable_seconds = ceil(65 / 60) * 60 = 120 detik
rate_cost        = Rp 900/menit
setup_fee        = Rp 0
total_cost       = (900 / 60) * 120 + 0 = Rp 1.800

rate_sale_cost   = Rp 1.200/menit
sale_cost        = (1200 / 60) * 120 + 0 = Rp 2.400
profit           = 2.400 - 1.800 = Rp 600
```

Contoh 2 - increment 6 detik:

```text
billsec          = 65 detik
rate_increment   = 6
billable_seconds = ceil(65 / 6) * 6 = 66 detik
total_cost       = (900 / 60) * 66 = Rp 990
```

Jika **tidak ada tarif yang cocok**, aplikasi tetap menulis baris ke `v_cdr_rated` dengan `total_cost = 0`. Tujuannya agar CDR tersebut tidak diproses berulang kali. Karena itu, setelah menambah tarif baru, CDR lama yang sudah terlanjur tercatat nol harus dihapus dulu dari `v_cdr_rated` sebelum di-rating ulang.

## Laporan dan Invoice

### Billing Report

Menu: **Reports > Billing > Reports**.

Fitur:

- Filter tanggal mulai/akhir, domain, caller ID, dan jumlah baris per halaman.
- Menampilkan tanggal, caller, tujuan, provider, tipe panggilan, nama tarif, durasi, billable seconds, rate, cost, sale, dan profit.
- Tombol **Rate CDRs** untuk memproses CDR yang belum di-rating.
- Tombol hapus untuk menghapus baris rating terpilih (permission `billing_rates_delete`).
- Tombol menuju Invoice dengan filter tanggal/domain/caller yang sama.

### Invoice

Menu: **Reports > Billing > Invoice**.

Fitur:

- Filter tanggal, status `invoiced`, provider, domain, dan caller ID.
- Default hanya menampilkan CDR yang **belum** di-invoice (`invoiced = false`).
- Export **CSV** dan **PDF** sesuai filter.
- Centang baris lalu klik **Mark Invoiced** untuk menandai sudah ditagihkan.
- Total tagihan ditampilkan di bagian bawah.

Catatan:

- Invoice memakai nilai `total_cost` (biaya), bukan `rate_sale_cost`. Jika Anda menjual ke pelanggan dengan harga jual, gunakan kolom **Sale** dan **Profit** di Billing Report.
- Export PDF membutuhkan TCPDF di `/var/www/fusionpbx/resources/tcpdf/tcpdf.php`.
- Filter `invoiced = true` dipakai untuk melihat riwayat yang sudah ditandai.

## Checklist Deploy

- [ ] Backup database dan folder `app` selesai.
- [ ] Kode ada di `/var/www/fusionpbx/app/billing`.
- [ ] Owner `www-data:www-data`, permission direktori `755`, file `644`.
- [ ] `php -l` semua file lolos.
- [ ] Schema upgrade berhasil; 4 tabel terbentuk.
- [ ] Kolom `v_gateways.provider_uuid` sudah dibuat dan di-index.
- [ ] Menu **Reports > Billing** muncul setelah logout/login.
- [ ] Permission group sudah sesuai.
- [ ] Tipe panggilan, provider, dan tarif sudah diisi.
- [ ] Gateway sudah dipetakan ke provider.
- [ ] Cron berjalan dan log terisi.
- [ ] Satu panggilan uji berhasil di-rating dengan biaya benar.
- [ ] Invoice bisa tampil, export CSV, dan export PDF.
- [ ] Akses web sudah HTTPS dan dibatasi.

## Troubleshooting

### Halaman `/app/billing/billing.php` 404

- Pastikan folder benar-benar bernama `billing` di `/var/www/fusionpbx/app/`.
- Pastikan file `billing.php` ada di dalamnya.
- Cek konfigurasi Nginx/Apache dan `root` web server.
- Cek permission file dan owner.

### "access denied"

- Permission belum terdaftar. Jalankan **Permission Defaults** atau `upgrade.php --permissions`.
- Group user belum punya permission terkait.
- Session belum diperbarui. Logout lalu login kembali.

### Halaman blank atau HTTP 500

```bash
sudo tail -n 100 /var/log/nginx/error.log
sudo tail -n 100 /var/log/php*-fpm.log
```

Cek juga:

```bash
cd /var/www/fusionpbx/app/billing
for f in *.php; do php -l "$f"; done
```

Pastikan ekstensi `pdo_pgsql` dan `mbstring` aktif.

### Menu Billing tidak muncul

- Jalankan **Menu Defaults** (atau tambah menu manual di **Advanced > Menu Manager**).
- Pastikan parent menu `Reports` ada.
- Pastikan group user termasuk `admin` atau `superadmin`.
- Di **Advanced > Menu Manager**, pastikan menu tidak berstatus *protected*.
- Logout lalu login kembali.

### Cron gagal: `column "provider_uuid" does not exist`

Kolom `v_gateways.provider_uuid` belum dibuat. Jalankan SQL pada [langkah 5](#5-tambah-kolom-provider_uuid-di-v_gateways).

### CDR tidak kunjung ter-rating

Periksa satu per satu:

1. CDR benar-benar ada dan `direction = 'outbound'`, `billsec > 0`:

   ```bash
   sudo -u postgres psql fusionpbx -c "select xml_cdr_uuid, destination_number, billsec, hangup_cause from v_xml_cdr where direction = 'outbound' order by start_stamp desc limit 10;"
   ```

2. `hangup_cause` bukan salah satu yang dikecualikan.
3. CDR belum ada di `v_cdr_rated`:

   ```bash
   sudo -u postgres psql fusionpbx -c "select count(*) from v_xml_cdr c where c.direction = 'outbound' and c.billsec > 0 and not exists (select 1 from v_cdr_rated r where r.xml_cdr_uuid = c.xml_cdr_uuid);"
   ```

4. Ada tarif enabled dengan prefix yang cocok.
5. Tanggal CDR masuk rentang cron (default awal bulan sampai hari ini).
6. Timezone PHP dan database konsisten. Cek:

   ```bash
   php -r "echo date_default_timezone_get(), PHP_EOL;"
   sudo -u postgres psql fusionpbx -c "show timezone;"
   ```

### Biaya selalu Rp 0

- Tidak ada tarif yang cocok, sehingga aplikasi menulis baris nol.
- Prefix tarif tidak sesuai nomor tujuan.
- Tarif berstatus `disabled`.
- CDR sudah pernah di-rating nol; hapus baris terkait dari `v_cdr_rated` lalu rating ulang.

### Profit selalu Rp 0

- `rate_sale_cost` belum diisi. Ingat, import CSV tarif belum mendukung kolom ini.
- Isi harga jual lewat halaman edit tarif, lalu rating ulang CDR terkait.

### Export PDF error

- Pastikan `/var/www/fusionpbx/resources/tcpdf/tcpdf.php` ada.
- Pastikan ekstensi PHP yang dibutuhkan TCPDF aktif (umumnya `gd`, `mbstring`).
- Cek log PHP untuk detail error.

### Tarif salah provider terpakai

- Pastikan `v_gateways.provider_uuid` terisi untuk gateway tersebut.
- Pastikan nama gateway di `v_gateways` sama dengan yang muncul di `last_arg` CDR.
- Jika `provider_uuid` kosong, aplikasi memakai tarif provider mana pun dengan prefix terpanjang.

## Backup, Upgrade, dan Uninstall

### Backup Rutin

Backup tabel billing dan folder aplikasi:

```bash
sudo -u postgres pg_dump fusionpbx \
  -t v_providers -t v_call_types -t v_provider_rates -t v_cdr_rated \
  > /root/billing-$(date +%F).sql

sudo tar czf /root/billing-app-$(date +%F).tar.gz /var/www/fusionpbx/app/billing
```

### Upgrade Aplikasi

```bash
cd /var/www/fusionpbx/app/billing
sudo -u www-data git pull
sudo chown -R www-data:www-data /var/www/fusionpbx/app/billing
sudo -u www-data php /var/www/fusionpbx/core/upgrade/upgrade.php --schema
sudo -u www-data php /var/www/fusionpbx/core/upgrade/upgrade.php --permissions
```

Logout lalu login kembali setelah upgrade.

### Uninstall

Hapus aplikasi dari FusionPBX:

```bash
# Hapus folder aplikasi
sudo rm -rf /var/www/fusionpbx/app/billing

# Hapus menu Billing lewat Advanced > Menu Manager
```

Jika ingin menghapus data juga (**permanen, backup dulu**):

```bash
sudo -u postgres psql fusionpbx <<'SQL'
DROP TABLE IF EXISTS v_cdr_rated;
DROP TABLE IF EXISTS v_provider_rates;
DROP TABLE IF EXISTS v_call_types;
DROP TABLE IF EXISTS v_providers;
ALTER TABLE v_gateways DROP COLUMN IF EXISTS provider_uuid;
SQL
```

Hapus juga permission `billing_*`, `provider_*`, dan `call_type_*` dari Group Manager jika tidak dipakai lagi.

## Keamanan

- Jalankan FusionPBX di belakang HTTPS.
- Batasi akses halaman admin dan `/app/billing/` hanya dari IP/VPN kantor jika memungkinkan.
- Gunakan akun superadmin hanya untuk konfigurasi; admin harian cukup memakai group `admin`.
- Jangan mengekspos `billing_cron.php` lewat web; script ini untuk CLI.
- Lindungi file backup yang berisi data tarif dan CDR.
- Review log cron dan log web server secara berkala.

## Struktur File

| File | Fungsi |
|---|---|
| `app_config.php` | Definisi aplikasi, permission, dan schema database |
| `app_menu.php` | Menu FusionPBX (di bawah Reports) |
| `app_languages.php` | Terjemahan label (English/Indonesia) |
| `billing.php` | Dashboard ringkasan |
| `billing_providers.php` | Daftar provider, export CSV, hapus |
| `billing_provider_edit.php` | Tambah/edit provider |
| `billing_providers_import.php` | Import provider dari CSV |
| `billing_call_types.php` | Daftar tipe panggilan |
| `billing_call_type_edit.php` | Tambah/edit tipe panggilan |
| `billing_call_types_import.php` | Import tipe panggilan |
| `billing_rates.php` | Daftar tarif, export CSV |
| `billing_rate_edit.php` | Tambah/edit tarif |
| `billing_rates_import.php` | Import tarif dari CSV |
| `billing_rate_delete.php` | Hapus tarif |
| `billing_report.php` | Rating manual dan laporan rinci |
| `billing_invoice.php` | Invoice, export CSV/PDF, mark invoiced |
| `billing_cron.php` | Rating otomatis lewat CLI/cron |

## Lisensi

`app_config.php` mendeklarasikan lisensi **Mozilla Public License 1.1**. Repository ini belum menyertakan file `LICENSE`; konfirmasi ke pemilik repository sebelum melakukan redistribusi.

---

Dibuat untuk komunitas FusionPBX. Pull request dan perbaikan dokumentasi dipersilakan.
