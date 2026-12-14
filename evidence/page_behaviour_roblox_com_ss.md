# Page behaviour: Adopt Me lure on www[.]roblox[.]com[.]ss

Scanned URL: `hxxps://www[.]roblox[.]com[.]ss/games/920587237/DAY-13-Adopt-Me?privateServerLinkCode=57459913140390021455684713372633`

Sources:
- Cloudflare Radar scan `3ee1ac37-ef9f-4962-ae56-42905f8f7769`, 2026-12-14 15:08 UTC, public, manual (`cloudflare-radar/radar_scan_3ee1ac37.json` / `.har`, parsed offline)
- urlscan and VirusTotal screenshots in `screenshots/`
- One manual VM session by Brix (see Method note)

> The raw JSON/HAR keep live URLs because they are unmodified tool output. Everything else is defanged.

## Method note (deviation from the project rules)
The project rule was "never enter anything on the pages". To confirm the login step, Brix opened the URL in an isolated VM using an InPrivate browser window, clicked the page's **Log In** button, and submitted **dummy values only** (a made-up email and "fakepassword"). No real account or real data was used. No traffic capture was running, so the destination of that submission was not recorded. `screenshots/vm_roblox-com-ss_fake-login.png` is the redacted result (browser profile avatar blacked out).

## Landing page (Radar scan)

| Item | Observation |
|---|---|
| Verdict | Radar `malicious: true`, categories phishing + malware; `phishing_v2` = phishing; `stats.malicious = 1` (the export doesn't say which request). |
| Lure | Title "[DAY 13 🎁] Adopt Me! - Roblox". The page is a copy of the real Adopt Me game page: place 920587237, universe 383310974, "By Uplift Games". Favicon is loaded from Roblox's real CDN. |
| Hosting | HTTP 200, no redirect, `Server: Apache`. 202[.]170[.]75[.]201, AS219067 EGGYWALL, GeoIP Darmstadt region (DE). No security headers on the document. |
| WHOIS | Afriregister South Sudan, registrant "Domain Privacy", created 2026-10-11 17:55:37 UTC, updated 2026-10-17, expires 2027-10-11, Cloudflare NS raphaela/rory, no DNSSEC. |
| Requests | 231 total. 45 to www[.]roblox[.]com[.]ss (27 GET, 18 POST). The rest went to Roblox's real CDN and services (js/css/images/tr/static.rbxcdn.com, www/ecsv2/lms/voice.roblox.com), Google Analytics and Sentry. |
| Requests to attacker host | Roblox API paths served from the lookalike host: `/v1/games?universeIds=383310974`, `/v1/universes/…/badges`, `/captcha/v1/metadata`, `/rotating-client-service/v1/prelude/latest`, `/account-security-service/v1/metrics/record` (9 POSTs), `/v1/batch`, `/v1/measurements`, `/product-experimentation-platform/…`. Five returned 302 to `hxxps://www[.]roblox[.]com/`. Same pattern as robiox[.]com[.]gr. |
| POST bodies | Not captured (HAR shows `-`). They are telemetry/experimentation routes, not login routes. |
| Credential capture on landing page | **Not observed.** No request to a login path, no form POST, and the words "password", "login" and "signin" do not appear in the scan JSON. No DOM in the export. |
| Links | 4 anchors, all real Roblox: `create[.]roblox[.]com/`, `create[.]roblox[.]com/store/models?keyword=`, `www[.]roblox[.]com/communities/295182` (Uplift Games), `devforum[.]roblox[.]com/t/credits/71812`. |
| Rewritten host | Failed request to `hxxps://assetgame[.]roblox[.]com[.]ss/game/report-event?…` (connection reset). Real Roblox uses assetgame.roblox.com, so "roblox.com" has been rewritten to "roblox[.]com[.]ss". The robiox scan had the same pattern (assetgame[.]com[.]gr). |
| Cookies | `A2L0g1nC3ssto` = 1797261094 (= 2026-12-14 15:11:34 UTC, the document's `Date` header), path /, HttpOnly, Secure, SameSite=Strict, expires 100 h later. `RBXcb` = Roblox's normal tracking flags, path /games/920587237, ~6 months. |
| Console / JS globals | 49 messages: CORS errors for Roblox fonts, lms/voice.roblox.com, Sentry and the 302s to www.roblox.com; "Tried to load AngularJS more than once". Globals are Roblox's normal front-end objects (`Roblox`, `RobloxTracer`, jQuery, Sentry). |

## Login step (manual VM session)
- Clicking **Log In** showed a copy of the current Roblox sign-in screen (username/email/phone, password, "Email a code", "QR code", "Create one"). It was served on www[.]roblox[.]com[.]ss, and the address bar still showed the Adopt Me URL.
- Submitting dummy credentials returned "Incorrect email or password."
- Edge marked the site "Dangerous" in the address bar at the time of the visit.
- Observed: a credential form exists on the lookalike domain, one click from the lure. Not observed: where the submitted values were sent, or whether they were stored or forwarded.
- Brix also had Radar scan `hxxps://www[.]roblox[.]com[.]ss/login?returnUrl=6743172368786343`. Radar's summary says that scan got HTTP 204 (no content), with no cookies or links. Brix's VM did get a login form, so the server may serve the form only in some conditions. Possible triggers include a cookie, a referrer or a visit from the landing page. **This is a hypothesis.** (Cloudflare AI summary only; that scan's export is not in evidence/.)

## VirusTotal Details (URL report 2026-12-14 00:13:50 UTC)
Screenshots: `screenshots/vt_roblox-com-ss_html-info.png`, `vt_roblox-com-ss_network-requests.png`, `vt_roblox-com-ss_outbound-links.png`, `vt_roblox-com-ss_cookies.png` (VT username and avatar blacked out).

| Section | Observation |
|---|---|
| HTML Info | The page's meta tags are copied from the real game page without changes: `og:url` = `hxxps://www[.]roblox[.]com/game-details-web-subsite/games/920587237/`, `author` = Roblox Corporation, `twitter:site` = @Roblox, app deep links `robloxmobile://placeID=920587237`, iOS app id 431946152, Android `com.roblox.client`, and the real Uplift Games description and credits link. Nothing in the metadata points to the lookalike domain. |
| Network requests (20 of 150 shown) | The document itself is 16/93. **`hxxps://www[.]roblox[.]com[.]ss/js/EnvironmentUrls.js` is 15/93, with a VT relation date of 2026-11-03 00:33:55 UTC.** Every rbxcdn.com resource shown is 0/93–0/97. Only the files served by the lookalike host are detected. |
| External outbound links | Every row shown is js/images.rbxcdn.com. No non-Roblox host appears in the visible rows. |
| Cookies | `RBXcb` (value starts `RBXViralAcquisition=true&RBXSource=true&…`, expires 2027-06-12) and `A2L0g1nC3ssto` = 1797207233 (= 2026-12-14 00:13:53 UTC, VT's scan time), expires 2026-12-18 04:13:53 (100 h), Secure, HttpOnly. Same pattern as the Radar scans. |

What this adds:
- **Lifespan.** VT linked the kit's `EnvironmentUrls.js` on this host on 2026-11-03, six weeks before the feed URL was first submitted (2026-12-14) and about three weeks after the domain was registered (2026-10-11). So the domain was serving the kit by early November at the latest. Caveat: a VT relation date is when VT first saw the object, not necessarily when it went live.
- **Detection gap.** Vendors flag the lookalike's own HTML and JS, but everything that makes the page look real comes from Roblox's clean CDN. That is why a blocklist has to work on the domain, not on page content.
- **The rewriting is in EnvironmentUrls.js (hypothesis).** On real Roblox this file holds the API base URLs. Here it is served by the attacker host and detected, which fits it being the place where Roblox API hosts are rewritten to the lookalike domain. The file's contents were not checked.

## Comparison with robiox[.]com[.]gr

| Feature | roblox[.]com[.]ss Adopt Me | robiox[.]com[.]gr Vanguards |
|---|---|---|
| Requests / to attacker IP | 231 / 45 | 231 / 45 |
| GET / POST to attacker host | 27 / 18 | 27 / 18 |
| Roblox API routes on own host, 302s to www.roblox.com | yes, 5 | yes, 5 |
| `assetgame` host rewritten | assetgame[.]roblox[.]com[.]ss | assetgame[.]com[.]gr |
| A2L0g1nC3ssto cookie | first-visit timestamp, 100 h | same |
| Links | 4, all real Roblox | 3, all real Roblox |
| Credential form | yes, behind Log In (VM) | not tested |

Identical request profiles, the same cookie and the same host rewriting on two domains fit one kit or operator setup (observed similarity; "same kit" is the inference).

## Corrections to the Cloudflare AI summaries
- "Certificate 0 days old" is the scanner's own TLS interception. The issuer is empty on every host, including www.roblox.com. Don't cite it. Use urlscan's YE1 cert (issued 2026-12-07).
- "Amazon AS16509 CDN": true for this scan (rbxcdn via CloudFront/SG). urlscan saw Akamai. The CDN depends on scan location and is not attacker infrastructure.
- "Credential/login harvesting": now **partly observed**. The form exists and accepts input. Exfiltration is still not observed.
- `A2L0g1nC3ssto` as a "login cookie": the name suggests it, but the value is only a timestamp. Its purpose is unproven.
- WHOIS date: Radar gives 2026-10-11 17:55:37 UTC. urlscan showed "October 12th 2026, 01:55:37". That is exactly 8 hours later, which matches Singapore time (UTC+8), so the "1-day discrepancy" is most likely a timezone display difference, not a real conflict.

## Title change across midnight SGT (14-15 Dec)

| Time (UTC) | Source | Title |
|---|---|---|
| 2026-12-14 15:08 | Radar scan 3ee1ac37 of the lookalike (`cloudflare-radar/radar_scan_3ee1ac37.json`) | "[DAY 13 🎁] Adopt Me! - Roblox" |
| 2026-12-14 16:00:14 | Real Roblox games API, `updated` field for universe 383310974 (hxxps://games[.]roblox[.]com/v1/games?universeIds=383310974, read 2026-12-14 16:49 UTC via the official API, not the lookalike) | real game renamed to "[DAY 14 🎁] Adopt Me!" |
| by 2026-12-14 16:13 | Radar screenshot of the lookalike (`screenshots/cf_roblox-com-ss_game.png`; time = file save time, so an upper bound) | "[DAY 14 🎁] Adopt Me!" |

- Observed: the real game's title changed at 16:00 UTC (00:00 SGT), and the lookalike showed the new title within about 13 minutes. Brix also saw the title change after midnight while working.
- The rollover time is set by the game's developer (Uplift Games' advent event), not by the viewer's timezone. Midnight SGT is a coincidence of this analysis, not a feature of the kit.
- Assessed: the lookalike likely takes game data live from Roblox rather than serving a saved copy. This fits the `/v1/games?universeIds=383310974` request answered on the lookalike host, and supports H1. A kit that re-scrapes on a short schedule would give the same result, so this does not prove a live proxy.

## Hypotheses
- H1 (Brix's account of the lure): victims looking for an Adopt Me private server receive the link, press Play or Log In, and enter credentials into the fake sign-in form. The form's existence is now observed. The capture of the credentials is not.
- H2: the site reverse-proxies or rewrites Roblox (API routes answered on its own host, rewritten assetgame host, game title updated within minutes of the real one). If so, a login might also be relayed to real Roblox (adversary-in-the-middle). The "Incorrect email or password" response is consistent with that, and also with a fake that always rejects. Not tested.
- H3: the /login page is gated (the 204 to the scanner vs the form in the VM). Not tested.

## ATT&CK (observed only)
- T1583.001 Acquire Infrastructure: Domains (lookalike domains)
- T1566.002 Phishing: Spearphishing Link (private-server invite URL)
- T1598.003 Phishing for Information: Spearphishing Link (the credential form is observed; the collection itself is not)

## Limitations
- One Radar scan of the landing page, one VM visit, single point in time, and scanners may be cloaked.
- No DOM, response bodies or POST bodies in the export. The VM visit had no traffic capture.
- Entering dummy values broke the original no-input rule. It was done in an isolated VM with made-up data.

## If repeated
Run the VM session with browser DevTools "Preserve log" on, or mitmproxy, and save a HAR. That would show where the login POST goes, using dummy values only.
