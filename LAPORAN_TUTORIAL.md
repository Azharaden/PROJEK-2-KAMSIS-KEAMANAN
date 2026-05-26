
| # | Proteksi | Implementasi | File |
|---|----------|-------------|------|
| 1 | HTTPS (SSL/TLS) | Self-signed cert, TLS 1.2/1.3 | `nginx.conf` |
| 2 | Hash + Salt (bcrypt) | bcrypt 12 rounds | `server/security.py` |
| 3 | SQL Injection Prevention | Parameterized queries | `models.py` |
| 4 | Brute Force Protection | Rate limit + lockout | `app.py`, `nginx.conf` |
| 5 | XSS Prevention | Escape + sanitization + CSP | `security.py`, `nginx.conf` |
| 6 | CSRF Token | Random token, verifikasi POST | `security.py`, `app.js` |
| 7 | DoS Protection | Nginx rate limiting | `nginx.conf` |
| 8 | Security Headers | HSTS, X-Frame-Options, CSP, dll | `nginx.conf` |
| 9 | Session Security | HttpOnly, Secure, SameSite cookie | `config.py` |
| 10 | Input Validation | Regex, length checks, charset checks | `security.py`, `app.js` |
| 11 | Password Policy | Min length + complexity | `security.py` |
| 12 | Account Lockout | Lock 15 menit setelah gagal berulang | `security.py` |
| 13 | Audit LoggingBrute Force  | Log file + log database | `security.py` |

# XSS
<script>alert(1)</script>

# Uji Security Headers
curl.exe -k -I https://localhost

# Uji Register Valid
https://localhost/register.html

AzharTest#2026

# SQL Injection
admin' OR '1'='1
OR 1=1--
' OR '1'='1

# Uji CSRF
curl.exe -k -X POST https://localhost/api/register `
  -H "Content-Type: application/json" `
  -d "{\"username\":\"nocsrf\",\"password\":\"AzharTest#2026\",\"confirm_password\":\"AzharTest#2026\"}"

#
# Verifikasi HTTPS
curl.exe -k -v https://localhost 2>&1 | Select-String "SSL|TLS|certificate" 