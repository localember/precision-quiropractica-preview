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

## Go-live notes: contact form

On this preview the `/contact-us/` form is inert, as on earlier Local Ember previews.
It does not submit: the `action` is neutralized to `#`, JS blocks the submit, and a note
under the button says "Esta vista previa no envía su solicitud. El formulario se activará cuando la nueva web esté publicada."

Before go-live:

1. Connect the `/contact-us/` form to `lead.php` (the static-site lead handler), so submissions go to GoHighLevel and from there to dcmg@precisionquiropractica.es.
2. Remove the preview note and the submit block, and restore the form `action` to post to `lead.php`.
3. Make sure `/thank-you-form/` only appears after a successful send (redirect only on a confirmed `lead.php` success, never on a plain GET).
4. Send one clearly labeled internal test and confirm it arrives.
