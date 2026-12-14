# Does privateServerLinkCode match the real Roblox format?

Checked 2026-12-14 from public documentation only (no phishing URLs fetched, no Roblox links followed).

## Real Roblox formats
- Since October 2023 Roblox hands out private-server **share links**: `hxxps://www[.]roblox[.]com/share?code=<32 hex chars>&type=Server` (Roblox DevForum "Improved Private Server Links", 2 Oct 2023; example in pyRobloxBot docs).
- Opening a share link redirects to the long form: `hxxps://www[.]roblox[.]com/games/<placeId>/<slug>?privateServerLinkCode=<all-digit code>`. The pyRobloxBot docs show an example whose code is 25 digits.
- Before Oct 2023 the long form was itself the shared link.

## Lure URLs compared
| Feature | Lure URLs | Real Roblox | Match? |
|---|---|---|---|
| Path `/games/<placeId>/<slug>` | yes | yes | Yes |
| Parameter name `privateServerLinkCode` | yes | yes | Yes |
| Code made only of digits | yes (32 digits, all 4 codes) | yes: 8 distinct public codes, all 32 digits (one 25-digit doc example, likely illustrative) | **Matches** in character set and length |
| Same code on different slugs | 3 robiox[.]com[.]gr URLs share 66706794730014185209872989794499 | On Roblox the slug is cosmetic: one server's code works with any slug | Consistent; the slug looks like lure text (it differs from the rendered title "Vanguards: Embers of Justice") |
| Share-link form `share?code=…&type=Server` | not seen in feed | current official form | The lures copy the redirected long form, not the share link |

## Conclusion (for the report)
The lure URLs copy the real long form of a Roblox private-server link (path, parameter name, digits only). Hypothesis, not tested: this makes the link look like a genuine "join my private server" invite, a common social-engineering pattern in Roblox communities. Whether the codes are valid on real Roblox was not checked; testing that would mean joining a server and is out of scope.

## Code length check (added 2026-12-14)
A public fan-site list of genuine Steal a Brainrot private-server links (progameguides.com, stored copy retrieved 2026-12-12) gives 10 links on the real Roblox domain with 8 distinct codes. Every one is exactly 32 digits, and some start with 0 (e.g. 00878497…), so the code is a fixed-width string, not a number. All four lure codes (08932452…, 18161816…, 57459913…, 66706794…) are also 32 digits, one with a leading 0. The 25-digit pyRobloxBot example is the only outlier found and is probably a shortened placeholder (hypothesis).

The same list also shows one code reused across URLs with and without the slug, which matches the robiox[.]com[.]gr pattern of one code on three different slugs.

What this means: the format of the lure codes cannot be told apart from real codes, so the code is not a useful detection feature. Domain and IP stay the indicators. Hypothesis, not tested: the codes may have been copied from real shared links (for example fan-site lists) or simply generated as 32 random digits; they could not be checked against Roblox without joining a server, which is out of scope.

## Sources
- https://devforum.roblox.com/t/improved-private-server-links/2628225
- https://pyrobloxbot.readthedocs.io/en/latest/guides/usage/joining_games.html
- https://progameguides.com/roblox/roblox-mugen-private-server-links/ (share-link example)
- https://create.roblox.com/docs/production/promotion/deeplinks
- https://progameguides.com/roblox/steal-a-brainrot-private-server-links/ (32-digit codes)
- https://devforum.roblox.com/t/private-server-help/3934961 (app deep link roblox://navigation/share_links?code={AccessCode}&type=Server)
