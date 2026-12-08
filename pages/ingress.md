# Hostnames and domains

To put your app on the internet, it needs a hostname (like `myapp.guldentech.com` or `www.mysite.com`) that points at
your Service. You don't create an Ingress yourself, and you can't. Every hostname on the platform is listed in the
`guldentech-k8s` repository, so nobody can take an address that belongs to someone else.

## Publish a hostname

Open a pull request ([Making a change](/pages/namespaces?id=making-a-change)) with two edits.

**1. Your namespace's `config.yaml`:** let web traffic in, and add the hostname under `ingresses:`.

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

Use your Service's name and port. One Ingress can list several hosts, for example `mysite.com` and `www.mysite.com`.

**2. `clusters/gt-production-1/System/cloudflare-tunnel-ingress/config.yaml`:** add your namespace to `allowTo`, in
alphabetical order. This lets the tunnel call your Service.

When it's merged, the hostname works a minute or two later. To change or remove a hostname, edit or delete its block
the same way.

A pull request is refused if:

- the hostname already belongs to another namespace, or is a wildcard (`*.example.com`);
- a rule has no `host` or no `paths`;
- the Ingress has anything besides `ingressClassName` and `rules`, such as `tls:`, `defaultBackend` or certificate
  settings. Cloudflare handles HTTPS.

?> Deploy the Service and its pods first. Until they run, visitors get an error page.

## Which hostname

**A `guldentech.com` subdomain:** nothing else to set up. Pick a free name in your pull request, like
`myapp.guldentech.com`. Platform names (`harbor`, `console`, `status`, ...) are taken.

**Your own domain:** the domain has to move into GuldenTech's Cloudflare account, by switching its nameservers.
Adding an A or CNAME record at your current DNS host isn't enough: Cloudflare can only route a domain through the
tunnel when it hosts the domain's DNS.

1. Email [guldentechjobs@gmail.com](mailto:guldentechjobs@gmail.com) your domain and a copy of all its current DNS
   records. Include email records (MX, SPF/TXT, DKIM) so mail keeps working.
2. We add the domain to Cloudflare, copy your records, and send you two nameservers, like `dale.ns.cloudflare.com` and
   `dina.ns.cloudflare.com`.
3. At your registrar (Porkbun, GoDaddy, Namecheap, ...), replace the domain's nameservers with those two.
4. The switch usually takes minutes, sometimes a few hours. Your site keeps working from its old setup until then.
5. Once it has switched, publish the hostname with a pull request (above).

After the switch, GuldenTech manages your domain's DNS. Ask us when you need a record added or changed.

!> A pull request with a domain that isn't on GuldenTech's Cloudflare can't be merged. Finish step 4 first.

## What Cloudflare does for you

- **HTTPS.** There's no certificate to create or renew, and `http://` is redirected to `https://`.
- **Caching** of static files (images, CSS, JS). A file you replace under the same name can look old for a few hours:
  give changed files new names, as most build tools already do.
- **What your app receives:** plain HTTP, with the visitor's scheme in the `X-Forwarded-Proto` header. If your
  framework redirects to HTTPS itself, make it trust that header, or it redirects forever.
- **Upload limit:** 100 MB per request (Cloudflare's free plan). Split larger uploads into chunks.
- **Staging sites:** to keep one out of search engines, say so in your pull request and we add a `noindex` header.
