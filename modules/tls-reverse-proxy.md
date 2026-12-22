# TLS and reverse proxy

> **Optional module.** Use it if you expose services through a reverse proxy (HAProxy in the examples). Delete it otherwise.

> Example policy: one certificate per hostname. If you use wildcards or another proxy, adapt it.

### Architecture

```
Internet
   │
   ▼
HAProxy (hardened VM)
   │  ─── TLS termination here ───
   │  Let's Encrypt via certbot/acme
   ▼
Internal services (plain HTTP or mTLS depending on service)
```

### Let's Encrypt constraints

- **No wildcards**: each subdomain gets its own dedicated certificate.
  Example: `service-a.example.com`, `service-b.example.com` → 2 separate certs.
- When adding a new service, **always provision**:
  1. A Let's Encrypt cert for the exact FQDN (HTTP-01 or DNS-01 challenge)
  2. The corresponding HAProxy frontend
  3. Bind `ssl crt /etc/haproxy/certs/<fqdn>.pem`
- Never suggest a wildcard cert when this policy is in force.
- Renewal is per-cert: automate certbot with HAProxy reload hooks.

### HAProxy frontend template (reference)

```haproxy
frontend https_<service>
    bind *:443 ssl crt /etc/haproxy/certs/<fqdn>.pem
    http-request set-header X-Forwarded-Proto https
    default_backend bk_<service>

backend bk_<service>
    server <service>_1 <internal_ip>:<port> check
```

### Rules

1. Verify that a dedicated certificate exists before proposing a public URL.
2. Every new service follows the same path: certificate → frontend → backend → test.
3. Check existing subdomains before changing any of them.
4. In examples, use placeholders such as `service-a.example.com` or `service-b.example.internal`.
