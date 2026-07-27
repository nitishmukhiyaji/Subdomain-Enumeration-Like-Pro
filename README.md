Subdomain Enumeration Mastery : Subdomain Enumeration Like Pro

A practical, step-by-step methodology for bug bounty hunters and security researchers


Introduction
Every successful bug bounty hunt starts long before you find your first vulnerability — it starts with reconnaissance. And at the heart of recon lies one critical skill: subdomain enumeration.

Why does this matter so much? Because the larger your attack surface, the higher your chances of finding something interesting. A forgotten staging server, an old API endpoint, or a misconfigured admin panel sitting on some obscure subdomain can often be the difference between a duplicate report and a critical finding.

In this article, I’ll walk you through my personal subdomain enumeration workflow — from ASN discovery all the way to setting up continuous monitoring for new subdomains. This is the exact process I use, broken down step by step so you can replicate it on your own targets (with proper authorization, of course).

⚠️ Disclaimer: Everything below should only be performed against targets you own or have explicit permission to test (bug bounty programs, CTFs, authorized pentests). Unauthorized scanning of systems you don’t have permission to test is illegal.

Table of Contents
ASN & IP Range Discovery
Passive Subdomain Enumeration
Active Subdomain Enumeration
Permutation Scanning — The Hidden Gold
Resolving & Probing Live Hosts
Continuous Monitoring Setup
Putting It All Together: One Script to Rule Them All
Subfinder Cheat Sheet
Final Thoughts
1. ASN & IP Range Discovery
Before hunting for subdomains, it helps to understand the network infrastructure your target owns. This starts with finding their ASN (Autonomous System Number).

Step 1.1 — Find the ASN
Head over to bgp.he.net and search for your target’s organization name. This will show you the ASN(s) associated with the company.

Step 1.2 — Extract IP ranges from that ASN
Once you have the ASN, use whois to pull all the IP ranges (CIDR blocks) registered under it:

bash

apt-get install whois
whois -h whois.radb.net -- '-i origin AS8983' | grep -Eo "([0-9.]+){4}/[0-9]+" | uniq -u > ip_ranges.txt
Step 1.3 — Convert IP ranges into PTR records
Feed those ranges into mapcidr (to expand CIDRs into individual IPs) and pipe into dnsx to grab reverse DNS (PTR) records — this can reveal hostnames tied to those IPs:

bash

cat ip_ranges.txt | mapcidr -silent | dnsx -ptr -resp-only -o ptr_records.txt
This step is often skipped by beginners, but it’s a great way to uncover infrastructure that passive sources like crt.sh might miss entirely.

2. Passive Subdomain Enumeration
Passive enumeration means gathering subdomains without directly touching the target’s servers — instead relying on third-party data sources like certificate transparency logs, search engines, and OSINT aggregators. This is the safest and usually the first step of any engagement.

Step 2.1 — Subfinder (the workhorse)
bash

subfinder -d bbc.com -all -v -o subdomain.txt
You can also chain it with other tools:

bash

subfinder -d company.com -silent | assetfinder --subs-only bbc.com
subfinder -d example.com -recursive -o recursive_subs.txt
subfinder -d example.com -silent | httpx -silent | tee live_hosts.txt
Step 2.2 — Sublist3r
bash

sublist3r -d bbc.com -v -b -o subdomain.txt
Step 2.3 — Assetfinder
bash

assetfinder -subs-only bbc.com
Step 2.4 — Amass (passive mode)
bash

amass enum -passive -d bbc.com -o subdomain.txt
Step 2.5 — crt.sh (Certificate Transparency logs)
Certificate Transparency logs are a goldmine — every SSL certificate ever issued for a domain gets logged publicly.

bash

curl -s "https://crt.sh/?q=%.bbc.com&output=json" | \
jq -r '.[].name_value' | \
sed 's/\*\.//g' | \
sort -u >> passive_subs.txt
Step 2.6 — Merge and deduplicate
bash

cat passive_subs.txt amass_passive.txt | sort -u > all_passive.txt
Step 2.7 — Resolve and check what’s alive
bash

cat live.txt | dnsx -resp -a -cname -o live_subs.txt
Step 2.8 — Hunt for interesting keywords
Certain subdomain names are statistically more likely to be juicy targets — dev environments, staging servers, admin panels, and old backups:

bash

cat live.txt | grep -E "dev|staging|test|admin|api|old|backup"
Step 2.9 — Quick vulnerability scan with Nuclei
bash

echo "https://dataroom.bx.tech" | nuclei -t /home/kali/nuclei-templates/ -severity high,critical,medium,low
Step 2.10 — Technology fingerprinting
Understanding what’s running on each live host (CMS, frameworks, servers) helps you prioritize targets and pick relevant attack vectors:

bash

cat live_subdomains.txt | httpx -silent -tech-detect -title -status-code -o tech_results.txt
3. Active Subdomain Enumeration
While passive recon relies on external data, active enumeration directly probes DNS servers with brute-force wordlists. It’s noisier but often surfaces subdomains that never appear in any public dataset.

Step 3.1 — Gobuster DNS brute-force
bash

gobuster dns --domain bbc.com \
  -w ~/wordlist/SecLists/Discovery/DNS/subdomains-top1million-110000.txt \
  --resolver 8.8.8.8 --timeout 5s -t 5 -o subdomain.txt
You can swap in different wordlists for broader coverage:

Download the Medium App
bash

gobuster dns --domain bbc.com \
  -w ~/wordlist/SecLists/Discovery/DNS/shubs-subdomains.txt \
  --resolver 8.8.8.8 --timeout 5s -t 5 -o subdomain.txt
Step 3.2 — FFUF for subdomain fuzzing
bash

ffuf -w ~/wordlist/SecLists/Discovery/DNS/n0kovo_subdomains.txt \
  -v -u https://FUZZ.bbc.com \
  -mc 200,300,303,302,403,404 -c -o fuzzsubdomain.txt
Step 3.3 — Puredns bruteforce (fast, resolver-backed)
bash

puredns bruteforce /home/kali/recon/n0kovo_subdomains_huge.txt anduril.com \
  -r /home/kali/recon/resolvers.txt -w brute_sub.txt
Step 3.4 — Double-check with crt.sh again
bash

curl -s https://crt.sh/\?q\=%25.bbc.com\&output\=json | jq -r '.[].name_value' | sort -u
Step 3.5 — Resolve everything you’ve found
bash

cat subdomain.txt | dnsx -resp -o resolved.txt
Step 3.6 — Amass active + brute-force mode
bash

amass enum -active -brute -d bbc.com -o subdomain.txt
4. Permutation Scanning — The Hidden Gold
This is where a lot of hunters strike gold. Permutation scanning takes known subdomains and generates intelligent variations (e.g., dev-api, api-v2, staging2) that a standard wordlist would never guess.

Step 4.1 — Altdns
bash

altdns -i live_subs.txt \
  -w ~/wordlist/SecLists/Discovery/DNS/words.txt \
  -o permutations_output.txt \
  -r -s permuted_resolved.txt
Step 4.2 — Gotator (more advanced permutation engine)
bash

gotator -sub live_subs.txt \
  -perm ~/wordlist/SecLists/Discovery/DNS/raw \
  -depth 2 -numbers 3 -md | dnsx -silent -o permuted_live.txt
The idea here: if you already found api.bbc.com and dev.bbc.com, permutation tools will try combinations like api-dev.bbc.com, dev-api.bbc.com, api2.bbc.com, and so on — surfacing hosts that manual brute-forcing would miss.

5. Resolving & Probing Live Hosts
Once you have a large pool of subdomains, the next step is figuring out which ones are actually alive, and what’s running on them.

bash

cat subfindersubs.txt | puredns resolve | tee subfinder_resolver.txt
cat subfinder_resolver.txt | httpx -title -status-code -ip -location | tee subfinder_resolve_metadata.txt
cat subdomain.txt | naabu -p 1-65535 | httpx -status-code -location -ip -title | tee full_httpmetadata.txt
Here’s what’s happening in each command:

puredns resolve — validates which subdomains actually have DNS records
httpx — checks HTTP status, page title, IP, and geolocation for each live host
naabu — performs full port scanning (1–65535) before handing results to httpx for web probing
6. Continuous Monitoring Setup
Subdomains change constantly — new ones get spun up, old ones get decommissioned. Manually re-running recon every day isn’t scalable, so automating detection of new subdomains is a huge advantage.

Here’s a simple bash script that compares today’s subdomain list against yesterday’s, and automatically scans anything new:

bash

#!/bin/bash
# monitor_new_subdomains.sh
# Runs daily via cron — detects new subdomains automatically
TARGET="example.com"
DATE=$(date +%Y%m%d)
PREV_DATE=$(date -d "yesterday" +%Y%m%d)
# Find today's subdomains
subfinder -d $TARGET -all -silent -o "subs_$DATE.txt"
# Compare with yesterday's list
if [ -f "subs_$PREV_DATE.txt" ]; then
  NEW_SUBS=$(comm -13 \
    <(sort "subs_$PREV_DATE.txt") \
    <(sort "subs_$DATE.txt"))
  if [ ! -z "$NEW_SUBS" ]; then
    echo "🚨 NEW SUBDOMAINS FOUND!"
    echo "$NEW_SUBS"
    # Immediately check if they're live
    echo "$NEW_SUBS" | httpx -silent > "new_live_$DATE.txt"
    # Run a vulnerability scan
    cat "new_live_$DATE.txt" | \
      nuclei -severity medium,high,critical \
      -o "new_vulns_$DATE.txt"
  fi
fi
Step 6.1 — Schedule it with cron
bash

crontab -e
# Add this line to run daily at 9 AM:
0 9 * * * /path/to/monitor_new_subdomains.sh
Now you have a lightweight, self-running recon pipeline that alerts you the moment new attack surface appears — often the fastest way to beat other hunters to a freshly deployed (and potentially misconfigured) subdomain.

7. Putting It All Together: One Script to Rule Them All
Instead of running each tool manually, here’s a consolidated script that automates the entire passive → permutation pipeline:

bash

#!/bin/bash
DOMAIN=$1
OUTPUT_DIR="recon/$DOMAIN"
mkdir -p $OUTPUT_DIR
echo "[*] Starting passive enumeration for $DOMAIN"
subfinder -d $DOMAIN -all -recursive -silent -o $OUTPUT_DIR/subfinder.txt
amass enum -passive -d $DOMAIN -o $OUTPUT_DIR/amass.txt
curl -s "https://crt.sh/?q=%.$DOMAIN&output=json" | \
  jq -r '.[].name_value' | sed 's/\*\.//g' | \
  sort -u > $OUTPUT_DIR/crtsh.txt
echo "[*] Combining results"
cat $OUTPUT_DIR/*.txt | sort -u > $OUTPUT_DIR/all_subs.txt
echo "[*] Resolving live subdomains"
cat $OUTPUT_DIR/all_subs.txt | dnsx -resp -silent -o $OUTPUT_DIR/live_subs.txt
echo "[*] Running permutations"
altdns -i $OUTPUT_DIR/live_subs.txt \
  -w ~/tools/altdns/words.txt \
  -o $OUTPUT_DIR/permuted.txt \
  -r -s $OUTPUT_DIR/permuted_live.txt
echo "[+] Done. Total live subdomains: $(wc -l < $OUTPUT_DIR/live_subs.txt)"
How to run it:
bash

nano recon.sh
# paste the script above, save and exit
chmod +x recon.sh
./recon.sh bbc.com
And just like that — 💥 boom, a fully organized recon directory with passive results, live subdomains, and permutation scans, all in one run.

8. Subfinder Cheat Sheet
Since Subfinder is the backbone of most passive recon workflows, here’s a quick reference for the flags you’ll use most often:

Basic usage

bash

subfinder -d example.com                    # Basic scan
subfinder -d example.com -silent            # Clean output
subfinder -d example.com -o out.txt         # Save to file
subfinder -dL domains.txt                   # Multiple domains
Advanced usage

bash

subfinder -d example.com -all              # Use all sources
subfinder -d example.com -recursive        # Recursive enumeration
subfinder -d example.com -active -oI       # Resolve with IPs
subfinder -d example.com -oJ               # JSON output
subfinder -d example.com -rl 5             # Rate limit requests
Managing sources

bash

subfinder -ls                              # List all sources
subfinder -d example.com -s github,certsh  # Use specific sources
subfinder -d example.com -es alienvault    # Exclude a source
Pipeline combos

bash

subfinder -d example.com -silent | httpx -silent
subfinder -d example.com -silent | httpx | nuclei -t templates/
subfinder -d example.com -silent | dnsx -silent
9. Final Thoughts
Subdomain enumeration isn’t a one-and-done task — it’s a layered process. Passive recon gets you quick, low-noise wins. Active brute-forcing digs deeper. Permutation scanning finds the hidden gems that everyone else misses. And continuous monitoring keeps you ahead of the curve as infrastructure changes.

The real skill isn’t memorizing tool flags — it’s understanding why each layer matters and stacking them together into a repeatable pipeline. Automate the boring parts, and spend your actual brainpower on manually investigating whatever interesting subdomains pop out the other end.

Happy hunting, and stay ethical out there. 🎯

👤 About the Author
Nitish Mukhiya is a security researcher and bug bounty hunter focused on web application security, currently sharpening his skills through PortSwigger’s Web Security Academy.

Connect:

🐦 Twitter/X — @NITISHMUKHIYAJ
💼 LinkedIn — linkedin.com/in/nitishmukhiya
💻 GitHub — github.com/nitishmukhiyaji
✍️ Medium — medium.com/@nitishmukhiya
🌐 Portfolio — portfolio-livid-iota-e4saycgr44.vercel.app
