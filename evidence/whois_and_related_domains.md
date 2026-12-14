# WHOIS, VirusTotal Details and related domains

Collected 2026-12-14. All domains defanged. Registrant details are never recorded here; only registrar (a company) and registry-level fields.

## WHOIS / registry data

| Domain | Created | Expires | Registrar | Nameservers | Source |
|---|---|---|---|---|---|
| roblox[.]ss | 2026-10-08 (updated 2026-10-15) | 2027-10-08 | JuHub (whois.nic.ss) | raphaela.ns.cloudflare[.]com, rory.ns.cloudflare[.]com | third-party WHOIS site, data fetched 2026-12-04 (`screenshots/whois_roblox-ss.png`, registrant redacted) |
| roblox[.]com[.]ss | 2026-10-11 (urlscan says 2026-10-12) | - | Afriregister South Sudan, privacy-protected | raphaela / rory .ns.cloudflare[.]com | `screenshots/whois_roblox-com-ss.png` |
| robiox[.]com[.]gr | 2025-12-29 (updated 2026-02-28) | 2027-12-28 | NUERNBERG INTERNET SERVICES EK | raphaela.ns.cloudflare[.]com, rory.ns.cloudflare[.]com | .gr registry (grweb.ics.forth.gr), `screenshots/whois_grregistry_robiox-com-gr.jpg` |
| roblox[.]com[.]gr | 2026-03-06 | 2028-03-05 | GR-NET E.E. | abby.ns.cloudflare[.]com, lamar.ns.cloudflare[.]com | .gr registry, `screenshots/whois_grregistry_roblox-com-gr.jpg` |

Notes:
- The third-party WHOIS tool said "no WHOIS record" for robiox[.]com[.]gr (`screenshots/whois_robiox-com-gr.png`). The .gr registry's own lookup shows it is registered. Lesson: use the authoritative registry for ccTLDs.
- The .gr registry does not publish registrant details, only the registrar.
- Delegation signed (DNSSEC): false for both .gr domains.

## Observations (what the evidence shows)

1. **Shared Cloudflare nameserver pair.** roblox[.]ss, roblox[.]com[.]ss and robiox[.]com[.]gr all use the same pair, raphaela + rory. Cloudflare assigns a nameserver pair per account, so a shared pair across three domains with three different registrars is a strong link to one Cloudflare account. *Hypothesis (not proven): same operator.* Combined with the shared IP 202[.]170[.]75[.]201 and the shared A2L0g1nC3ssto cookie (page_behaviour_roblox_com_ss.md), this is the strongest clustering evidence in the project.
2. **roblox[.]com[.]gr is different.** Different nameserver pair (abby + lamar) and a different registrar. It was seen on 202[.]170[.]75[.]201 in urlscan, but WHOIS alone does not tie it to the same Cloudflare account. Treat as "same IP, separate account": possibly the same operator using a second account, or a separate actor on shared hosting. Unresolved.
3. **Timeline.** robiox[.]com[.]gr (Dec 2025) is the oldest, then roblox[.]com[.]gr (Mar 2026), then the .ss pair (8 and 11 Oct 2026). The family has been running for about a year, with new ccTLD domains added over time. This does not explain urlscan's "4yr old" badge, which stays an open question.
4. **Lookalike techniques:**
   - ccTLD suffix trick: roblox[.]com[.]ss, roblox[.]com[.]gr (reads as "roblox.com" followed by a country code)
   - bare ccTLD swap: roblox[.]ss, roblox[.]ly, roblox[.]et
   - letter swap (i for l): robiox[.]com[.]gr
   - subdomain split: r[.]oblox[.]com[.]et (host "r" on the registered domain oblox[.]com[.]et)
5. **www and apex both used.** Feed URLs use both www[.]roblox[.]ss / roblox[.]ss and www[.]roblox[.]com[.]ss / roblox[.]com[.]ss, so detections should match both.

## VirusTotal Details (top section only so far)

| URL host | Score | Categories | Analysed |
|---|---|---|---|
| www[.]roblox[.]ss | 18/93 | BitDefender new_domain_3m; Sophos, Webroot, Forcepoint phishing; Google gaming | first submitted 2026-12-14 09:13 UTC |
| robiox[.]com[.]gr | 20/93 | alphaMountain, Sophos, Webroot, Forcepoint phishing; Google gaming | first submitted 2026-12-14 06:11 UTC |

- Both tagged text/html, iframes, external-resources, HTTP 200, final URL same as submitted (no redirect).
- "Targeted Brands: SafeToOpen" is the name of the engine that reported it, not a brand.
- BitDefender's new_domain_3m fits the Oct 2026 creation date of roblox[.]ss.
- Still missing: HTML Info, Network Requests, External Outbound Links, JS globals, console messages and cookies sections for these two URLs.

## Sibling domains on 202[.]170[.]75[.]201

Confirmed from Brix's urlscan search screenshot (`screenshots/urlscan_search_page-ip.png`): r[.]oblox[.]com[.]et, roblox[.]com[.]gr, roblox[.]ly, roblox[.]et, alongside roblox[.]ss, roblox[.]com[.]ss, robiox[.]com[.]gr. WHOIS not checked for .ly and .et yet.

## Limitations
- WHOIS for .ss came from a third-party site with a cached fetch date (2026-12-04), not the registry live.
- Shared nameservers suggest one Cloudflare account; they do not identify who controls it. No attribution.
