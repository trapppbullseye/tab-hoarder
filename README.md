# tab-hoarder

Save and restore tab sessions

A small dependency-free field notes with **20 entries** — one page each, plus a
searchable index.

## Contents

- [Port scanning](entries/01-port-scanning.html)
- [Service fingerprinting](entries/02-service-fingerprinting.html)
- [Banner grabbing](entries/03-banner-grabbing.html)
- [TLS audit](entries/04-tls-audit.html)
- [Cert inventory](entries/05-cert-inventory.html)
- [DNS enumeration](entries/06-dns-enumeration.html)
- [Subdomain discovery](entries/07-subdomain-discovery.html)
- [Whois hygiene](entries/08-whois-hygiene.html)
- [Secret scanning](entries/09-secret-scanning.html)
- [Dependency audit](entries/10-dependency-audit.html)
- [Hash checks](entries/11-hash-checks.html)
- [File integrity](entries/12-file-integrity.html)
- [Log review](entries/13-log-review.html)
- [Firewall defaults](entries/14-firewall-defaults.html)
- [Password policy](entries/15-password-policy.html)
- [Metadata stripping](entries/16-metadata-stripping.html)
- [Backup encryption](entries/17-backup-encryption.html)
- [Tor exit check](entries/18-tor-exit-check.html)
- [CVE triage](entries/19-cve-triage.html)
- [Lab discipline](entries/20-lab-discipline.html)

## Run it

```
open index.html        # no build step, no server
```

Or serve it: `python3 -m http.server 8000`

## Layout

```
index.html          index with live search
entries/            one page per entry
data/entries.json   the data behind the pages
assets/style.css    dark theme
assets/app.js       search filter
tests/              smoke checks
```

## License

MIT — see [LICENSE](LICENSE).
