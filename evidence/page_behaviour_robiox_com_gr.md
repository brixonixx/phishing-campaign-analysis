# Page behaviour: robiox[.]com[.]gr landing page (Cloudflare Radar scan)

Source: Cloudflare Radar URL Scanner, scan `d363a801-f317-4d6b-b43c-01e23c4ab7d4`, public, submitted manually.
Scan time: 2026-12-14 14:48:52 to 14:49:29 UTC. Raw files: `cloudflare-radar/radar_scan_d363a801.json`, `cloudflare-radar/radar_scan_d363a801.har`
(parsed offline only; no phishing URL was fetched for this analysis).

Scanned URL:
`hxxps://robiox[.]com[.]gr/games/16146832113/Anime-Vanguards-Godly-Ascension?privateServerLinkCode=66706794730014185209872989794499`

> Note: the raw JSON/HAR keep the original, live URLs because they are unmodified tool output. Everything else in this repo is defanged.

## What was observed

| Item | Observation |
|---|---|
| Verdict | Radar overall verdict `malicious: true`, category and tag `phishing`. Domain risk category "Phishing" (content category "CIPA Filter"). Radar rank bucket >200,000. |
| Lure | Page title "Vanguards: Embers of Justice - Roblox". The URL slug says "Anime-Vanguards-Godly-Ascension", so the slug text and the rendered game do not match. Place ID 16146832113, universe ID 5578556129. This is a different lure from the "[DAY 13] Adopt Me!" page seen on roblox[.]com[.]ss. |
| Hosting | Single document load, HTTP 200, no redirects. `Server: Apache`. A record 202[.]170[.]75[.]201, no DNSSEC. AS219067 EGGYWALL (registry country IT); GeoIP places the IP in Hesse, Germany. |
| Request volume | 231 requests, 10 IPs, 4 countries (SG, DE, HK, US), 6 ASNs, 12 hostnames. 45 requests went to 202[.]170[.]75[.]201; the rest went to Roblox's real CDN and services (js/css/images/tr/static.rbxcdn.com, www/ecsv2/lms/voice.roblox.com), Google Analytics and Sentry. |
| Requests to attacker host | 27 GET and 18 POST, all to `robiox[.]com[.]gr`. Paths copy Roblox's own API routes, e.g. `/v1/games?universeIds=…`, `/v1/universes/…/badges`, `/captcha/v1/metadata`, `/product-experimentation-platform/v1/projects/1/values`, `/account-security-service/v1/metrics/record` (9 POSTs), `/v1/batch`, `/v1/measurements`. On the real site these live on Roblox API subdomains; here they are served from the lookalike host and return real-looking JSON. Five of them return 302 to `hxxps://www[.]roblox[.]com/`. |
| POST bodies | Not captured: the HAR records each POST body as `-`. The endpoints are Roblox telemetry/experimentation routes, not login routes. |
| Credential capture | **Not observed on this landing page.** No request to a login or authentication path (e.g. `/v2/login`, `auth.*`), no POST carrying form data, and the strings "password" and "login" do not appear anywhere in the scan JSON. The DOM is not included in the export (Radar's DOM file needs an API account), so the presence or absence of form or password fields could not be checked directly. |
| Links on page | Three extracted anchors, all to real Roblox: `create[.]roblox[.]com/`, `create[.]roblox[.]com/store/models?keyword=`, `www[.]roblox[.]com/communities/17219742`. No outbound links to non-Roblox hosts. |
| Scripts from attacker host | `/js/EnvironmentUrls.js`, `/js/Navigation.js`, `/rotating-client-service/v1/prelude/latest`. Contents not captured. |
| Cookies | `A2L0g1nC3ssto`: set by `robiox[.]com[.]gr` on path `/`, HttpOnly, Secure, SameSite=Strict. Its value (1797259741) is a Unix timestamp equal to the first page load (2026-12-14 14:49:01 UTC); it expires 100 hours later (2026-12-18 18:49:01 UTC). It is sent on every later request to the attacker host. `RBXcb`: path `/games/16146832113`, not HttpOnly, not Secure, ~6-month expiry; the same name is used by real Roblox. |
| Odd hostname | One failed request to `hxxps://assetgame[.]com[.]gr/game/report-event?…` (connection reset). Real Roblox uses `assetgame.roblox.com`. Ownership of assetgame[.]com[.]gr is unknown; do not list it as an attacker IOC without checking. |
| Console | 49 messages, mostly CORS errors: Roblox's CDN fonts, `lms.roblox.com/recipe`, `voice.roblox.com`, the Sentry ingest endpoint, and the 302-to-www.roblox.com calls are all blocked because the origin is `robiox[.]com[.]gr`. Also "Tried to load AngularJS more than once" and Roblox's own console banner. |
| JS globals | Roblox front-end objects (`Roblox`, `RobloxTracer`, `triggerCaptcha`, `RobloxItemPurchase`, `robloxAttributionIds`, React/Redux/Angular, Sentry). Nothing named for credential handling. |
| Security headers | None of the standard headers on the document response (no HSTS, CSP, X-Frame-Options, etc.). |
| robots.txt | Verbatim copy of Roblox's, with its sitemap pointing to `www[.]roblox[.]com/sitemap.xml`. |

## Checking the Cloudflare AI summary

| Claim | Check | Result |
|---|---|---|
| Malicious / phishing verdict | `task.verdicts.overall` | Confirmed. |
| TLS certificate issued the same day (0 days old) | `lists.certificates` | **Do not use.** All 12 hosts in the scan, including www.roblox.com and Google Analytics, show a certificate with an empty issuer, no SCTs, valid from exactly 24 h before the scan for 1 year. That pattern is the scanner's own TLS interception, not the site's real certificate. Use urlscan / crt.sh for the real certificate (urlscan showed YE1, issued 2026-12-07, for roblox[.]com[.]ss). |
| Hosted in Germany on AS219067 | `meta.processors.geoip` / `asn` | Both true: GeoIP says DE (Hesse); the ASN's registry country is IT. Report both. |
| 1 malicious request | `stats.malicious = 1` | The count is in the stats, but the export does not say which request it is. Not attributable. |
| `lms.roblox.com` and Sentry calls, CORS violations | requests + console | Confirmed: OPTIONS preflights to `lms.roblox.com/recipe?iteration=0` and Sentry, both blocked by CORS. Consistent with a copied Roblox front end running on another origin. |
| `A2L0g1nC3ssto` cookie | `data.cookies` | Confirmed, with details above. Its purpose is not shown by the data. |
| No security headers, no DNSSEC, rank >200k | headers, dns, radarRank | Confirmed. |
| "Credential/account-theft lure" | — | **Inference, not observed.** The scan shows a cloned, partly proxied Roblox game page; it does not show credentials being collected. |

## Cross-checks with the screenshots in screenshots/

- Same cookie pattern on roblox[.]com[.]ss (VirusTotal cookies, `vt_roblox-com-ss_cookies.png`): `A2L0g1nC3ssto` = 1797207233 (2026-12-14 00:13:53 UTC, the VT scan time), expiring 2026-12-18 04:13:53, again exactly 100 hours later, Secure and HttpOnly. `RBXcb` again expires ~6 months out. Same cookie name, value format and lifetime on two different lookalike domains links them to one kit or operator setup (observed), alongside the shared IP.
- Sibling domains confirmed from the urlscan `page.ip` search (`urlscan_search_page-ip.png`), all on 202[.]170[.]75[.]201: `r[.]oblox[.]com[.]et` (verified: a subdomain "r" of oblox[.]com[.]et, so the hostname reads as "roblox.com.et"), `roblox[.]com[.]gr`, `www[.]roblox[.]ly`, `www[.]roblox[.]et`.
- urlscan's DOM view for roblox[.]com[.]ss is login/Pro-gated (`urlscan_roblox-com-ss_dom-pro-only.png`), which is why the DOM could not be checked there either.

## Hypotheses (not proven by this scan)

- H1: The site acts as a reverse proxy or mirror of roblox.com, rewriting Roblox API hostnames to its own domain. Evidence for: Roblox API routes answered by 202[.]170[.]75[.]201 with live game data, rewritten `assetgame` host, verbatim robots.txt. If true, any login done through the site would pass through the operator's server (adversary-in-the-middle). Not tested.
- H2: Credential or cookie capture happens after a user action (clicking Play or Join, which on Roblox prompts login when signed out), not on the landing page. Not observed; needs an instrumented VM session that clicks without entering anything.
- H3: `A2L0g1nC3ssto` ("A2 login access"?) is a first-visit timestamp used by the kit for session tracking or gating. The name and value fit, but this is a guess.

## Limitations

- One scan, one URL, one point in time, from a scanner that may be fingerprinted or cloaked.
- No DOM, response bodies or POST bodies in the export.
- The scanner's TLS interception hides the real certificate.
