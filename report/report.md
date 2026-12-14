# Roblox Lookalike Phishing: "Adopt Me" Private-Server Lure

Author: brixonixx · Date: 2026-12-15 · TLP: CLEAR · Status: analysis of public data, single point in time

## 1. Summary

This report analyses a Roblox phishing campaign taken from the OpenPhish feed. The lure is a link that copies a real Roblox private-server invite and opens a copy of the "Adopt Me!" game page on www[.]roblox[.]com[.]ss, with a fake Roblox sign-in form one click away. Two more lookalike domains, roblox[.]ss and robiox[.]com[.]gr, are linked to it with high confidence through shared hosting, nameservers and page behaviour. Defenders should block the domains in [iocs/indicators.csv](../iocs/indicators.csv), and players should check that a link ends exactly in roblox.com before signing in.

## 2. Sample overview

| Field    | Value                                                                                       |
|--------------|-------------------------------------------------------------------------------------------------|
| Source       | OpenPhish community feed, collected 2026-12-14                                                  |
| Primary URL  | hxxps://www[.]roblox[.]com[.]ss/games/920587237/DAY-13-Adopt-Me?privateServerLinkCode=... |
| Brand / lure | Roblox; copy of the "Adopt Me!" game page, sent as a private-server invite link                 |
| Hosting      | 202[.]170[.]75[.]201, AS219067 EGGYWALL (registry IT), server located in Germany          |
| Domain       | Registered 2026-10-11 via Afriregister (South Sudan, .ss); registrant privacy-protected         |
| Tools used   | VirusTotal, Cloudflare Radar, urlscan.io, .gr registry (grweb), who.is, isolated VM             |
| Detections   | VirusTotal 16/93; Cloudflare Radar: malicious (phishing); Edge: "Dangerous" (2026-12-14)        |

## 3. Indicators

Full list (25 rows): [iocs/indicators.csv](../iocs/indicators.csv). Confidence: Primary = scanned domain; High = several links to it; Low = shared IP only.

| Type | Value (defanged)          | Confidence | Note                                                                                                          |
|----------|-------------------------------|----------------|-------------------------------------------------------------------------------------------------------------------|
| domain   | roblox[.]com[.]ss         | Primary        | Hosts the Adopt Me lure; registered 2026-10-11.                                                                   |
| domain   | www[.]roblox[.]com[.]ss | Primary        | Host in the lure URLs; kit file first seen by VT 2026-11-03.                                                      |
| ip       | 202[.]170[.]75[.]201    | Primary        | AS219067 EGGYWALL (registry IT, GeoIP DE); shared by all domains below.                                           |
| cookie   | A2L0g1nC3ssto                 | Primary        | Set by the lookalike host: first-visit timestamp, 100 h expiry. Not a real Roblox cookie name as far as observed. |
| domain   | robiox[.]com[.]gr         | High           | Same IP, Cloudflare NS pair, cookie and request profile.                                                          |
| domain   | roblox[.]ss                 | High           | Same IP and Cloudflare NS pair; registered 2026-10-08.                                                            |
| domain   | roblox[.]com[.]gr         | Low            | Same IP only; different NS pair and registrar.                                                                    |

## 4. Analysis

### 4.1 Lure

The link copies the format of a real Roblox private-server invite (/games/\<placeId\>/\<slug\>?privateServerLinkCode= and a 32-digit code) and opens a copy of the official "Adopt Me!" game page on www[.]roblox[.]com[.]ss. Its Log In button opens a copy of the Roblox sign-in form on the same domain. In an isolated VM, dummy credentials returned "Incorrect email or password." Where submitted values go was not captured, so credential theft is assessed, not observed.

### 4.2 Infrastructure and clustering

Only 45 of the page's 231 requests went to the lookalike host; the rest came from Roblox's real CDN (VirusTotal 0/93, while the lookalike's own files score 15–16/93). The title also followed the real game, which Roblox renamed "[DAY 14]" at 16:00 UTC on 14 Dec; the lookalike showed it by 16:13 UTC. Both suggest the site pulls content live from Roblox.

roblox[.]ss and robiox[.]com[.]gr share the IP and Cloudflare nameserver pair with the primary domain, and robiox[.]com[.]gr also sets the same cookie and makes an identical set of requests. They are likely run from one Cloudflare account with the same kit (high confidence). Four more domains share only the IP (low confidence). None of this identifies the operator.

### 4.3 Lookalike techniques

| Technique   | Example                | Why it works                                                                     |
|-----------------|----------------------------|--------------------------------------------------------------------------------------|
| ccTLD suffix    | roblox[.]com[.]ss      | Starts with the full real name "roblox.com"; the extra country code is easy to miss. |
| Bare ccTLD swap | roblox[.]ss              | Brand spelled correctly; only the ending differs.                                    |
| Letter swap     | robiox[.]com[.]gr      | Lowercase "i" looks like "l" in many fonts.                                          |
| Subdomain split | r[.]oblox[.]com[.]et | Reads as "roblox.com.et", but the registered domain is oblox[.]com[.]et.         |

### 4.4 Timeline

| Date           | Event                                            | Source   |
|--------------------|------------------------------------------------------|--------------|
| 2025-12-29         | robiox[.]com[.]gr registered (likely related)    | .gr registry |
| 2026-10-08 / 10-11 | roblox[.]ss / roblox[.]com[.]ss registered     | WHOIS        |
| 2026-11-03         | Kit file on www[.]roblox[.]com[.]ss first seen | VirusTotal   |
| 2026-12-14         | Lure URLs in OpenPhish feed                          | OpenPhish    |

The kit was live about six weeks before the feed listed it (a VT date is first seen, not go-live). If robiox[.]com[.]gr is related, the family has run for about a year.

## 5. ATT&CK mapping

| Tactic           | Technique                                          | Evidence                                                                                                                             |
|----------------------|--------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Resource Development | T1583.001 Acquire Infrastructure: Domains              | Lookalike domains registered 2026-10-08 (roblox[.]ss) and 2026-10-11 (roblox[.]com[.]ss); WHOIS.                                   |
| Initial Access       | T1566.002 Phishing: Spearphishing Link                 | Links copying Roblox private-server invites, collected from the OpenPhish feed. The delivery channel (chat, SMS, etc.) was not observed. |
| Reconnaissance       | T1598.003 Phishing for Information: Spearphishing Link | Fake Roblox sign-in form one click from the lure (VM test). Collection of the submitted values was not observed.                         |

## 6. Detection

[detection/roblox_lookalike_dns.yml](../detection/roblox_lookalike_dns.yml) is a Sigma rule that alerts on DNS lookups (Sysmon Event ID 22) of the primary and related domains, matching both the bare names and any subdomain. It targets domains because the page itself is built from Roblox's clean CDN files. The rule passes sigma check and converts to a Splunk query.

As a broader hunting idea, the regex `^(.*\.)?r[o0]b[l1i]ox\.com\.[a-z]{2}$` finds roblox.com.\<country-code\> lookalikes, but it misses bare swaps such as roblox[.]ss and splits such as r[.]oblox[.]com[.]et.

## 7. Recommendations

- Players and parents: treat "join my private server" links with suspicion, even from friends, and check that the address ends exactly in roblox.com (no extra .ss or .gr, no swapped letters).

- If unsure, check the link with a URL scanner such as VirusTotal, and keep browser or antivirus web protection on.

- SOC / blue team: block or alert on the domains in [iocs/indicators.csv](../iocs/indicators.csv) using the Sigma rule in detection/. Treat the IP-only domains as lower confidence.

- Report lookalike pages to Google Safe Browsing and report users that send these suspicious links.

## 8. Limitations

- Single sample at one point in time. Scanners may be cloaked: a Radar request to /login got an empty response, while my VM showed a sign-in form.

- No DOM or POST bodies from the scanners and no traffic capture in the VM, so where credentials are sent is unknown.

- Registrant details are privacy-protected or look fabricated; .ly and .et WHOIS not checked.

## 9. What I learned and what I'd do differently

During this project I learnt where to find phishing data, how to write a Sigma rule, how to collect and redact evidence properly and how to write a threat intelligence report. One lesson that stood out was not to trust a single tool: a third-party WHOIS site said robiox[.]com[.]gr had no record, but the .gr registry showed it had been registered since December 2025. Next time I would research which free and open-source tools are available before starting, as I was initially unsure what I could use. For example, I did not know about Cloudflare Radar or OpenPhish before this project and was stuck on where to start. In the future I will also record a HAR file during a VM session, to see where the fake sign-in form sends its data.

## References

1.  OpenPhish community feed, openphish.com (lure URLs collected 2026-12-14).

2.  Cloudflare Radar URL Scanner, radar.cloudflare.com/scan: scan 3ee1ac37-ef9f-4962-ae56-42905f8f7769 (www[.]roblox[.]com[.]ss, 2026-12-14 15:08 UTC) and scan d363a801-f317-4d6b-b43c-01e23c4ab7d4 (robiox[.]com[.]gr, 14:48 UTC). Exports in [evidence/cloudflare-radar/](../evidence/cloudflare-radar/).

3.  VirusTotal URL reports, virustotal.com: www[.]roblox[.]com[.]ss (16/93), www[.]roblox[.]ss (18/93), robiox[.]com[.]gr (20/93), 2026-12-14.

4.  urlscan.io: scan of the primary URL, and search page.ip:"202[.]170[.]75[.]201" (sibling domains).

5.  WHOIS: .gr registry lookup, grweb.ics.forth.gr (robiox[.]com[.]gr, roblox[.]com[.]gr); who.is (roblox[.]ss, roblox[.]com[.]ss).

6.  Roblox Games API, games.roblox.com/v1/games?universeIds=383310974 (real Adopt Me title and update time, read 2026-12-14 16:49 UTC).

7.  Roblox DevForum, "Improved Private Server Links", 2 Oct 2023, devforum.roblox.com/t/improved-private-server-links/2628225.

8.  MITRE ATT&CK: T1583.001, T1566.002, T1598.003, attack.mitre.org/techniques/.

9.  SigmaHQ: Sigma specification and sigma-cli 4.2.0, github.com/SigmaHQ.
