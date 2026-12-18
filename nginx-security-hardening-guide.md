# Nginx Security Hardening Implementation Guide for Linux (Ubuntu 22.04 LTS / Debian 12)

**Use Case:** A public web server (`example.com`) running **Ubuntu 22.04 LTS** or **Debian 12 (Bookworm)** and directly exposed to the internet.

---

## Configuration File List (Absolute Paths)

| No. | Absolute Path on Server | Purpose |
|---|---|---|
| 1 | `/etc/ssh/sshd_config.d/00-hardening.conf` | SSH access hardening (disable root login and password authentication) |
| 2 | `/etc/apt/apt.conf.d/20auto-upgrades` | Automatic security package update schedule |
| 3 | `/etc/apt/apt.conf.d/50unattended-upgrades` | Package origin policy for unattended upgrades |
| 4 | `/etc/nginx/snippets/security-headers.conf` | Standard HTTP security headers |
| 5 | `/etc/nginx/nginx.conf` | Global Nginx configuration, rate/connection limits, buffer protection, and WAF |
| 6 | `/etc/nginx/sites-available/public-web.conf` | Public virtual host, HTTP-to-HTTPS redirect, and per-location protections |
| 7 | `/etc/nginx/modsec/modsecurity.conf` | ModSecurity v3 core configuration (`SecRuleEngine On`) |
| 8 | `/etc/nginx/modsec/main.conf` | ModSecurity and OWASP CRS include-order entry point |
| 9 | `/etc/nginx/modsec/exclusions-before.conf` | False-positive exclusions before CRS (phase 1/runtime) |
| 10 | `/etc/nginx/modsec/exclusions-after.conf` | False-positive exclusions after CRS (`SecRuleRemoveById`) |
| 11 | `/etc/logrotate.d/modsecurity` | ModSecurity audit log rotation |
| 12 | `/etc/fail2ban/filter.d/nginx-limit-req.conf` | Fail2ban filter for Nginx `limit_req` violations |
| 13 | `/etc/fail2ban/filter.d/nginx-http-auth.conf` | Fail2ban filter for HTTP Basic Auth brute-force attempts |
| 14 | `/etc/fail2ban/filter.d/nginx-badbots.conf` | Fail2ban filter for scanners and bad bots in the access log |
| 15 | `/etc/fail2ban/filter.d/nginx-noscript.conf` | Fail2ban filter for scans targeting dangerous scripts (`403`/`404`) |
| 16 | `/etc/fail2ban/jail.local` | Fail2ban jail configuration and IP allowlist |

---

## 1. Prerequisites and Basic OS Hardening

### 1.1 Update the System and Create a Non-Root User

```bash
# Update package indexes and perform a full upgrade
sudo apt update && sudo apt full-upgrade -y && sudo apt autoremove -y

# Create a non-root admin user and add it to the sudo group
sudo adduser --gecos "" secadmin
sudo usermod -aG sudo secadmin

# Prepare the SSH directory for secadmin (copy authorized_keys before disabling root/password login)
sudo mkdir -p /home/secadmin/.ssh
sudo cp /root/.ssh/authorized_keys /home/secadmin/.ssh/authorized_keys
sudo chown -R secadmin:secadmin /home/secadmin/.ssh
sudo chmod 700 /home/secadmin/.ssh
sudo chmod 600 /home/secadmin/.ssh/authorized_keys
```

> **Important:** Before applying `00-hardening.conf`, test SSH login as `secadmin` with the SSH key in a separate terminal session to avoid locking yourself out of the server.

### 1.2 SSH Hardening

File: `/etc/ssh/sshd_config.d/00-hardening.conf`

```ini
# /etc/ssh/sshd_config.d/00-hardening.conf
# The 00- prefix gives this file precedence over 50-cloud-init.conf (OpenSSH uses the first matching value)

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

**Directive explanations:**
- `PermitRootLogin no`: Disallows direct SSH login as `root`.
- `PasswordAuthentication no` & `PubkeyAuthentication yes`: Requires cryptographic key-based authentication (SSH keys).
- `KbdInteractiveAuthentication no`: Disables interactive authentication fallback (replacing `ChallengeResponseAuthentication`, which is deprecated in modern OpenSSH).
- `MaxAuthTries 3` & `LoginGraceTime 30`: Limits login attempts and the idle handshake duration.
- `AllowUsers secadmin`: Restricts SSH access to the specified user.

Apply and verify the SSH configuration:

```bash
sudo sshd -t
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|allowusers'
sudo systemctl reload ssh
```

### 1.3 Firewall Configuration (UFW / iptables Alternative)

**Option A — UFW (Recommended on Ubuntu 22.04 / Debian 12):**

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

**Option B — iptables (if you are not using UFW):**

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

### 1.4 Enable Unattended Upgrades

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
    // For Debian 12 (Bookworm), uncomment the following lines:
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

Verify with a dry run:

```bash
sudo unattended-upgrade --dry-run --debug
```

---

## 2. Basic Nginx Hardening / 3. DDoS Protection and Rate Limiting

Install Nginx and prepare a TLS certificate (Let's Encrypt or self-signed for lab testing):

```bash
sudo apt install -y nginx

# (Optional - For local lab testing only, before installing Let's Encrypt Certbot)
sudo mkdir -p /etc/letsencrypt/live/example.com
sudo openssl req -x509 -nodes -days 30 -newkey rsa:2048 \
  -keyout /etc/letsencrypt/live/example.com/privkey.pem \
  -out /etc/letsencrypt/live/example.com/fullchain.pem \
  -subj "/CN=example.com"
```

> **Implementation Order Note:** Nginx will recognize the `modsecurity on;` and `modsecurity_rules_file ...` directives in `/etc/nginx/nginx.conf` only after completing Section 4 (ModSecurity installation). If you run `nginx -t` before Section 4, comment out those two `modsecurity` lines first, then uncomment them in Section 4.

### 2.1 Snippet Security Headers

File: `/etc/nginx/snippets/security-headers.conf`

```nginx
# /etc/nginx/snippets/security-headers.conf
# Include this in the server block and in each location block that uses add_header
# so security headers are not overridden by Nginx's add_header inheritance behavior.

add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; object-src 'none'; frame-ancestors 'self'; base-uri 'self'; form-action 'self';" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=(), payment=()" always;
```

**Directive explanations:**
- `X-Frame-Options "SAMEORIGIN"`: Prevents *clickjacking* through `<iframe>` elements from external domains.
- `X-Content-Type-Options "nosniff"`: Prevents browsers from guessing MIME types (*MIME sniffing*).
- `Referrer-Policy "strict-origin-when-cross-origin"`: Limits leakage of sensitive URLs/paths in the `Referer` header.
- `Content-Security-Policy`: Restricts scripts, styles, fonts, objects, and forms to the `'self'` origin.
- The `always` parameter: Ensures headers are sent even with 4xx/5xx responses.

### 2.2 Global Nginx Configuration (`http` Block, Rate Limits, Buffer Protection)

File: `/etc/nginx/nginx.conf`

```nginx
# /etc/nginx/nginx.conf
user www-data;
worker_processes auto;
pid /run/nginx.pid;
error_log /var/log/nginx/error.log warn;

# Load all enabled dynamic modules (including ngx_http_modsecurity_module)
include /etc/nginx/modules-enabled/*.conf;

events {
    worker_connections 1024;
    multi_accept on;
}

http {
    ##
    # Basic settings and performance
    ##
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    types_hash_max_size 2048;

    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    ##
    # Basic Nginx hardening
    ##
    server_tokens off;
    autoindex off;

    ##
    # Buffer overflow and Slowloris protection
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
    # Rate and connection limiting (Layer 7 DDoS protection)
    ##
    limit_req_zone $binary_remote_addr zone=req_limit_general:10m rate=10r/s;
    limit_req_zone $binary_remote_addr zone=req_limit_login:10m rate=5r/m;
    limit_conn_zone $binary_remote_addr zone=conn_limit_per_ip:10m;

    limit_req_status 429;
    limit_conn_status 429;
    limit_req_log_level error;

    ##
    # ModSecurity WAF (enable after completing Section 4)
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

**Key directive explanations:**
- `server_tokens off`: Hides the Nginx version in the `Server` header and default error pages.
- `autoindex off`: Disables *directory listings* when no index file is present.
- `client_body_buffer_size 16k`, `client_header_buffer_size 1k`, `large_client_header_buffers 4 4k`: Limits buffer memory allocation to help prevent *buffer exhaustion* attacks and oversized headers (16 KB total header limit; suitable for normal cookies/JWTs while rejecting oversized payloads).
- `client_max_body_size 10M`: Limits the maximum request payload/upload size.
- `client_body_timeout 10s`, `client_header_timeout 10s`, `send_timeout 10s`, `reset_timedout_connection on`: Closes slow connections (*Slowloris* / *Slow HTTP POST*) and quickly frees sockets.
- `limit_req_zone` (`10m` ~ 160,000 IPs): Limits general requests to `10r/s` and login endpoint requests to `5r/m`, based on binary IP addresses (`$binary_remote_addr`).
- `limit_conn_zone`: Limits the number of simultaneous connections per IP.
- `limit_req_status 429` & `limit_req_log_level error`: Returns HTTP `429 Too Many Requests` and logs violations to `error.log` so Fail2ban can detect them.

### 2.3 Public Virtual Host (`server` and `location` Blocks)

File: `/etc/nginx/sites-available/public-web.conf`

```nginx
# /etc/nginx/sites-available/public-web.conf

# Redirect all HTTP traffic to HTTPS (except Let's Encrypt ACME challenges)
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

# Hardened public HTTPS server
server {
    listen 443 ssl http2 default_server;
    listen [::]:443 ssl http2 default_server;
    server_name example.com www.example.com;

    root /var/www/html;
    index index.html index.htm;

    ##
    # SSL/TLS configuration
    ##
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:10m;
    ssl_session_tickets off;

    ##
    # Basic hardening and connection limits
    ##
    server_tokens off;
    autoindex off;
    client_max_body_size 10M;
    limit_conn conn_limit_per_ip 20;

    # Reject HTTP methods other than GET, HEAD, and POST
    if ($request_method !~ ^(GET|HEAD|POST)$) {
        return 405;
    }

    ##
    # Security headers and HSTS (HSTS only in the HTTPS block)
    ##
    include /etc/nginx/snippets/security-headers.conf;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    ##
    # Block access to hidden and sensitive files (.env, .git, .htaccess, backups)
    # Place this earlier so it is evaluated before other location regexes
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
    # Include security headers and HSTS again because add_header in a location overrides the parent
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
    # Sensitive locations (login/auth) with strict rate limiting
    ##
    location ~ ^/(login|admin|api/auth) {
        limit_req zone=req_limit_login burst=5 nodelay;
        limit_conn conn_limit_per_ip 5;

        # Example: enable Basic Auth for the admin area if required:
        # auth_basic "Restricted Area";
        # auth_basic_user_file /etc/nginx/.htpasswd;

        try_files $uri $uri/ =404;
    }

    ##
    # Main location with general rate limiting
    ##
    location / {
        limit_req zone=req_limit_general burst=20 nodelay;
        try_files $uri $uri/ =404;
    }
}
```

Enable the virtual host and remove the `default` site:

```bash
sudo ln -sf /etc/nginx/sites-available/public-web.conf /etc/nginx/sites-enabled/public-web.conf
sudo rm -f /etc/nginx/sites-enabled/default
```

---

## 4. ModSecurity v3 + OWASP CRS

### 4.1 Install `libmodsecurity3` and the Nginx ModSecurity Module

**On Debian 12 (Bookworm):** The module package is available directly from the official repositories:

```bash
sudo apt update
sudo apt install -y libmodsecurity3 libnginx-mod-http-modsecurity git
```

**On Ubuntu 22.04 LTS (Jammy):** `libnginx-mod-http-modsecurity` is not available in Jammy's default repositories, so compile the Nginx connector as a dynamic module (`--with-compat`) to match the installed Nginx binary:

```bash
sudo apt update
sudo apt install -y git build-essential curl libmodsecurity3 libmodsecurity-dev \
  libpcre3-dev libpcre2-dev zlib1g-dev libssl-dev

# Get the currently running Nginx version (for example: 1.18.0)
NGINX_VER=$(nginx -v 2>&1 | sed -n 's/.*nginx\/\([0-9.]*\).*/\1/p')
echo "Active Nginx version: ${NGINX_VER}"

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

# Register the module so it is loaded automatically by nginx.conf
echo 'load_module modules/ngx_http_modsecurity_module.so;' | \
  sudo tee /etc/nginx/modules-enabled/50-mod-http-modsecurity.conf
```

> **Note:** Ensure `/usr/share/nginx/modules` or `/etc/nginx/modules` points to `/usr/lib/nginx/modules` (the Debian/Ubuntu standard). Check with `ls -l /etc/nginx/modules /usr/lib/nginx/modules/ngx_http_modsecurity_module.so`.

### 4.2 Install the OWASP Core Rule Set (CRS) and Configure ModSecurity

```bash
sudo mkdir -p /etc/nginx/modsec
sudo curl -fsSL https://raw.githubusercontent.com/owasp-modsecurity/ModSecurity/v3/master/unicode.mapping \
  -o /etc/nginx/modsec/unicode.mapping

# Download the latest OWASP CRS v4
sudo git clone --depth 1 https://github.com/coreruleset/coreruleset.git /etc/nginx/modsec/coreruleset
sudo cp /etc/nginx/modsec/coreruleset/crs-setup.conf.example /etc/nginx/modsec/coreruleset/crs-setup.conf

# Prepare the audit log file so the Nginx worker (www-data) can write to it
sudo touch /var/log/nginx/modsec_audit.log
sudo chown www-data:adm /var/log/nginx/modsec_audit.log
sudo chmod 640 /var/log/nginx/modsec_audit.log
```

File: `/etc/nginx/modsec/modsecurity.conf`

```apache
# /etc/nginx/modsec/modsecurity.conf
# ModSecurity v3 (libmodsecurity3) core configuration for Nginx

# Enable blocking mode (not DetectionOnly)
SecRuleEngine On

# Inspect the request body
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

# Inspect the response body
SecResponseBodyAccess On
SecResponseBodyMimeType text/plain text/html text/xml
SecResponseBodyLimit 524288
SecResponseBodyLimitAction ProcessPartial

# Temporary and data directories
SecTmpDir /tmp/
SecDataDir /tmp/

# Audit logging (RelevantOnly logs 5xx and 4xx statuses, excluding 404)
SecAuditEngine RelevantOnly
SecAuditLogRelevantStatus "^(?:5|4(?!04))"
SecAuditLogParts ABIJDEFHZ
SecAuditLogType Serial
SecAuditLog /var/log/nginx/modsec_audit.log

# Parsing and Unicode settings
SecArgumentSeparator &
SecCookieFormat 0
SecUnicodeMapFile /etc/nginx/modsec/unicode.mapping 20127
SecStatusEngine Off
```

File: `/etc/nginx/modsec/main.conf`

```apache
# /etc/nginx/modsec/main.conf
# Include order is critical:
# 1. ModSecurity core configuration
# 2. OWASP CRS global setup (variables & thresholds)
# 3. Exclusions before CRS execution
# 4. All OWASP CRS rules
# 5. Exclusions after CRS is loaded

Include /etc/nginx/modsec/modsecurity.conf
Include /etc/nginx/modsec/coreruleset/crs-setup.conf
Include /etc/nginx/modsec/exclusions-before.conf
Include /etc/nginx/modsec/coreruleset/rules/*.conf
Include /etc/nginx/modsec/exclusions-after.conf
```

File: `/etc/nginx/modsec/exclusions-before.conf`

```apache
# /etc/nginx/modsec/exclusions-before.conf
# Exclusion rules (runtime exclusions) evaluated before the OWASP CRS rules.
# Use a unique rule ID (>= 100000) to avoid conflicts with CRS.

# Example: Disable SQLi rule 942100 only for the 'bio' parameter at the /api/profile endpoint
# SecRule REQUEST_URI "@beginsWith /api/profile" \
#     "id:100100,phase:1,pass,nolog,ctl:ruleRemoveTargetById=942100;ARGS:bio"
```

File: `/etc/nginx/modsec/exclusions-after.conf`

```apache
# /etc/nginx/modsec/exclusions-after.conf
# Exclusion rules (startup exclusions) applied after all OWASP CRS rules are loaded.
# Suitable for SecRuleRemoveById / SecRuleUpdateTargetById.

# Example: Remove rule 920350 (Host header is a numeric IP address) if needed
# SecRuleRemoveById 920350

# Example: Globally exclude the 'content' parameter from XSS rule 941100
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

### 4.3 Read Audit Logs and Handle False Positives

1. **Review recent blocking events in the Nginx audit and error logs:**

```bash
# Check the ModSecurity blocking summary in the Nginx error.log
sudo grep "ModSecurity:" /var/log/nginx/error.log | tail -n 20

# Check full transaction details in modsec_audit.log (A=Header, B=Request, H=Trailer/Rule ID)
sudo tail -n 80 /var/log/nginx/modsec_audit.log

# Extract the Rule IDs that trigger blocks most often
sudo grep -oP '\[id "\K[0-9]+' /var/log/nginx/error.log | sort | uniq -c | sort -rn
```

2. **Handle false positives safely:**
   - **Avoid** setting `SecRuleEngine Off` globally.
   - Identify the **Rule ID** (for example, `942100`), **URI** (for example, `/api/profile`), and **parameter** (for example, `ARGS:bio`) from section `H` of the log (`Message: Warning... [id "942100"] [data "Matched Data: ... found within ARGS:bio"]`).
   - Add a narrowly scoped exclusion to `/etc/nginx/modsec/exclusions-before.conf` (per URI/parameter via `ctl:ruleRemoveTargetById`) or `/etc/nginx/modsec/exclusions-after.conf` (`SecRuleUpdateTargetById`), then test with `sudo nginx -t && sudo systemctl reload nginx`.

---

## 5. Fail2ban Integration

Install Fail2ban (include `python3-systemd` so the `systemd` backend works without errors on Debian 12 / Ubuntu 22.04):

```bash
sudo apt install -y fail2ban python3-systemd
```

### 5.1 Nginx Jail Filters

File: `/etc/fail2ban/filter.d/nginx-limit-req.conf`

```ini
# /etc/fail2ban/filter.d/nginx-limit-req.conf
# Fail2ban filter to block IPs that trigger limit_req entries in the Nginx error log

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
# Fail2ban filter for HTTP Basic Auth failures and SSL fallback abuse in the Nginx error log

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
# Fail2ban filter to detect scanners, scrapers, and bad bots in the Nginx access log
# Supports both 'combined' and 'main_ext' log formats.

[Definition]
badbotscustom = Nikto|sqlmap|Nmap Scripting Engine|masscan|ZmEu|Morfeus|Jorgee|DirBuster|gobuster|ffuf|wfuzz|wpscan|acunetix|netsparker|nuclei|EmailCollector|WebEMailExtrac
badbots = Atomic_Email_Hunter|atSpider|autoemailspider|DataCha0s|EmailSiphon|EmailSpider|EmailWolf|ExtractorPro|libwww-perl|MVAClient|Nsauditor|WebVulnCrawl|HTTrack|MJ12bot|AhrefsBot|SemrushBot|DotBot

# Note: Do not include curl/Wget or generic Mozilla/5.0 user agents, to avoid blocking health checks and legitimate clients.
failregex = ^<HOST> - \S+ (?:\[\] )?"(?:GET|POST|HEAD|OPTIONS|PUT|DELETE|PATCH) [^"]* HTTP/\S+" \d{3} \d+ "[^"]*" "[^"]*(?:%(badbots)s|%(badbotscustom)s)[^"]*"

ignoreregex =

datepattern = ^[^\[]*\[({DATE})
              {^LN-BEG}
```

File: `/etc/fail2ban/filter.d/nginx-noscript.conf`

```ini
# /etc/fail2ban/filter.d/nginx-noscript.conf
# Fail2ban filter to block IPs scanning for dangerous or nonexistent scripts
# (.php, .asp, .aspx, .jsp, .cgi, .pl, .py, .sh, .exe, /cgi-bin/) that return status 403/404 in the Nginx access log.

[Definition]
script = /\S*(?:cgi-bin/\S*|\.(?:php[0-9]?|phtml|asp|aspx|jsp|cgi|pl|py|sh|exe)(?:\?\S*)?)

failregex = ^<HOST> - \S+ (?:\[\] )?"(?:GET|POST|HEAD) <script> HTTP/\S+" (?:403|404) \d+

ignoreregex =

datepattern = ^[^\[]*\[({DATE})
              {^LN-BEG}
```

### 5.2 Configure `jail.local` and the IP Allowlist

File: `/etc/fail2ban/jail.local`

```ini
# /etc/fail2ban/jail.local
# Fail2ban configuration override (do not edit jail.conf directly)

[DEFAULT]
# Allowlist loopback IPs, private management networks, and your office/admin public IPs
ignoreip = 127.0.0.1/8 ::1 10.0.0.0/8 192.168.1.0/24

bantime  = 1h
findtime = 10m
maxretry = 5

# Use the systemd backend for SSH and auto/pyinotify for Nginx logs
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

Enable and start the Fail2ban service:

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client reload

# Check the IP allowlist for a specific jail
sudo fail2ban-client get nginx-limit-req ignoreip

# Add an IP to the allowlist dynamically (or permanently via ignoreip in jail.local)
sudo fail2ban-client set nginx-limit-req addignoreip 203.0.113.10

# Manually unban an IP if it was banned by mistake
sudo fail2ban-client set nginx-limit-req unbanip 203.0.113.50
```

---

## 6. Verification and Testing

### 6.1 Validate the Nginx Configuration and Restart

```bash
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl status nginx --no-pager
```

### 6.2 Check Security Headers and HTTP Methods

```bash
# Check security headers and confirm the Nginx version is hidden (only "Server: nginx" should appear)
curl -Ik https://example.com

# Test disallowed HTTP methods (should return HTTP 405 Method Not Allowed)
curl -ik -X TRACE https://example.com
curl -ik -X DELETE https://example.com

# Test access to a hidden file (should return HTTP 404)
curl -Ik https://example.com/.env
```

### 6.3 Test the ModSecurity WAF (Lightweight Attack Simulation)

```bash
# Simulate a simple SQL injection (should be blocked with HTTP 403)
curl -ik "https://example.com/?id=1%20OR%201=1"

# Simulate simple XSS (should be blocked with HTTP 403)
curl -ik "https://example.com/?q=<script>alert(1)</script>"

# Monitor the ModSecurity audit log
sudo tail -n 30 /var/log/nginx/modsec_audit.log
```

### 6.4 Simulate a Flood (`ab` / `curl`) and a Basic Scan (`nikto`)

> **Warning:** Run these tests only against your own server, from a test IP not listed in `ignoreip` (or prepare alternative console access so the admin IP is not blocked).

```bash
# Install ApacheBench (ab) and Nikto on the test machine
sudo apt install -y apache2-utils nikto

# 1. Simulate an HTTP flood to trigger limit_req (429) and the nginx-limit-req jail
ab -n 150 -c 20 https://example.com/

# Or use a curl loop
for i in $(seq 1 40); do
  curl -sk -o /dev/null -w "%{http_code}\n" https://example.com/
done

# 2. Run a basic Nikto scan (may trigger ModSecurity, nginx-badbots, and nginx-noscript)
nikto -h https://example.com -Tuning 123b -maxtime 30s
```

### 6.5 Verify Fail2ban Status and UFW Ban Rules

```bash
# Check the list of active jails
sudo fail2ban-client status

# Check details for each Nginx jail
sudo fail2ban-client status nginx-limit-req
sudo fail2ban-client status nginx-badbots
sudo fail2ban-client status nginx-http-auth
sudo fail2ban-client status nginx-noscript

# Check the block rules Fail2ban added to UFW
sudo ufw status numbered

# Test filter regexes against actual logs
sudo fail2ban-regex /var/log/nginx/error.log /etc/fail2ban/filter.d/nginx-limit-req.conf
sudo fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-badbots.conf
sudo fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-noscript.conf
```

---

## 7. Final Verification Checklist

- [ ] The system is up to date (`apt full-upgrade`), and the non-root user `secadmin` is active with `sudo` access and an SSH key.
- [ ] `PermitRootLogin no` and `PasswordAuthentication no` are verified with `sshd -T`.
- [ ] UFW is active with a default-deny incoming policy; only ports `22`, `80`, and `443` are open.
- [ ] `unattended-upgrades` is active and passes the `unattended-upgrade --dry-run` test.
- [ ] `curl -Ik https://example.com` shows only `Server: nginx` (without a version number) and includes the `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Content-Security-Policy`, and `Strict-Transport-Security` headers.
- [ ] HTTP methods other than `GET`, `HEAD`, and `POST` return `405`; hidden files (`.env`, `.git`) return `404`; and `autoindex` is disabled.
- [ ] A request flood via `ab` / `curl` triggers a `429 Too Many Requests` response and is recorded in `/var/log/nginx/error.log`.
- [ ] `ModSecurity` (`SecRuleEngine On`) is active with OWASP CRS; the test payloads `?id=1 OR 1=1` and `<script>alert(1)</script>` are blocked (`403`) and recorded in `/var/log/nginx/modsec_audit.log`.
- [ ] All four Fail2ban jails (`nginx-limit-req`, `nginx-http-auth`, `nginx-badbots`, `nginx-noscript`) and `sshd` are active according to `fail2ban-client status`.
- [ ] Management/office IPs are listed in `ignoreip` in `/etc/fail2ban/jail.local`.
