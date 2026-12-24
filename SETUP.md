# Publishing the Sumud List

## 1. GitHub repo (primary)

On github.com: New repository, name e.g. `sumud-list`, Public, no README (you have one).

On your machine, in this folder:

```bash
git init
git add .
git commit -m "Core 57 + optional tiers blocklists"
git branch -M main
git remote add origin https://github.com/YOURNAME/sumud-list.git
git push -u origin main
```

Raw URLs people subscribe to (replace YOURNAME):

- Core: `https://raw.githubusercontent.com/YOURNAME/sumud-list/main/blocklist.txt`
- Optional: `https://raw.githubusercontent.com/YOURNAME/sumud-list/main/optional-tiers.txt`
- Everything: `https://raw.githubusercontent.com/YOURNAME/sumud-list/main/everything.txt`
- uBlock versions: same URLs with `-ublock.txt` instead of `.txt`

Every `git push` updates subscribers on their next gravity/filter refresh. No release process needed.

## 2. Gitea mirror on darkness.services

Two ways, pick one:

**A. Gitea pulls from GitHub (mirror stays current by itself)**
In your Gitea: + > New Migration > GitHub, paste the repo URL, check "This repository will be a mirror". Gitea re-syncs on its schedule (default 8h, adjustable in repo Settings > Mirror Settings). If GitHub ever removes the repo, your mirror keeps serving the last copy.

**B. You push to both (GitHub and Gitea both primary)**
```bash
git remote add gitea https://git.darkness.services/YOURNAME/sumud-list.git
git push origin main
git push gitea main
```
Or one command for both:
```bash
git remote set-url --add --push origin https://github.com/YOURNAME/sumud-list.git
git remote set-url --add --push origin https://git.darkness.services/YOURNAME/sumud-list.git
git push origin main   # pushes to both
```

Gitea raw URL format:
`https://git.darkness.services/YOURNAME/sumud-list/raw/branch/main/blocklist.txt`

List both URLs in the README so subscribers can switch if one disappears.

## 3. Using the list, by service

### Pi-hole (v6)
Lists > paste raw URL in Address > Add blocklist > Tools > Update Gravity.
CLI: `pihole -g`

### AdGuard Home
Filters > DNS blocklists > Add blocklist > Add a custom list > name + raw URL > Save.

### AdGuard app (Windows/Mac/Android/iOS)
Settings > Filters > Custom filters > Add custom filter > paste the `-ublock.txt` URL.

### uBlock Origin (browser)
Dashboard > Filter lists > scroll to Custom > Import > paste the `-ublock.txt` URL > Apply changes.
The `-ublock.txt` files use `||domain^` syntax, which also blocks subdomains.

### Brave
Settings > Shields > Content filtering > Add custom filter list > paste `-ublock.txt` URL.

### NextDNS
No custom list URL support. Workaround: Denylist tab, add domains by hand (57 is tedious but one-time), or use their built-in lists only. This is NextDNS's main limitation for custom lists.

### Control D
Custom Rules > add domains, or use their folder import. Paid plans allow bulk import.

### pfBlockerNG (pfSense)
Firewall > pfBlockerNG > DNSBL > DNSBL Groups > Add > paste raw URL as a feed, format "Auto".

### OPNsense
Services > Unbound DNS > Blocklist > add raw URL as a blocklist source.

### Technitium DNS
Settings > Blocking > Block List URLs > add raw URL.

### dnsmasq / router firmware (OpenWrt adblock)
OpenWrt: Services > Adblock > add custom feed URL. Plain dnsmasq: convert each line to `address=/domain/0.0.0.0`:
```bash
sed 's|.*|address=/&/0.0.0.0|' blocklist.txt > dnsmasq.conf
```

### Hosts file (single computer, no DNS server)
```bash
sed 's/^/0.0.0.0 /' blocklist.txt >> /etc/hosts   # Linux/Mac, needs sudo
```
Windows: `C:\Windows\System32\drivers\etc\hosts`, same format, edit as Administrator.

### Android phone without a home DNS
Private DNS (Settings > Network > Private DNS) only takes a hostname, not a list. Options: AdGuard app with custom filter (above), or point the phone at your Pi-hole over Tailscale/Headscale when that is running.

## 4. Maintaining it

- One domain per line, lowercase, no `www.`, no paths. Pi-hole blocks subdomains automatically.
- After editing category files, regenerate the combined files:
```bash
cat ellison-media.txt israeli-owned-services.txt | grep -v '^#' | grep -v '^$' | sort -u > blocklist.txt
cat israeli-founded-foreign-owned.txt bds-targets.txt | grep -v '^#' | grep -v '^$' | sort -u > optional-tiers.txt
cat blocklist.txt optional-tiers.txt | sort -u > everything.txt
for f in blocklist optional-tiers everything; do sed 's/^/||/; s/$/^/' $f.txt > $f-ublock.txt; done
```
- Add a dated source note in the README for each company (HQ/founding + where you verified it). Ownership changes; recheck yearly.
- If a domain breaks something important for subscribers, they whitelist it locally; you do not need to remove it unless the criteria no longer fit.
