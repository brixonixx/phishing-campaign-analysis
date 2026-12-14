# Analysis: Adopt Me lure on roblox[.]com[.]ss

Full working notes behind the [report](report.md). Each claim is marked Observed (with its evidence file) or Assessed.

## 4.1 Lure

**Observed**

A victim who opens the link sees a copy of the real Roblox game page for "Adopt Me!", including its title, description and meta tags, served on www[.]roblox[.]com[.]ss. Evidence: [evidence/screenshots/cf_roblox-com-ss_game.png](../evidence/screenshots/cf_roblox-com-ss_game.png); [evidence/page_behaviour_roblox_com_ss.md](../evidence/page_behaviour_roblox_com_ss.md) (sections "Landing page" and "VirusTotal Details").

![Figure 1: Radar screenshot of the lookalike Adopt Me page](images/analysis_fig1_radar_game_page.png)

*Figure 1. Cloudflare Radar screenshot of hxxps://www[.]roblox[.]com[.]ss/games/920587237/DAY-13-Adopt-Me?privateServerLinkCode=… (scanner header cropped).*

The URL copies the format of a real Roblox private-server link: the /games/\<placeId\>/\<slug\> path, the privateServerLinkCode parameter and a 32-digit code. Evidence: [evidence/private_server_link_format.md](../evidence/private_server_link_format.md) (sections "Conclusion" and "Code length check").

Clicking the page's Log In button opens a copy of the Roblox sign-in form on the same lookalike domain. In an isolated VM, dummy credentials returned "Incorrect email or password." Evidence: [evidence/page_behaviour_roblox_com_ss.md](../evidence/page_behaviour_roblox_com_ss.md) (section "Login step"); [evidence/screenshots/vm_roblox-com-ss_fake-login.png](../evidence/screenshots/vm_roblox-com-ss_fake-login.png).

![Figure 2: fake Roblox sign-in form in an isolated VM](images/analysis_fig2_fake_signin.png)

*Figure 2. Fake sign-in form on www[.]roblox[.]com[.]ss in an isolated VM, dummy values only (address bar and profile redacted).*

**Assessed**

The lure is likely aimed at players looking for an Adopt Me private server. The game, the link format and the page assets are all genuine Roblox, so the domain is the only visible difference. The sign-in form shows the kit is built to collect credentials. Where submitted values are sent was not captured, so credential theft is assessed, not observed.

## 4.2 Infrastructure and clustering

**Observed**

www[.]roblox[.]com[.]ss resolves to 202[.]170[.]75[.]201 (AS219067 EGGYWALL; registry country IT, GeoIP Germany). It runs Apache and sends no security headers. Evidence: [evidence/page_behaviour_roblox_com_ss.md](../evidence/page_behaviour_roblox_com_ss.md) (section "Landing page", Hosting row).

The page made 231 requests, but only 45 went to the lookalike host. The rest loaded from Roblox's real CDN and services. On VirusTotal, the lookalike's own files are flagged (page 16/93, EnvironmentUrls.js 15/93) while every Roblox CDN file is 0/93. Evidence: [evidence/page_behaviour_roblox_com_ss.md](../evidence/page_behaviour_roblox_com_ss.md) (section "Landing page", Requests row); [evidence/screenshots/vt_roblox-com-ss_network-requests.png](../evidence/screenshots/vt_roblox-com-ss_network-requests.png).

The page title follows the real game. At 15:08 UTC on 14 Dec the lookalike showed "[DAY 13 🎁] Adopt Me!". Roblox's official API shows the real game was renamed to "[DAY 14 🎁] Adopt Me!" at 16:00 UTC (midnight SGT), and the lookalike showed the new title by 16:13 UTC. Evidence: [evidence/page_behaviour_roblox_com_ss.md](../evidence/page_behaviour_roblox_com_ss.md) (section "Title change across midnight SGT"); [evidence/screenshots/cf_roblox-com-ss_game.png](../evidence/screenshots/cf_roblox-com-ss_game.png).

Six other domains were seen on the same IP. roblox[.]ss and robiox[.]com[.]gr also share the Cloudflare nameserver pair raphaela/rory, although all three use different registrars. robiox[.]com[.]gr also sets the same A2L0g1nC3ssto cookie (first-visit timestamp, 100-hour expiry) and has an identical request profile. roblox[.]com[.]gr, roblox[.]ly, roblox[.]et and r[.]oblox[.]com[.]et share only the IP. Evidence: [evidence/whois_and_related_domains.md](../evidence/whois_and_related_domains.md) (section "Observations"); [evidence/page_behaviour_robiox_com_gr.md](../evidence/page_behaviour_robiox_com_gr.md); [evidence/screenshots/urlscan_search_page-ip.png](../evidence/screenshots/urlscan_search_page-ip.png).

**Assessed**

Cloudflare assigns nameserver pairs per account, so roblox[.]ss, roblox[.]com[.]ss and robiox[.]com[.]gr are likely managed from one account and run the same kit (high confidence). The four IP-only domains are medium/low confidence: shared hosting can put unrelated sites on one IP. None of this identifies who runs the campaign. Because the convincing parts of the page come from Roblox's clean CDN, content-based detection sees little; the domain is the most reliable indicator. The title change, which reached the lookalike within about 13 minutes, suggests the site takes game data live from Roblox rather than serving a saved copy. The rollover time is set by the game developer, not by the viewer's timezone.

## 4.3 Lookalike techniques

| Technique   | Example                | Why it works                                                                                                         |
|-----------------|----------------------------|--------------------------------------------------------------------------------------------------------------------------|
| ccTLD suffix    | roblox[.]com[.]ss      | The domain starts with the full real name "roblox.com", so a reader who stops there misses the extra country code.       |
| Bare ccTLD swap | roblox[.]ss              | The brand name is spelled correctly; only the ending differs, and few users know which country codes Roblox owns.        |
| Letter swap     | robiox[.]com[.]gr      | A lowercase "i" looks almost like "l" in many fonts, so the typo is easy to miss.                                        |
| Subdomain split | r[.]oblox[.]com[.]et | Read left to right it spells "roblox.com.et", but the registered domain is oblox[.]com[.]et with "r" as a subdomain. |

Evidence: [evidence/whois_and_related_domains.md](../evidence/whois_and_related_domains.md) (section "Observations", point 4).

## 4.4 Timeline

| Date   | Event                                                            | Source   |
|------------|----------------------------------------------------------------------|--------------|
| 2025-12-29 | robiox[.]com[.]gr registered (assessed likely related, see 4.2)  | .gr registry |
| 2026-10-08 | roblox[.]ss registered                                             | WHOIS        |
| 2026-10-11 | roblox[.]com[.]ss registered                                     | WHOIS        |
| 2026-11-03 | EnvironmentUrls.js on www[.]roblox[.]com[.]ss first seen by VT | VirusTotal   |
| 2026-12-14 | URLs appear in OpenPhish feed                                        | OpenPhish    |

Evidence: [evidence/whois_and_related_domains.md](../evidence/whois_and_related_domains.md) (section "WHOIS / registry data"); [evidence/page_behaviour_roblox_com_ss.md](../evidence/page_behaviour_roblox_com_ss.md) (section "VirusTotal Details"); [iocs/roblox_urls.txt](../iocs/roblox_urls.txt).

**Assessed**

The .ss domains were registered in October 2026. robiox[.]com[.]gr is assessed as likely related because it shares the IP, the Cloudflare nameserver pair, the A2L0g1nC3ssto cookie and an identical request profile. If it is, the family has been active for about a year and adds new country-code domains over time. roblox[.]com[.]gr shares only the IP, so it is left out of this timeline. roblox[.]com[.]ss was serving the kit by early November 2026 at the latest, about six weeks before it reached the feed. A VirusTotal date is when VT first saw a file, not when the site went live. urlscan's "4yr old" badge does not match any registration date found and is unexplained.

## 4.5 Hypotheses (not tested)

- H1 (reverse proxy / adversary-in-the-middle): the site relays or rewrites Roblox, since Roblox API routes are answered on the lookalike host and assetgame is rewritten to assetgame[.]roblox[.]com[.]ss. The game title updating within minutes of the real one also fits this. If so, a login could be passed on to real Roblox.

- H2 (gated /login page): a scanner request to /login got HTTP 204 while the VM got a form, so the form may be served only to visitors who arrive through the lure.

- H3 (A2L0g1nC3ssto purpose): the cookie holds a first-visit timestamp and may be used by the kit for session tracking or gating. Its purpose is unproven.

Evidence: [evidence/page_behaviour_roblox_com_ss.md](../evidence/page_behaviour_roblox_com_ss.md) and [evidence/page_behaviour_robiox_com_gr.md](../evidence/page_behaviour_robiox_com_gr.md) (sections "Hypotheses").
