# Sumud List — صمود

Plain domain list for Pi-hole / AdGuard Home. One domain per line.
Pi-hole blocks subdomains of listed domains too.

Categories:
- ellison-media.txt — Skydance/Ellison media properties (CBS News, CNN, The Free Press, Paramount+, HBO Max)
- israeli-owned-services.txt — Israeli-founded or Israeli-headquartered online services
- blocklist.txt — both combined

Criteria: ownership/headquarters/founding, documented per entry before publishing.
Not based on religion or ethnicity of owners. Keep BDS targets (companies complicit regardless of origin) in a separate list so the criteria stay clear.

Use: host blocklist.txt at a public raw URL (GitHub/Gitea/your own server), add that URL in Pi-hole > Lists > Add blocklist, then Tools > Update Gravity.
Warning: blocking service domains (Wix, Fiverr, Taboola, Outbrain, AppsFlyer) can break unrelated websites that embed them. That is the point for trackers, but expect some breakage.

Expanded Dec 23, 2026:
- israeli-owned-services.txt now includes Playtika, Mobileye, JFrog, SolarEdge, Teva, Elementor, Overwolf, Artlist, Cellebrite, eToro, MyHeritage, Lightricks/Facetune, SodaStream, AHAVA, Sabon, Moroccanoil, IL MAKIAGE, Radware, Imperva, Wiz, OrCam, Gett, Moovit, Powtoon, Hometalk, JoyTunes, Nexar.
- israeli-founded-foreign-owned.txt — Waze (Google), Viber (Rakuten), Lemonade (US public). Optional stricter tier, not in blocklist.txt.
- bds-targets.txt — BDS priority/pressure targets by complicity, not ownership. Optional, not in blocklist.txt. Blocking Google/Microsoft/Amazon/Xbox breaks major services.
- Note: CyberArk became a Palo Alto Networks subsidiary Feb 2026; Wiz acquired by Google 2026. Ownership changes — recheck before publishing.
- optional-tiers.txt — founded-foreign-owned + BDS targets combined, for people who want the stricter version without the core.
- everything.txt — core + optional tiers, all of it. Expect major breakage (Google/Microsoft/Amazon/Xbox blocked).
Core blocklist.txt stays the default recommendation.

Name: Sumud (صمود) — steadfastness, staying rooted and refusing to be moved.
Repo name: sumud-list. Mirror on Gitea at darkness.services.
