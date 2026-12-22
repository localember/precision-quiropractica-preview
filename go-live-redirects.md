# Precisión Quiropráctica: go-live 301 redirects

Source: Design Bot URL map (url-map.csv, Drive file 1aje0-tN2ExI8cZoO73vjLAW04z_8WeAC).
61 URLs keep their slug. These 3 merged URLs get exact 301 redirects at go-live.

| Old URL | 301 target | Reason |
| --- | --- | --- |
| `/describe-your-concern/` | `/contact-us/` | 2-word English stub consolidated into Contact |
| `/hipaa-privacy-policy/` | `/privacy-policy/` | US HIPAA template consolidated into Privacy Policy (GDPR Spain) |
| `/good-faith-estimate/` | `/special/` | US Good Faith Estimate template consolidated into First Visit special (70 €) |

On this GitHub Pages preview, real 301s are not possible, so each old URL is a
noindex stub (`<old>/index.html`) using a meta refresh, a canonical to the target,
and a JS `location.replace`. At go-live, use the real server rules below.

## Apache / LiteSpeed .htaccess (exact rules, placed BEFORE any wildcard or catch-all rule)

```apache
# --- Exact 301 redirects (Precisión Quiropráctica migration). Keep above wildcards. ---
RewriteEngine On
RewriteRule ^describe-your-concern/?$ /contact-us/ [R=301,L]
RewriteRule ^hipaa-privacy-policy/?$ /privacy-policy/ [R=301,L]
RewriteRule ^good-faith-estimate/?$ /special/ [R=301,L]
# --- End exact redirects. Wildcard rules go below this line. ---
```

Equivalent mod_alias form:

```apache
RedirectMatch 301 ^/describe-your-concern/?$ /contact-us/
RedirectMatch 301 ^/hipaa-privacy-policy/?$ /privacy-policy/
RedirectMatch 301 ^/good-faith-estimate/?$ /special/
```

## Nginx equivalent

```nginx
location = /describe-your-concern/ { return 301 /contact-us/; }
location = /describe-your-concern  { return 301 /contact-us/; }
location = /hipaa-privacy-policy/  { return 301 /privacy-policy/; }
location = /hipaa-privacy-policy   { return 301 /privacy-policy/; }
location = /good-faith-estimate/   { return 301 /special/; }
location = /good-faith-estimate    { return 301 /special/; }
```
