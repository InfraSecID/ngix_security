# Panduan Implementasi Nginx Security Hardening di Linux (Ubuntu 22.04 LTS / Debian 12)

**Studi Kasus:** Server Web Publik (`example.com`) di atas **Ubuntu 22.04 LTS** atau **Debian 12 (Bookworm)** yang terekspos langsung ke internet.

---

## Daftar File Konfigurasi (Path Absolut)

| No | Path Absolut di Server | Fungsi |
|---|---|---|
| 1 | `/etc/ssh/sshd_config.d/00-hardening.conf` | Hardening akses SSH (nonaktifkan root login & password auth) |
| 2 | `/etc/apt/apt.conf.d/20auto-upgrades` | Jadwal pembaruan otomatis paket keamanan |
| 3 | `/etc/apt/apt.conf.d/50unattended-upgrades` | Kebijakan origin paket untuk unattended-upgrades |
| 4 | `/etc/nginx/snippets/security-headers.conf` | Header keamanan HTTP standar |
| 5 | `/etc/nginx/nginx.conf` | Konfigurasi global Nginx, rate/conn limit, buffer protection, & WAF |
| 6 | `/etc/nginx/sites-available/public-web.conf` | Virtual host publik HTTP->HTTPS redirect & proteksi per-lokasi |
| 7 | `/etc/nginx/modsec/modsecurity.conf` | Konfigurasi inti ModSecurity v3 (`SecRuleEngine On`) |
| 8 | `/etc/nginx/modsec/main.conf` | Entry point urutan pemuatan ModSecurity & OWASP CRS |
| 9 | `/etc/nginx/modsec/exclusions-before.conf` | Pengecualian false positive sebelum CRS (phase 1/runtime) |
| 10 | `/etc/nginx/modsec/exclusions-after.conf` | Pengecualian false positive setelah CRS (`SecRuleRemoveById`) |
| 11 | `/etc/logrotate.d/modsecurity` | Rotasi log audit ModSecurity |
| 12 | `/etc/fail2ban/filter.d/nginx-limit-req.conf` | Filter Fail2ban untuk pelanggaran `limit_req` Nginx |
| 13 | `/etc/fail2ban/filter.d/nginx-http-auth.conf` | Filter Fail2ban untuk brute-force HTTP Basic Auth |
| 14 | `/etc/fail2ban/filter.d/nginx-badbots.conf` | Filter Fail2ban untuk scanner & bad bots di access log |
| 15 | `/etc/fail2ban/filter.d/nginx-noscript.conf` | Filter Fail2ban untuk scanning skrip berbahaya (`403`/`404`) |
| 16 | `/etc/fail2ban/jail.local` | Konfigurasi jail & whitelist IP Fail2ban |

---

## 1. Prasyarat & Hardening OS Dasar

### 1.1 Update Sistem & Buat User Non-Root

```bash
# Update indeks paket dan lakukan upgrade penuh
sudo apt update && sudo apt full-upgrade -y && sudo apt autoremove -y

# Buat user admin non-root dan masukkan ke grup sudo
sudo adduser --gecos "" secadmin
sudo usermod -aG sudo secadmin

# Siapkan direktori SSH untuk secadmin (salin authorized_keys sebelum menonaktifkan login root/password)
sudo mkdir -p /home/secadmin/.ssh
sudo cp /root/.ssh/authorized_keys /home/secadmin/.ssh/authorized_keys
sudo chown -R secadmin:secadmin /home/secadmin/.ssh
sudo chmod 700 /home/secadmin/.ssh
sudo chmod 600 /home/secadmin/.ssh/authorized_keys
```

> **Penting:** Pastikan Anda sudah menguji login SSH memakai user `secadmin` dan SSH key pada sesi terminal terpisah sebelum menerapkan konfigurasi `00-hardening.conf` agar tidak terkunci dari server.

### 1.2 Hardening SSH

File: `/etc/ssh/sshd_config.d/00-hardening.conf`

```ini
# /etc/ssh/sshd_config.d/00-hardening.conf
# Diberi awalan 00- agar diprioritaskan sebelum 50-cloud-init.conf (first-match-wins di OpenSSH)

PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
KbdInteractiveAuthentication no
X11Forwarding no
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
AllowUsers secadmin
```

**Penjelasan direktif:**
- `PermitRootLogin no`: Melarang login langsung sebagai `root` via SSH.
- `PasswordAuthentication no` & `PubkeyAuthentication yes`: Memaksa autentikasi berbasis kunci kriptografi (SSH key).
- `KbdInteractiveAuthentication no`: Menutup fallback autentikasi interaktif (menggantikan `ChallengeResponseAuthentication` yang usang di OpenSSH modern).
- `MaxAuthTries 3` & `LoginGraceTime 30`: Membatasi percobaan login dan waktu idle handshake.
- `AllowUsers secadmin`: Membatasi akses SSH hanya untuk user tertentu.

Terapkan dan verifikasi SSH:

```bash
sudo sshd -t
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|allowusers'
sudo systemctl reload ssh
```

### 1.3 Konfigurasi Firewall (UFW / Alternatif iptables)

**Opsi A — UFW (Direkomendasikan di Ubuntu 22.04 / Debian 12):**

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 22/tcp comment 'SSH rate-limited'
sudo ufw allow 80/tcp comment 'HTTP public'
sudo ufw allow 443/tcp comment 'HTTPS public'
sudo ufw --force enable
sudo ufw status verbose
```

**Opsi B — iptables (Jika tidak memakai UFW):**

```bash
sudo apt install -y iptables iptables-persistent
sudo iptables -F
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -m conntrack --ctstate NEW -j ACCEPT
sudo netfilter-persistent save
```

### 1.4 Aktifkan Unattended Upgrades

```bash
sudo apt install -y unattended-upgrades apt-listchanges
```

File: `/etc/apt/apt.conf.d/20auto-upgrades`

```text
// /etc/apt/apt.conf.d/20auto-upgrades
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Download-Upgradeable-Packages "1";
APT::Periodic::AutocleanInterval "7";
APT::Periodic::Unattended-Upgrade "1";
```

File: `/etc/apt/apt.conf.d/50unattended-upgrades`

```text
// /etc/apt/apt.conf.d/50unattended-upgrades
Unattended-Upgrade::Allowed-Origins {
    // Ubuntu 22.04 LTS:
    "${distro_id}:${distro_codename}";
    "${distro_id}:${distro_codename}-security";
    // Untuk Debian 12 (Bookworm), aktifkan baris berikut:
    // "origin=Debian,codename=${distro_codename},label=Debian";
    // "origin=Debian,codename=${distro_codename}-security,label=Debian-Security";
};

Unattended-Upgrade::Package-Blacklist {
};

Unattended-Upgrade::DevRelease "auto";
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
Unattended-Upgrade::Remove-New-Unused-Dependencies "true";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "false";
Unattended-Upgrade::Automatic-Reboot-Time "03:00";
```

Verifikasi dry-run:

```bash
sudo unattended-upgrade --dry-run --debug
```

---

## 2. Hardening Nginx Dasar & 3. Proteksi DDoS / Rate Limiting

Instalasi Nginx & persiapan sertifikat TLS (Let's Encrypt atau self-signed untuk pengujian lab):

```bash
sudo apt install -y nginx

# (Opsional - Hanya untuk pengujian lab lokal sebelum memasang Certbot Let's Encrypt)
sudo mkdir -p /etc/letsencrypt/live/example.com
sudo openssl req -x509 -nodes -days 30 -newkey rsa:2048 \
  -keyout /etc/letsencrypt/live/example.com/privkey.pem \
  -out /etc/letsencrypt/live/example.com/fullchain.pem \
  -subj "/CN=example.com"
```

> **Catatan Urutan Implementasi:** Direktif `modsecurity on;` dan `modsecurity_rules_file ...` pada `/etc/nginx/nginx.conf` baru akan dikenali Nginx setelah Bagian 4 (instalasi ModSecurity) selesai. Jika Anda menjalankan `nginx -t` sebelum Bagian 4, beri komentar (`#`) terlebih dahulu pada dua baris `modsecurity` tersebut lalu aktifkan kembali pada Bagian 4.

### 2.1 Snippet Security Headers

File: `/etc/nginx/snippets/security-headers.conf`

```nginx
# /etc/nginx/snippets/security-headers.conf
# Disertakan di blok server dan juga di setiap blok location yang memakai add_header
# agar header keamanan tidak tertimpa oleh perilaku inheritance add_header di Nginx.

add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; object-src 'none'; frame-ancestors 'self'; base-uri 'self'; form-action 'self';" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=(), payment=()" always;
```

**Penjelasan direktif:**
- `X-Frame-Options "SAMEORIGIN"`: Mencegah serangan *clickjacking* melalui `<iframe>` dari domain eksternal.
- `X-Content-Type-Options "nosniff"`: Mencegah browser menebak MIME type (*MIME-sniffing*).
- `Referrer-Policy "strict-origin-when-cross-origin"`: Membatasi kebocoran URL/path sensitif di header `Referer`.
- `Content-Security-Policy`: Membatasi sumber skrip, gaya, font, objek, dan form hanya dari origin `'self'`.
- Parameter `always`: Memastikan header tetap dikirim meskipun respons berstatus 4xx/5xx.

### 2.2 Konfigurasi Global Nginx (`http` Block, Rate Limit, Buffer Protection)

File: `/etc/nginx/nginx.conf`

```nginx
# /etc/nginx/nginx.conf
user www-data;
worker_processes auto;
pid /run/nginx.pid;
error_log /var/log/nginx/error.log warn;

# Memuat seluruh modul dinamis yang aktif (termasuk ngx_http_modsecurity_module)
include /etc/nginx/modules-enabled/*.conf;

events {
    worker_connections 1024;
    multi_accept on;
}

http {
    ##
    # Pengaturan Dasar & Performa
    ##
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    types_hash_max_size 2048;

    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    ##
    # Hardening Dasar Nginx
    ##
    server_tokens off;
    autoindex off;

    ##
    # Perlindungan Buffer Overflow & Slowloris
    ##
    client_body_buffer_size 16k;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 4k;
    client_max_body_size 10M;

    client_body_timeout 10s;
    client_header_timeout 10s;
    keepalive_timeout 15s;
    send_timeout 10s;
    reset_timedout_connection on;

    ##
    # Rate Limiting & Connection Limiting (Proteksi DDoS L7)
    ##
    limit_req_zone $binary_remote_addr zone=req_limit_general:10m rate=10r/s;
    limit_req_zone $binary_remote_addr zone=req_limit_login:10m rate=5r/m;
    limit_conn_zone $binary_remote_addr zone=conn_limit_per_ip:10m;

    limit_req_status 429;
    limit_conn_status 429;
    limit_req_log_level error;

    ##
    # ModSecurity WAF (Aktifkan setelah Bagian 4 selesai)
    ##
    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsec/main.conf;

    ##
    # Logging
    ##
    log_format main_ext '$remote_addr - $remote_user [$time_local] "$request" '
                        '$status $body_bytes_sent "$http_referer" '
                        '"$http_user_agent" "$http_x_forwarded_for" '
                        'rt=$request_time';

    access_log /var/log/nginx/access.log main_ext;

    ##
    # Gzip
    ##
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 5;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    ##
    # Virtual Hosts
    ##
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

**Penjelasan direktif kunci:**
- `server_tokens off`: Menyembunyikan versi Nginx pada header `Server` dan halaman error bawaan.
- `autoindex off`: Menonaktifkan *directory listing* jika tidak ada file indeks.
- `client_body_buffer_size 16k`, `client_header_buffer_size 1k`, `large_client_header_buffers 4 4k`: Membatasi alokasi memori buffer untuk mencegah serangan *buffer exhaustion* dan header raksasa (batas total header 16 KB, aman untuk cookie/JWT normal namun menolak payload berlebih).
- `client_max_body_size 10M`: Membatasi ukuran maksimal payload/upload request.
- `client_body_timeout 10s`, `client_header_timeout 10s`, `send_timeout 10s`, `reset_timedout_connection on`: Memutus koneksi lambat (*Slowloris* / *Slow HTTP POST*) dan membebaskan soket secara cepat.
- `limit_req_zone` (`10m` ~ 160.000 IP): Membatasi laju request umum `10r/s` dan endpoint login `5r/m` berbasis IP biner (`$binary_remote_addr`).
- `limit_conn_zone`: Membatasi jumlah koneksi simultan per IP.
- `limit_req_status 429` & `limit_req_log_level error`: Mengembalikan kode HTTP `429 Too Many Requests` dan mencatat pelanggaran ke `error.log` agar dapat ditangkap Fail2ban.

### 2.3 Virtual Host Publik (`server` & `location` Block)

File: `/etc/nginx/sites-available/public-web.conf`

```nginx
# /etc/nginx/sites-available/public-web.conf

# Redirect seluruh trafik HTTP ke HTTPS (kecuali ACME challenge Let's Encrypt)
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name example.com www.example.com;

    server_tokens off;
    autoindex off;

    location ^~ /.well-known/acme-challenge/ {
        root /var/www/html;
        allow all;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# Server HTTPS Publik Terhardening
server {
    listen 443 ssl http2 default_server;
    listen [::]:443 ssl http2 default_server;
    server_name example.com www.example.com;

    root /var/www/html;
    index index.html index.htm;

    ##
    # Konfigurasi SSL/TLS
    ##
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:10m;
    ssl_session_tickets off;

    ##
    # Hardening Dasar & Batas Koneksi
    ##
    server_tokens off;
    autoindex off;
    client_max_body_size 10M;
    limit_conn conn_limit_per_ip 20;

    # Tolak metode HTTP selain GET, HEAD, POST
    if ($request_method !~ ^(GET|HEAD|POST)$) {
        return 405;
    }

    ##
    # Security Headers & HSTS (HSTS hanya pada blok HTTPS)
    ##
    include /etc/nginx/snippets/security-headers.conf;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    ##
    # Blokir Akses File Tersembunyi & File Sensitif (.env, .git, .htaccess, backup)
    # Diletakkan lebih awal agar dievaluasi sebelum regex lokasi lain
    ##
    location ~ /\.(?!well-known).* {
        access_log off;
        log_not_found off;
        return 404;
    }

    location ~* \.(bak|conf|dist|fla|inc|ini|log|psd|sh|sql|swp)$ {
        return 404;
    }

    ##
    # Caching Aset Statis
    # Wajib include ulang security-headers + HSTS karena add_header di location menimpa parent
    ##
    location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg|woff2)$ {
        limit_req zone=req_limit_general burst=40 nodelay;
        add_header Cache-Control "public, max-age=2592000, no-transform";
        include /etc/nginx/snippets/security-headers.conf;
        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
        access_log off;
        try_files $uri =404;
    }

    ##
    # Lokasi Sensitif (Login / Auth) dengan Rate Limiting Ketat
    ##
    location ~ ^/(login|admin|api/auth) {
        limit_req zone=req_limit_login burst=5 nodelay;
        limit_conn conn_limit_per_ip 5;

        # Contoh jika memerlukan Basic Auth untuk area admin:
        # auth_basic "Restricted Area";
        # auth_basic_user_file /etc/nginx/.htpasswd;

        try_files $uri $uri/ =404;
    }

    ##
    # Lokasi Utama dengan Rate Limiting Umum
    ##
    location / {
        limit_req zone=req_limit_general burst=20 nodelay;
        try_files $uri $uri/ =404;
    }
}
```

Aktifkan virtual host dan hapus `default`:

```bash
sudo ln -sf /etc/nginx/sites-available/public-web.conf /etc/nginx/sites-enabled/public-web.conf
sudo rm -f /etc/nginx/sites-enabled/default
```

---

## 4. ModSecurity v3 + OWASP CRS

### 4.1 Instalasi `libmodsecurity3` & Modul Nginx ModSecurity

**Pada Debian 12 (Bookworm):** Paket modul tersedia langsung di repositori resmi:

```bash
sudo apt update
sudo apt install -y libmodsecurity3 libnginx-mod-http-modsecurity git
```

**Pada Ubuntu 22.04 LTS (Jammy):** `libnginx-mod-http-modsecurity` belum tersedia di repositori bawaan Jammy, sehingga konektor Nginx dikompilasi sebagai dynamic module (`--with-compat`) agar cocok dengan biner Nginx yang terpasang:

```bash
sudo apt update
sudo apt install -y git build-essential curl libmodsecurity3 libmodsecurity-dev \
  libpcre3-dev libpcre2-dev zlib1g-dev libssl-dev

# Ambil versi Nginx yang sedang aktif (misal: 1.18.0)
NGINX_VER=$(nginx -v 2>&1 | sed -n 's/.*nginx\/\([0-9.]*\).*/\1/p')
echo "Versi Nginx aktif: ${NGINX_VER}"

sudo mkdir -p /usr/local/src
cd /usr/local/src
sudo curl -fsSLO "https://nginx.org/download/nginx-${NGINX_VER}.tar.gz"
sudo tar -xzf "nginx-${NGINX_VER}.tar.gz"
sudo git clone --depth 1 https://github.com/SpiderLabs/ModSecurity-nginx.git /usr/local/src/ModSecurity-nginx

cd "/usr/local/src/nginx-${NGINX_VER}"
sudo ./configure --with-compat --add-dynamic-module=/usr/local/src/ModSecurity-nginx
sudo make modules
sudo mkdir -p /usr/lib/nginx/modules
sudo cp objs/ngx_http_modsecurity_module.so /usr/lib/nginx/modules/

# Daftarkan modul agar otomatis dimuat oleh nginx.conf
echo 'load_module modules/ngx_http_modsecurity_module.so;' | \
  sudo tee /etc/nginx/modules-enabled/50-mod-http-modsecurity.conf
```

> **Catatan:** Pastikan `/usr/share/nginx/modules` atau `/etc/nginx/modules` mengarah ke `/usr/lib/nginx/modules` (standar Debian/Ubuntu). Cek dengan `ls -l /etc/nginx/modules /usr/lib/nginx/modules/ngx_http_modsecurity_module.so`.

### 4.2 Pasang OWASP Core Rule Set (CRS) & Konfigurasi ModSecurity

```bash
sudo mkdir -p /etc/nginx/modsec
sudo curl -fsSL https://raw.githubusercontent.com/owasp-modsecurity/ModSecurity/v3/master/unicode.mapping \
  -o /etc/nginx/modsec/unicode.mapping

# Unduh OWASP CRS v4 terbaru
sudo git clone --depth 1 https://github.com/coreruleset/coreruleset.git /etc/nginx/modsec/coreruleset
sudo cp /etc/nginx/modsec/coreruleset/crs-setup.conf.example /etc/nginx/modsec/coreruleset/crs-setup.conf

# Siapkan file audit log agar dapat ditulis oleh worker Nginx (www-data)
sudo touch /var/log/nginx/modsec_audit.log
sudo chown www-data:adm /var/log/nginx/modsec_audit.log
sudo chmod 640 /var/log/nginx/modsec_audit.log
```

File: `/etc/nginx/modsec/modsecurity.conf`

```apache
# /etc/nginx/modsec/modsecurity.conf
# Konfigurasi inti ModSecurity v3 (libmodsecurity3) untuk Nginx

# Aktifkan mode blokir (bukan hanya DetectionOnly)
SecRuleEngine On

# Inspeksi Request Body
SecRequestBodyAccess On

SecRule REQUEST_HEADERS:Content-Type "(?:application(?:/soap\+|/)|text/)xml" \
     "id:'200000',phase:1,t:none,t:lowercase,pass,nolog,ctl:requestBodyProcessor=XML"

SecRule REQUEST_HEADERS:Content-Type "^application/json" \
     "id:'200001',phase:1,t:none,t:lowercase,pass,nolog,ctl:requestBodyProcessor=JSON"

SecRequestBodyLimit 13107200
SecRequestBodyNoFilesLimit 131072
SecRequestBodyLimitAction Reject

SecRule REQBODY_ERROR "!@eq 0" \
     "id:'200002',phase:2,t:none,log,deny,status:400,msg:'Failed to parse request body.',logdata:'%{reqbody_error_msg}',severity:2"

SecRule MULTIPART_STRICT_ERROR "!@eq 0" \
     "id:'200003',phase:2,t:none,log,deny,status:400,msg:'Multipart request body failed strict validation.'"

SecRule MULTIPART_UNMATCHED_BOUNDARY "!@eq 0" \
     "id:'200004',phase:2,t:none,log,deny,status:400,msg:'Multipart parser detected a possible unmatched boundary.'"

SecPcreMatchLimit 100000
SecPcreMatchLimitRecursion 100000

SecRule TX:/^MSC_/ "!@streq 0" \
     "id:'200005',phase:2,t:none,deny,msg:'ModSecurity internal error flagged: %{MATCHED_VAR_NAME}'"

# Inspeksi Response Body
SecResponseBodyAccess On
SecResponseBodyMimeType text/plain text/html text/xml
SecResponseBodyLimit 524288
SecResponseBodyLimitAction ProcessPartial

# Direktori sementara & data
SecTmpDir /tmp/
SecDataDir /tmp/

# Audit Logging (RelevantOnly mencatat status 5xx dan 4xx selain 404)
SecAuditEngine RelevantOnly
SecAuditLogRelevantStatus "^(?:5|4(?!04))"
SecAuditLogParts ABIJDEFHZ
SecAuditLogType Serial
SecAuditLog /var/log/nginx/modsec_audit.log

# Pengaturan Parsing & Unicode
SecArgumentSeparator &
SecCookieFormat 0
SecUnicodeMapFile /etc/nginx/modsec/unicode.mapping 20127
SecStatusEngine Off
```

File: `/etc/nginx/modsec/main.conf`

```apache
# /etc/nginx/modsec/main.conf
# Urutan Include sangat krusial:
# 1. Konfigurasi inti ModSecurity
# 2. Setup global OWASP CRS (variabel & threshold)
# 3. Pengecualian sebelum CRS dieksekusi
# 4. Seluruh rule OWASP CRS
# 5. Pengecualian setelah CRS dimuat

Include /etc/nginx/modsec/modsecurity.conf
Include /etc/nginx/modsec/coreruleset/crs-setup.conf
Include /etc/nginx/modsec/exclusions-before.conf
Include /etc/nginx/modsec/coreruleset/rules/*.conf
Include /etc/nginx/modsec/exclusions-after.conf
```

File: `/etc/nginx/modsec/exclusions-before.conf`

```apache
# /etc/nginx/modsec/exclusions-before.conf
# Aturan pengecualian (runtime exclusion) sebelum rule OWASP CRS dievaluasi.
# Gunakan ID rule unik (>= 100000) agar tidak bentrok dengan CRS.

# Contoh: Menonaktifkan pengecekan SQLi (942100) hanya pada parameter 'bio' di endpoint /api/profile
# SecRule REQUEST_URI "@beginsWith /api/profile" \
#     "id:100100,phase:1,pass,nolog,ctl:ruleRemoveTargetById=942100;ARGS:bio"
```

File: `/etc/nginx/modsec/exclusions-after.conf`

```apache
# /etc/nginx/modsec/exclusions-after.conf
# Aturan pengecualian (startup exclusion) setelah seluruh rule OWASP CRS dimuat.
# Cocok untuk SecRuleRemoveById / SecRuleUpdateTargetById.

# Contoh: Menghapus rule 920350 (Host header is a numeric IP address) jika dibutuhkan
# SecRuleRemoveById 920350

# Contoh: Mengecualikan parameter 'content' dari rule XSS 941100 secara global
# SecRuleUpdateTargetById 941100 "!ARGS:content"
```

File: `/etc/logrotate.d/modsecurity`

```text
# /etc/logrotate.d/modsecurity
/var/log/nginx/modsec_audit.log {
    daily
    missingok
    rotate 14
    compress
    delaycompress
    notifempty
    create 0640 www-data adm
    sharedscripts
    postrotate
        [ -s /run/nginx.pid ] && kill -USR1 $(cat /run/nginx.pid) 2>/dev/null || true
    endscript
}
```

### 4.3 Membaca Log Audit & Menangani False Positive

1. **Melihat kejadian blokir terbaru di log audit & error Nginx:**

```bash
# Cek ringkasan blokir ModSecurity di error.log Nginx
sudo grep "ModSecurity:" /var/log/nginx/error.log | tail -n 20

# Cek detail transaksi lengkap di modsec_audit.log (bagian A=Header, B=Request, H=Trailer/Rule ID)
sudo tail -n 80 /var/log/nginx/modsec_audit.log

# Ekstrak Rule ID yang paling sering memicu blokir
sudo grep -oP '\[id "\K[0-9]+' /var/log/nginx/error.log | sort | uniq -c | sort -rn
```

2. **Menangani False Positive secara aman:**
   - **Hindari** mematikan `SecRuleEngine Off` secara global.
   - Identifikasi **Rule ID** (misal `942100`), **URI** (misal `/api/profile`), dan **parameter** (misal `ARGS:bio`) dari log bagian `H` (`Message: Warning... [id "942100"] [data "Matched Data: ... found within ARGS:bio"]`).
   - Tambahkan aturan pengecualian sempit di `/etc/nginx/modsec/exclusions-before.conf` (per-URI/per-parameter via `ctl:ruleRemoveTargetById`) atau `/etc/nginx/modsec/exclusions-after.conf` (`SecRuleUpdateTargetById`), lalu uji dengan `sudo nginx -t && sudo systemctl reload nginx`.

---

## 5. Integrasi Fail2ban

Instalasi Fail2ban (sertakan `python3-systemd` agar backend `systemd` pada Debian 12 / Ubuntu 22.04 berjalan tanpa error):

```bash
sudo apt install -y fail2ban python3-systemd
```

### 5.1 Filter Jail Nginx

File: `/etc/fail2ban/filter.d/nginx-limit-req.conf`

```ini
# /etc/fail2ban/filter.d/nginx-limit-req.conf
# Fail2ban filter untuk memblokir IP yang memicu limit_req pada error log Nginx

[Definition]
ngx_limit_req_zones = [^"]+

failregex = ^\s*\[[a-z]+\] \d+#\d+: \*\d+ limiting requests, excess: [\d\.]+ by zone "(?:%(ngx_limit_req_zones)s)", client: <HOST>,

ignoreregex =

datepattern = {^LN-BEG}

journalmatch = _SYSTEMD_UNIT=nginx.service + _COMM=nginx
```

File: `/etc/fail2ban/filter.d/nginx-http-auth.conf`

```ini
# /etc/fail2ban/filter.d/nginx-http-auth.conf
# Fail2ban filter untuk kegagalan autentikasi HTTP Basic Auth & SSL fallback abuse di error log Nginx

[Definition]
mode = normal

mdre-auth = ^\s*\[error\] \d+#\d+: \*\d+ user "(?:[^"]+|.*?)":? (?:password mismatch|was not found in "[^\"]*"), client: <HOST>, server: \S*, request: "\S+ \S+ HTTP/\d+\.\d+", host: "\S+"(?:, referrer: "\S+")?\s*$
mdre-fallback = ^\s*\[crit\] \d+#\d+: \*\d+ SSL_do_handshake\(\) failed \(SSL: error:\S+(?: \S+){1,3} too (?:long|short)\)[^,]*, client: <HOST>

mdre-normal = %(mdre-auth)s
mdre-aggressive = %(mdre-auth)s
                  %(mdre-fallback)s

failregex = <mdre-<mode>>

ignoreregex =

datepattern = {^LN-BEG}

journalmatch = _SYSTEMD_UNIT=nginx.service + _COMM=nginx
```

File: `/etc/fail2ban/filter.d/nginx-badbots.conf`

```ini
# /etc/fail2ban/filter.d/nginx-badbots.conf
# Fail2ban filter untuk mendeteksi scanner, scraper, dan bad bots pada access log Nginx
# Mendukung format log 'combined' maupun 'main_ext'.

[Definition]
badbotscustom = Nikto|sqlmap|Nmap Scripting Engine|masscan|ZmEu|Morfeus|Jorgee|DirBuster|gobuster|ffuf|wfuzz|wpscan|acunetix|netsparker|nuclei|EmailCollector|WebEMailExtrac
badbots = Atomic_Email_Hunter|atSpider|autoemailspider|DataCha0s|EmailSiphon|EmailSpider|EmailWolf|ExtractorPro|libwww-perl|MVAClient|Nsauditor|WebVulnCrawl|HTTrack|MJ12bot|AhrefsBot|SemrushBot|DotBot

# Catatan: Jangan sertakan curl/Wget atau Mozilla/5.0 umum agar healthcheck dan klien sah tidak terblokir.
failregex = ^<HOST> - \S+ (?:\[\] )?"(?:GET|POST|HEAD|OPTIONS|PUT|DELETE|PATCH) [^"]* HTTP/\S+" \d{3} \d+ "[^"]*" "[^"]*(?:%(badbots)s|%(badbotscustom)s)[^"]*"

ignoreregex =

datepattern = ^[^\[]*\[({DATE})
              {^LN-BEG}
```

File: `/etc/fail2ban/filter.d/nginx-noscript.conf`

```ini
# /etc/fail2ban/filter.d/nginx-noscript.conf
# Fail2ban filter untuk memblokir IP yang memindai script berbahaya/tidak ada
# (.php, .asp, .aspx, .jsp, .cgi, .pl, .py, .sh, .exe, /cgi-bin/) dengan status 403/404 di access log Nginx.

[Definition]
script = /\S*(?:cgi-bin/\S*|\.(?:php[0-9]?|phtml|asp|aspx|jsp|cgi|pl|py|sh|exe)(?:\?\S*)?)

failregex = ^<HOST> - \S+ (?:\[\] )?"(?:GET|POST|HEAD) <script> HTTP/\S+" (?:403|404) \d+

ignoreregex =

datepattern = ^[^\[]*\[({DATE})
              {^LN-BEG}
```

### 5.2 Konfigurasi `jail.local` & Whitelist IP

File: `/etc/fail2ban/jail.local`

```ini
# /etc/fail2ban/jail.local
# Override konfigurasi Fail2ban (jangan edit jail.conf secara langsung)

[DEFAULT]
# Whitelist IP loopback, jaringan privat manajemen, dan IP publik kantor/admin Anda
ignoreip = 127.0.0.1/8 ::1 10.0.0.0/8 192.168.1.0/24

bantime  = 1h
findtime = 10m
maxretry = 5

# Gunakan backend systemd untuk SSH dan auto/pyinotify untuk log Nginx
backend = auto
banaction = ufw[blocktype=deny]
banaction_allports = ufw[blocktype=deny]

[sshd]
enabled  = true
port     = ssh
filter   = sshd
backend  = systemd
maxretry = 3
findtime = 10m
bantime  = 2h

[nginx-limit-req]
enabled  = true
port     = http,https
filter   = nginx-limit-req
logpath  = /var/log/nginx/error.log
findtime = 2m
maxretry = 10
bantime  = 1h

[nginx-http-auth]
enabled  = true
port     = http,https
filter   = nginx-http-auth
logpath  = /var/log/nginx/error.log
findtime = 10m
maxretry = 5
bantime  = 1h

[nginx-badbots]
enabled  = true
port     = http,https
filter   = nginx-badbots
logpath  = /var/log/nginx/access.log
findtime = 5m
maxretry = 2
bantime  = 24h

[nginx-noscript]
enabled  = true
port     = http,https
filter   = nginx-noscript
logpath  = /var/log/nginx/access.log
findtime = 5m
maxretry = 5
bantime  = 12h
```

Aktifkan dan mulai layanan Fail2ban:

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client reload

# Cek whitelist IP pada jail tertentu
sudo fail2ban-client get nginx-limit-req ignoreip

# Menambah whitelist IP secara dinamis (atau permanen via ignoreip di jail.local)
sudo fail2ban-client set nginx-limit-req addignoreip 203.0.113.10

# Membuka blokir IP secara manual jika terjadi kesalahan ban
sudo fail2ban-client set nginx-limit-req unbanip 203.0.113.50
```

---

## 6. Verifikasi & Testing

### 6.1 Validasi Konfigurasi Nginx & Restart

```bash
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl status nginx --no-pager
```

### 6.2 Cek Security Headers & Metode HTTP

```bash
# Cek header keamanan & pastikan versi Nginx tidak muncul (hanya "Server: nginx")
curl -Ik https://example.com

# Uji metode HTTP terlarang (harus mengembalikan HTTP 405 Method Not Allowed)
curl -ik -X TRACE https://example.com
curl -ik -X DELETE https://example.com

# Uji akses file tersembunyi (harus mengembalikan HTTP 404)
curl -Ik https://example.com/.env
```

### 6.3 Uji ModSecurity WAF (Simulasi Serangan Ringan)

```bash
# Simulasi SQL Injection sederhana (harus diblokir dengan HTTP 403)
curl -ik "https://example.com/?id=1%20OR%201=1"

# Simulasi XSS sederhana (harus diblokir dengan HTTP 403)
curl -ik "https://example.com/?q=<script>alert(1)</script>"

# Pantau log audit ModSecurity
sudo tail -n 30 /var/log/nginx/modsec_audit.log
```

### 6.4 Simulasi Flood (`ab` / `curl` flood) & Scanner (`nikto` basic)

> **Peringatan:** Jalankan hanya terhadap server milik Anda sendiri dari IP pengujian yang tidak masuk `ignoreip` (atau siapkan akses konsol alternatif agar IP admin tidak ikut terblokir).

```bash
# Instalasi ApacheBench (ab) dan Nikto di mesin penguji
sudo apt install -y apache2-utils nikto

# 1. Simulasi HTTP Flood untuk memicu limit_req (429) & jail nginx-limit-req
ab -n 150 -c 20 https://example.com/

# Atau menggunakan curl loop
for i in $(seq 1 40); do
  curl -sk -o /dev/null -w "%{http_code}\n" https://example.com/
done

# 2. Simulasi pemindaian dasar dengan Nikto (memicu ModSecurity, nginx-badbots, & nginx-noscript)
nikto -h https://example.com -Tuning 123b -maxtime 30s
```

### 6.5 Verifikasi Status Fail2ban & Aturan Ban UFW

```bash
# Cek daftar jail aktif
sudo fail2ban-client status

# Cek detail masing-masing jail Nginx
sudo fail2ban-client status nginx-limit-req
sudo fail2ban-client status nginx-badbots
sudo fail2ban-client status nginx-http-auth
sudo fail2ban-client status nginx-noscript

# Cek rule blokir yang ditambahkan Fail2ban ke UFW
sudo ufw status numbered

# Uji regex filter terhadap log aktual
sudo fail2ban-regex /var/log/nginx/error.log /etc/fail2ban/filter.d/nginx-limit-req.conf
sudo fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-badbots.conf
sudo fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-noscript.conf
```

---

## 7. Checklist Verifikasi Akhir

- [ ] Sistem terbarui (`apt full-upgrade`), user non-root `secadmin` aktif dengan akses `sudo` dan SSH key.
- [ ] `PermitRootLogin no` dan `PasswordAuthentication no` terverifikasi lewat `sshd -T`.
- [ ] UFW aktif dengan kebijakan default deny incoming; hanya port `22`, `80`, dan `443` yang terbuka.
- [ ] `unattended-upgrades` aktif dan lulus pengujian `unattended-upgrade --dry-run`.
- [ ] `curl -Ik https://example.com` hanya menampilkan `Server: nginx` (tanpa nomor versi) serta memuat header `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Content-Security-Policy`, dan `Strict-Transport-Security`.
- [ ] Metode HTTP selain `GET`, `HEAD`, `POST` mengembalikan `405`, file tersembunyi (`.env`, `.git`) mengembalikan `404`, dan `autoindex` mati.
- [ ] Flood request via `ab` / `curl` memicu respons `429 Too Many Requests` dan tercatat di `/var/log/nginx/error.log`.
- [ ] `ModSecurity` (`SecRuleEngine On`) aktif dengan OWASP CRS; payload uji `?id=1 OR 1=1` dan `<script>alert(1)</script>` diblokir (`403`) dan tercatat di `/var/log/nginx/modsec_audit.log`.
- [ ] Keempat jail Fail2ban (`nginx-limit-req`, `nginx-http-auth`, `nginx-badbots`, `nginx-noscript`) beserta `sshd` berstatus aktif pada `fail2ban-client status`.
- [ ] IP manajemen/kantor sudah tercantum pada `ignoreip` di `/etc/fail2ban/jail.local`.
