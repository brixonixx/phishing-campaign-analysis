# phishing-campaign-analysis

**Result:** a Roblox phishing kit on roblox[.]com[.]ss clones the real "Adopt Me!" game page behind fake private-server invite links and puts a fake Roblox sign-in form one click away; two more lookalike domains (roblox[.]ss, robiox[.]com[.]gr) are linked to it with high confidence.

**What is this?**
A one-day threat intelligence mini-project: take one phishing sample from a public feed (OpenPhish), analyse it with free tools, and produce indicators, a detection rule and a short report.

## What's in this repo

| Path | Contents |
|---|---|
| [report/report.md](report/report.md) ([PDF](report/report.pdf)) | Two-page report: summary, indicators, analysis, ATT&CK mapping, detection, recommendations, limitations, lessons learned |
| [report/analysis.md](report/analysis.md) ([PDF](report/analysis.pdf)) | Full analysis with evidence references (Observed vs Assessed) |
| [iocs/indicators.csv](iocs/indicators.csv) | 25 indicators with source, first-seen date and confidence notes |
| [detection/roblox_lookalike_dns.yml](detection/roblox_lookalike_dns.yml) | Sigma rule for DNS lookups of the lookalike domains (plus its Splunk conversion) |
| [evidence/](evidence/) | Evidence notes, redacted screenshots and raw Cloudflare Radar exports |

## Safety notes

- All phishing domains and URLs are defanged (hxxps://example[.]com), except in `detection/`, where the rule needs real values, and in the raw Cloudflare Radar exports in `evidence/cloudflare-radar/`, which are unmodified tool output.
- Do not visit any of the domains listed here.
- Screenshots are redacted (scanner usernames, browser profile, registrant details). No attribution to any person or group is made.
