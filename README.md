# Nginx Security Hardening

![Linux](https://img.shields.io/badge/Linux-OS-FCC624?logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420?logo=ubuntu&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-12-A81D33?logo=debian&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Web%20Server-009639?logo=nginx&logoColor=white)
![ModSecurity](https://img.shields.io/badge/ModSecurity-WAF-555555)
![OWASP CRS](https://img.shields.io/badge/OWASP-CRS-000000?logo=owasp&logoColor=white)
![Fail2ban](https://img.shields.io/badge/Fail2ban-Intrusion%20Prevention-CC0000)
![UFW](https://img.shields.io/badge/UFW-Firewall-0078D4)
![Let's Encrypt](https://img.shields.io/badge/Let's%20Encrypt-TLS-003A70?logo=letsencrypt&logoColor=white)

Guides and configuration examples for hardening public web servers running
**Ubuntu 22.04 LTS** or **Debian 12**. This project combines Linux and SSH
hardening, Nginx configuration, ModSecurity with the OWASP Core Rule Set (CRS),
Fail2ban, and automatic security updates.

> **Important:** Files in `configs/` are configuration examples, not
> universally safe drop-in configurations. Adjust the domain, certificates,
> SSH users, trusted networks, application rules, and server requirements.
> Test in a staging environment and ensure you have console access before
> changing SSH or firewall settings.

## Technology Stack and Functions

| Technology | Function in this project |
| --- | --- |
| Linux | The server operating system. The guide focuses on Linux tools and service configuration. |
| Ubuntu 22.04 / Debian 12 | Supported operating-system versions. Package names and ModSecurity module installation steps may differ by distribution. |
| Nginx | Accepts HTTP/HTTPS traffic and serves or proxies the site. The sample config adds TLS settings, security headers, request and connection limits, and restrictions on selected paths and methods. |
| ModSecurity | A web application firewall (WAF) module for Nginx. It inspects web requests against configured rules and can log or block matching requests. |
| OWASP CRS | A community-maintained set of generic ModSecurity rules that detects common web attack patterns. Rules may need careful tuning for the application. |
| Fail2ban | Monitors Nginx and SSH logs. When configured thresholds are reached, it can temporarily ban the source IP using the configured firewall action. |
| UFW | A host firewall interface used in the guide to allow required inbound ports and deny other unsolicited traffic. |
| Let's Encrypt | A certificate authority that can provide TLS certificates so the site can use HTTPS. The sample virtual host expects certificate files to exist at the configured paths. |

The badges above are visual labels for the technologies and supported platforms;
they do not indicate that services have been installed or that the configuration
has been tested on your server. Badge images are served by Shields.io and
require an internet connection to load.

## Getting Started

1. Read the [complete implementation guide](nginx-security-hardening-guide.md).
   It includes commands, complete configuration files, installation details,
   ModSecurity exclusion examples, and a final checklist.
2. Review the relevant files in [`configs/`](configs/).
3. Prepare a test server running Ubuntu 22.04 or Debian 12, sudo access, a
   domain pointing to the server, and an SSH key for an administrative user.
4. Adapt the configuration to your environment before applying it.
5. Validate the configuration, enable the services, and follow the checklist
   below.

## Purpose and How It Works

This repository is a **hardening guide and set of configuration examples**. It
helps administrators reduce common risks on a public Nginx server. It is not a
web application, installer, or one-command deployment tool; the administrator
must review and apply the examples to their own server.

The main components serve different purposes:

- **Linux and SSH hardening** reduce unnecessary access and keep the system
  receiving security updates.
- **UFW** restricts inbound network access to the ports the server needs.
- **Nginx** serves or proxies web traffic, enforces HTTPS and security headers,
  limits request rates/connections, and blocks selected sensitive paths.
- **ModSecurity + OWASP CRS** inspect web requests and block traffic that
  matches configured attack rules.
- **Fail2ban** watches service logs and temporarily bans IPs that repeatedly
  trigger configured filters.
- **Log rotation** controls the size and retention of ModSecurity audit logs.

Together, these measures add layers of protection; none of them alone
guarantees that a server is secure.

```text
Client
  │
  ├─ UFW: allow only required service ports
  ├─ Nginx: TLS, security headers, connection/request limits, and URL rules
  ├─ ModSecurity + OWASP CRS: inspect application requests
  └─ Fail2ban: read logs and block repeat offenders

Operating system: hardened SSH + automatic security updates
```

Nginx rate limiting helps manage traffic spikes at the application layer, but
**it is not a replacement for network-level DDoS mitigation or protection from
your hosting provider/CDN**. Review audit logs and WAF rules to prevent false
positives from disrupting legitimate users.

## Project Structure

| File/location | Purpose |
| --- | --- |
| [`nginx-security-hardening-guide.md`](nginx-security-hardening-guide.md) | Step-by-step guide covering prerequisites, installation, configuration, testing, and the final checklist. |
| [`configs/etc/nginx/nginx.conf`](configs/etc/nginx/nginx.conf) | Global Nginx configuration, buffers/timeouts, rate/connection zones, logging, and ModSecurity loading. |
| [`configs/etc/nginx/sites-available/public-web.conf`](configs/etc/nginx/sites-available/public-web.conf) | Example HTTP/HTTPS virtual host, HTTPS redirect, TLS, locations, request limits, and sensitive-file blocking. |
| [`configs/etc/nginx/snippets/security-headers.conf`](configs/etc/nginx/snippets/security-headers.conf) | HTTP security headers, including CSP and Permissions-Policy. |
| [`configs/etc/nginx/modsec/modsecurity.conf`](configs/etc/nginx/modsec/modsecurity.conf) | ModSecurity core settings, body inspection, and audit logging. |
| [`configs/etc/nginx/modsec/main.conf`](configs/etc/nginx/modsec/main.conf) | Include order for core settings, CRS, and exclusions. |
| [`configs/etc/nginx/modsec/exclusions-before.conf`](configs/etc/nginx/modsec/exclusions-before.conf) | Example location for runtime exclusions before CRS rules run. |
| [`configs/etc/nginx/modsec/exclusions-after.conf`](configs/etc/nginx/modsec/exclusions-after.conf) | Example location for rule exclusions after CRS is loaded. |
| [`configs/etc/fail2ban/jail.local`](configs/etc/fail2ban/jail.local) | SSH and Nginx jails, retry thresholds, ban durations, and example allowlist. |
| [`configs/etc/fail2ban/filter.d/nginx-limit-req.conf`](configs/etc/fail2ban/filter.d/nginx-limit-req.conf) | Nginx log filter for rate-limit violations. |
| [`configs/etc/fail2ban/filter.d/nginx-http-auth.conf`](configs/etc/fail2ban/filter.d/nginx-http-auth.conf) | Filter for Basic Auth failures and certain SSL handshake failures. |
| [`configs/etc/fail2ban/filter.d/nginx-badbots.conf`](configs/etc/fail2ban/filter.d/nginx-badbots.conf) | Filter for known scanner/bot user agents. |
| [`configs/etc/fail2ban/filter.d/nginx-noscript.conf`](configs/etc/fail2ban/filter.d/nginx-noscript.conf) | Filter for scans targeting unavailable scripts or suspicious paths. |
| [`configs/etc/ssh/sshd_config.d/00-hardening.conf`](configs/etc/ssh/sshd_config.d/00-hardening.conf) | Example SSH login restrictions, key authentication, and allowed users. |
| [`configs/etc/apt/apt.conf.d/20auto-upgrades`](configs/etc/apt/apt.conf.d/20auto-upgrades) | Schedule for package-list updates and unattended upgrades. |
| [`configs/etc/apt/apt.conf.d/50unattended-upgrades`](configs/etc/apt/apt.conf.d/50unattended-upgrades) | Update origins and unattended-upgrades policy. |
| [`configs/etc/logrotate.d/modsecurity`](configs/etc/logrotate.d/modsecurity) | ModSecurity audit log rotation and retention. |

The `configs/etc/` directory mirrors the target paths under `/etc/` on the
server. For example, `configs/etc/nginx/nginx.conf` is an example for
`/etc/nginx/nginx.conf`.

## How to Use This Repository

Use the repository as a reference while configuring a server you own or are
authorized to administer:

1. **Choose a supported system:** use Ubuntu 22.04 LTS or Debian 12 and make
   sure you have sudo access, a working SSH key, and a recovery-console option.
2. **Read the full guide:** start with
   [nginx-security-hardening-guide.md](nginx-security-hardening-guide.md).
   It contains the detailed installation commands and configuration examples
   for each stage.
3. **Review the matching samples:** use the file list in
   [Project Structure](#project-structure) to find the relevant files under
   `configs/etc/`. These are examples to review, not files that take effect
   automatically.
4. **Customize before applying:** update the domain, TLS certificate paths,
   SSH account, firewall ports, Fail2ban allowlist, and any application-specific
   rules. Back up the current server configuration.
5. **Apply one layer at a time:** begin with administrative access and the
   firewall, then configure Nginx/TLS, ModSecurity/CRS, Fail2ban, and automatic
   updates. Test each layer before moving on.
6. **Validate and monitor:** run the checks below, inspect service and audit
   logs, and tune narrowly scoped WAF exclusions if legitimate requests are
   blocked.

Do not copy the entire `configs/etc/` directory over `/etc/` blindly. Some
examples depend on packages, modules, certificates, paths, or settings that
must be prepared first. The detailed guide explains those prerequisites.

## Deployment Overview

Follow the complete guide for detailed commands. The sequence below helps
reduce the risk of losing access:

1. **Prepare administrative access.** Update the system, create a non-root
   user, install an SSH key, and test that user's login in a separate SSH
   session.
2. **Configure the firewall carefully.** Allow the correct SSH port and ports
   80/443 before enabling the deny policy. Do not lock out your active SSH
   session.
3. **Install services.** Install Nginx, UFW, Fail2ban, `unattended-upgrades`,
   and ModSecurity dependencies for your distribution. The complete guide
   covers installing the Nginx module and OWASP CRS.
4. **Adapt and apply the configuration.** Replace `example.com` with your
   domain, set `AllowUsers` to the correct SSH user, review the Fail2ban
   allowlist, and ensure the TLS certificate paths exist. Back up system
   configuration before copying or changing files.
5. **Set up HTTPS.** Obtain a valid certificate before enabling the HTTPS
   virtual host. The example uses Let's Encrypt certificates.
6. **Validate before reloading:**

   ```bash
   sudo sshd -t
   sudo nginx -t
   sudo fail2ban-client -t
   ```

7. **Enable services** after validation succeeds:

   ```bash
   sudo systemctl reload ssh
   sudo systemctl enable --now nginx
   sudo systemctl enable --now fail2ban
   ```

   Make SSH changes from a safe session and keep the existing session open
   until a new login succeeds. Adjust the SSH unit name if your distribution
   uses `sshd` instead of `ssh`.

## Basic Verification

Run tests only against servers you own or are authorized to administer.
Replace the example domain with your domain:

```bash
# HTTPS response and headers
curl -sSI https://example.com

# Disallowed methods should be rejected
curl -i -X TRACE https://example.com

# Configuration and service status
sudo nginx -t
sudo systemctl status nginx --no-pager
sudo fail2ban-client status

# Nginx and ModSecurity logs
sudo tail -n 50 /var/log/nginx/error.log
sudo tail -n 50 /var/log/nginx/modsec_audit.log
```

Expected results include a valid HTTPS response, headers matching your
configuration, a `405` response for disallowed methods, and active Fail2ban
jails. Status codes may differ if your application or local configuration adds
other rules. For WAF, rate-limit, filter, and UFW testing, follow the procedures
and safety warnings in the complete guide.

## Security Notes and Limitations

- Do not copy the SSH configuration until you have confirmed the key is
  available and the user in `AllowUsers` is correct. A misconfiguration can
  lock you out.
- The virtual host uses `example.com`; update the certificate and `server_name`
  before reloading Nginx.
- The example Fail2ban `ignoreip` includes private networks. Replace these with
  your actual administrative networks; do not allowlist untrusted networks.
- ModSecurity is configured to block requests. Start in staging, review the
  audit log, and add narrowly scoped rule/parameter exclusions if false
  positives occur.
- HSTS with `includeSubDomains` is appropriate only when all subdomains are
  ready to use HTTPS.
- This configuration is not a complete security audit and does not guarantee
  that a system is vulnerability-free. Regularly review upstream changes,
  system patches, logs, and application requirements.
- This repository does not declare a project license. Confirm that the
  licensing terms of third-party dependencies meet your needs.

## Contributing

Contributions are welcome, especially improvements to configuration accuracy,
Ubuntu/Debian compatibility, documentation, and verification steps.

1. Fork the repository and create a branch for your changes.
2. Describe the issue or goal. For behavior changes, explain the rationale and
   security/operational impact.
3. Preserve the stated platform support, use clear placeholders, and do not
   include credentials, sensitive IP addresses, or real server data.
4. Test configuration syntax in an appropriate test environment:

   ```bash
   sudo nginx -t
   sudo sshd -t
   sudo fail2ban-client -t
   ```

   Run only checks relevant to the files you changed. If service dependencies
   are unavailable, note the testing limitation in your pull request.
5. Submit a pull request with a summary of the changes, tested distribution and
   version, test results, and any known compatibility risks.

## References

- [Project implementation guide](nginx-security-hardening-guide.md)
- [Nginx documentation](https://nginx.org/en/docs/)
- [OWASP ModSecurity Core Rule Set](https://coreruleset.org/)
- [ModSecurity documentation](https://github.com/owasp-modsecurity/ModSecurity)
- [Fail2ban documentation](https://www.fail2ban.org/)
