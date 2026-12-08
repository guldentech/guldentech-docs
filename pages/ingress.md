# Hostnames and domains

Hostnames are added by pull request ([Making a change](/pages/namespaces?id=making-a-change)), not by creating an
Ingress yourself.

```mermaid
flowchart LR
  V([Visitor]) -->|HTTPS| CF[Cloudflare<br/>TLS, cache]
  CF -->|tunnel| S[Your Service]
  S --> P[Your pods]
```

## Publish a hostname

Deploy your Service first, then make two edits in one pull request.

**1. Your namespace's `config.yaml`:**

```yaml
allowFrom: [cloudflare-tunnel-ingress]
networkPolicies: {}

ingresses:
  myapp:
    spec:
      ingressClassName: cloudflare-tunnel
      rules:
      - host: myapp.guldentech.com
        http:
          paths:
          - { path: /, pathType: Prefix, backend: { service: { name: myapp, port: { number: 80 } } } }
```

**2. `clusters/gt-production-1/System/cloudflare-tunnel-ingress/config.yaml`:** add your namespace to `allowTo`.

It works a minute or two after merging. No wildcards, `tls:` or other fields: Cloudflare handles HTTPS.

## Which hostname

- **`<name>.guldentech.com`**: just pick a free name.
- **Your own domain**: it must move to GuldenTech's Cloudflare. Email us the domain and its current DNS records
  (include MX/SPF/DKIM so email keeps working). We send you two nameservers to set at your registrar. Once they're
  switched, open the pull request.

## Good to know

- `http://` redirects to `https://`. Your app gets plain HTTP with an `X-Forwarded-Proto` header; if it redirects to
  HTTPS itself, make it trust that header.
- Static files are cached, so a replaced file can look old for a while. Give changed files new names.
- Uploads are limited to 100 MB per request.
