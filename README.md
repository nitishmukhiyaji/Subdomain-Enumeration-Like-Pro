```markdown
<div align="center">

# 🔎 Subdomain Enumeration Mastery

### Discover More Assets. Expand Your Attack Surface. Hunt Like a Pro.

<img src="banner.png" width="100%" alt="Subdomain Enumeration Banner">

<br>

![GitHub Repo stars](https://img.shields.io/github/stars/nitishmukhiyaji/subdomain-enumeration-mastery?style=for-the-badge)
![GitHub forks](https://img.shields.io/github/forks/nitishmukhiyaji/subdomain-enumeration-mastery?style=for-the-badge)
![GitHub Repo Size](https://img.shields.io/github/repo-size/nitishmukhiyaji/subdomain-enumeration-mastery?style=for-the-badge)
![GitHub last commit](https://img.shields.io/github/last-commit/nitishmukhiyaji/subdomain-enumeration-mastery?style=for-the-badge)
![Cyber Security](https://img.shields.io/badge/Cyber-Security-00ff00?style=for-the-badge)
![Bug Bounty](https://img.shields.io/badge/Bug-Bounty-orange?style=for-the-badge)
![Recon](https://img.shields.io/badge/Recon-Professional-blue?style=for-the-badge)

<h3>🚀 A Complete Practical Guide to Modern Subdomain Enumeration</h3>

<p>
Passive Recon • Active Recon • DNS Brute Force • Automation • Bug Bounty • Red Teaming
</p>

</div>

---

# 📖 Introduction

Every successful bug bounty engagement starts long before discovering the first vulnerability—it starts with **Reconnaissance**.

One of the most important reconnaissance skills is **Subdomain Enumeration**.

The larger your attack surface, the greater your chances of finding:

- Development Servers
- Forgotten Assets
- Staging Environments
- Admin Panels
- Internal APIs
- Backup Servers
- Misconfigured Applications
- Legacy Infrastructure

This repository documents my personal reconnaissance methodology for discovering hidden assets efficiently and systematically.

The workflow is based on a layered approach rather than relying on a single tool. It combines passive intelligence gathering, active enumeration, DNS brute forcing, permutation generation, live host validation, and automation into one repeatable process.

---

# 🎯 Repository Goals

This project was created to help security enthusiasts learn professional reconnaissance techniques.

After completing this guide you will understand:

✅ ASN Discovery

✅ IP Range Collection

✅ Reverse DNS Enumeration

✅ Passive Enumeration

✅ Active Enumeration

✅ DNS Brute Force

✅ Certificate Transparency

✅ Permutation Discovery

✅ Live Host Validation

✅ Technology Fingerprinting

✅ Recon Automation

✅ Continuous Monitoring

---

# 👨‍💻 Who Should Read This?

This repository is designed for:

- Cyber Security Students
- Ethical Hackers
- Bug Bounty Hunters
- Penetration Testers
- Red Team Operators
- OSINT Researchers
- Security Researchers
- Anyone interested in Web Reconnaissance

---

# 📚 Table of Contents

- ASN & IP Range Discovery
- Passive Subdomain Enumeration
- Active Subdomain Enumeration
- DNS Brute Force
- Permutation Scanning
- Resolving Live Hosts
- HTTP Probing
- Technology Fingerprinting
- Continuous Monitoring
- Automation Script
- Subfinder Cheat Sheet
- Best Practices
- References
- Author

---

# 🛠️ Tools Covered

| Category | Tools |
|-----------|-------|
| Passive Enumeration | Subfinder |
| Passive Enumeration | Assetfinder |
| Passive Enumeration | Amass |
| Certificate Transparency | crt.sh |
| DNS Resolution | dnsx |
| DNS Brute Force | Gobuster |
| DNS Fuzzing | FFUF |
| DNS Brute Force | PureDNS |
| HTTP Probing | httpx |
| Port Scanning | Naabu |
| Vulnerability Scanner | Nuclei |
| Permutation Engine | Altdns |
| Permutation Engine | Gotator |
| Network Intelligence | Whois |
| Network Mapping | MapCIDR |

---

# 🗂 Repository Structure

```

Subdomain-Enumeration-Mastery
│
├── README.md
├── banner.png
├── images/
│
├── scripts/
│      recon.sh
│      monitor_new_subdomains.sh
│
├── cheatsheets/
│
├── resources/
│
└── LICENSE

```

---

# ⚡ Recon Workflow

```

Target

↓

ASN Discovery

↓

IP Range Collection

↓

Passive Enumeration

↓

Active Enumeration

↓

DNS Resolution

↓

HTTP Probing

↓

Technology Detection

↓

Permutation Generation

↓

Live Validation

↓

Continuous Monitoring

↓

Bug Hunting

```

---
```
````markdown
# 🌐 1. ASN & IP Range Discovery

Before searching for subdomains, it's important to understand the infrastructure owned by the target organization.

Identifying the organization's **Autonomous System Number (ASN)** allows you to enumerate its registered IP ranges, discover hidden infrastructure, and expand your attack surface.

---

## Step 1 — Find the ASN

Search the organization's name on:

- https://bgp.he.net
- RIPE
- Hurricane Electric

This reveals:

- ASN Number
- Registered Networks
- Upstream Providers
- IP Prefixes

---

## Step 2 — Extract IP Ranges

After identifying the ASN, collect all associated CIDR ranges.

Example:

```bash
apt install whois

whois -h whois.radb.net -- '-i origin ASXXXX' \
| grep -Eo "([0-9.]+){4}/[0-9]+" \
| uniq > ip_ranges.txt
```

---

## Step 3 — Reverse DNS Enumeration

Convert the CIDR ranges into individual IP addresses and resolve PTR records.

```bash
cat ip_ranges.txt \
| mapcidr -silent \
| dnsx -ptr -resp-only \
-o ptr_records.txt
```

This technique often discovers hosts that traditional passive enumeration completely misses.

---

# 🔍 2. Passive Subdomain Enumeration

Passive Enumeration collects subdomains **without directly interacting with the target infrastructure**.

Instead, it gathers data from:

- Certificate Transparency Logs
- Search Engines
- OSINT Sources
- Public Databases
- Security Datasets

Passive Recon is:

✅ Fast

✅ Safe

✅ Low Noise

✅ Highly Recommended

---

## Recommended Passive Tools

### 🔹 Subfinder

ProjectDiscovery's Subfinder is one of the fastest passive enumeration tools.

```bash
subfinder -d example.com -all -recursive
```

Useful Options

```bash
subfinder -d example.com -silent

subfinder -d example.com -all

subfinder -recursive

subfinder -o output.txt
```

---

### 🔹 Assetfinder

```bash
assetfinder --subs-only example.com
```

Very useful for discovering additional assets that may not appear in other tools.

---

### 🔹 Amass (Passive Mode)

```bash
amass enum -passive -d example.com
```

Amass aggregates information from dozens of passive sources.

---

### 🔹 crt.sh

Certificate Transparency logs frequently reveal:

- Wildcard Certificates
- Internal APIs
- Forgotten Services
- Staging Assets

Example:

```bash
curl -s "https://crt.sh/?q=%25.example.com&output=json" \
| jq -r '.[].name_value' \
| sed 's/\*\.//g' \
| sort -u
```

---

## Merge Everything

Always combine every source before moving forward.

```bash
cat *.txt | sort -u > all_subdomains.txt
```

---

## Resolve Live Hosts

```bash
cat all_subdomains.txt \
| dnsx -resp \
-o resolved.txt
```

---

## Hunt Interesting Keywords

Interesting keywords often indicate higher-value targets.

Examples:

- admin
- api
- dev
- test
- stage
- backup
- old
- internal

```bash
grep -Ei "admin|api|dev|test|stage|backup"
```

---

## Technology Fingerprinting

Identify technologies running behind each host.

```bash
httpx \
-tech-detect \
-title \
-status-code
```

---

# 🚀 3. Active Subdomain Enumeration

Unlike passive enumeration, active enumeration directly interacts with DNS infrastructure.

It is noisier but often discovers:

- Hidden Hosts
- Internal Naming Schemes
- Newly Created Assets
- Non-public Infrastructure

---

## Gobuster DNS

```bash
gobuster dns \
-d example.com \
-w subdomains.txt
```

---

## FFUF DNS Fuzzing

```bash
ffuf \
-u https://FUZZ.example.com \
-w subdomains.txt
```

---

## PureDNS

Fast brute-force enumeration with trusted resolvers.

```bash
puredns bruteforce \
wordlist.txt \
example.com
```

---

## Verify Results

Always resolve discovered hosts before continuing.

```bash
dnsx

httpx

naabu
```

These tools help verify:

- DNS Records
- Live Hosts
- Open Ports
- HTTP Services

---

## 🎯 Key Takeaway

Never depend on a single enumeration tool.

Professional reconnaissance combines:

- Passive Enumeration
- Active Enumeration
- Certificate Transparency
- DNS Resolution
- HTTP Probing

Stacking multiple techniques together consistently produces better coverage and increases the chances of discovering overlooked attack surface.
````

````markdown
# 🔥 4. Permutation Scanning — The Hidden Gold

Finding subdomains is only the beginning.

Professional bug bounty hunters don't stop after passive and active enumeration.

They generate **intelligent permutations** based on the assets they've already discovered.

Example:

```
api.example.com

↓

api-dev.example.com

↓

api-test.example.com

↓

dev-api.example.com

↓

api-v2.example.com

↓

staging-api.example.com
```

These subdomains frequently contain:

- 🚀 Newly Deployed Services
- 🧪 Testing Environments
- 🔐 Internal Applications
- 📦 Development APIs
- 🏗 Staging Infrastructure

---

## Altdns

Generate smart permutations from discovered hosts.

```bash
altdns \
-i live_subs.txt \
-w words.txt \
-o permutations.txt \
-r \
-s resolved_permutations.txt
```

---

## Gotator

A powerful permutation engine capable of generating thousands of meaningful variations.

```bash
gotator \
-sub live_subs.txt \
-perm words.txt \
-depth 2 \
-numbers 3 \
-md \
| dnsx -silent
```

---

## Why Permutation Scanning?

Many production systems never appear in:

- crt.sh
- Search Engines
- Passive Sources
- DNS Wordlists

Permutation scanning often uncovers these hidden assets.

---

# 🌍 5. Resolving & Probing Live Hosts

After collecting thousands of subdomains, identify which ones are actually alive.

---

## Resolve DNS Records

```bash
cat all_subdomains.txt \
| puredns resolve
```

---

## Probe HTTP Services

```bash
httpx \
-title \
-status-code \
-ip \
-location
```

This provides:

- HTTP Status
- Redirects
- Server Title
- IP Address
- Technologies

---

## Full Port Scan

```bash
naabu \
-p 1-65535 \
| httpx
```

This workflow helps identify:

- Hidden Web Servers
- Non-Standard Ports
- Admin Panels
- Internal Services

---

# 🛰 Continuous Monitoring

Recon is not a one-time activity.

Organizations continuously deploy:

- New Applications
- New APIs
- Cloud Services
- Development Servers

Continuous monitoring helps discover these changes before anyone else.

---

## Automated Daily Monitoring

A simple monitoring script can:

✔ Enumerate today's subdomains

✔ Compare yesterday's results

✔ Identify newly created assets

✔ Probe live hosts

✔ Trigger vulnerability scans

---

Example Workflow

```text
Today's Enumeration

↓

Compare with Yesterday

↓

Identify New Hosts

↓

HTTP Probe

↓

Run Nuclei

↓

Notify Yourself
```

---

## Schedule with Cron

Run your monitoring script automatically every day.

```bash
crontab -e
```

Example:

```bash
0 9 * * * /path/to/monitor_new_subdomains.sh
```

---

# 🤖 Recon Automation

Instead of running every tool manually, automate the entire workflow.

The automation pipeline performs:

✅ Passive Enumeration

✅ Merge Results

✅ Remove Duplicates

✅ DNS Resolution

✅ HTTP Probing

✅ Permutation Generation

Everything is organized automatically into a clean directory structure.

Example:

```text
recon/

└── example.com/

    ├── subfinder.txt

    ├── amass.txt

    ├── crtsh.txt

    ├── all_subdomains.txt

    ├── live_hosts.txt

    ├── permutations.txt

    └── final_results.txt
```

---

## Why Automate Recon?

Automation provides:

- Faster Recon
- Better Coverage
- Less Manual Work
- Consistent Results
- Easier Repeatability

Professional hunters automate repetitive tasks and spend more time analyzing interesting findings instead of running commands manually.

---

## 💡 Pro Tips

✔ Always combine multiple tools.

✔ Never trust a single data source.

✔ Validate every result.

✔ Monitor targets continuously.

✔ Keep your workflow automated.

✔ Organize every scan into separate project folders.

✔ Document every discovery for future engagements.

---

> **Remember:** Great recon is not about running the most tools—it's about combining the right techniques into a repeatable, efficient workflow.
````

````markdown
# 📚 Subfinder Cheat Sheet

Subfinder is one of the fastest and most reliable passive subdomain enumeration tools developed by ProjectDiscovery.

---

## Basic Usage

```bash
subfinder -d example.com
```

Perform a basic passive scan.

---

## Silent Mode

```bash
subfinder -d example.com -silent
```

Returns only discovered subdomains.

---

## Save Output

```bash
subfinder -d example.com -o subdomains.txt
```

Save results into a file.

---

## Multiple Targets

```bash
subfinder -dL domains.txt
```

Enumerate multiple domains at once.

---

## Recursive Enumeration

```bash
subfinder -d example.com -recursive
```

Discover deeper levels of subdomains.

---

## Use All Sources

```bash
subfinder -d example.com -all
```

Queries every available passive source.

---

## JSON Output

```bash
subfinder -d example.com -oJ
```

Export results in JSON format.

---

## Resolve with IP

```bash
subfinder -d example.com -active -oI
```

Resolve discovered hosts and include IP addresses.

---

## Rate Limiting

```bash
subfinder -d example.com -rl 5
```

Limit requests per second.

---

## List Available Sources

```bash
subfinder -ls
```

Display all supported passive data sources.

---

## Use Specific Sources

```bash
subfinder -d example.com -s github,certsh
```

Query only selected providers.

---

## Exclude Sources

```bash
subfinder -d example.com -es alienvault
```

Exclude unwanted providers.

---

## Pipeline Examples

```bash
subfinder -d example.com -silent | httpx -silent
```

```bash
subfinder -d example.com -silent | dnsx -silent
```

```bash
subfinder -d example.com -silent | httpx | nuclei -t templates/
```

---

# 🧠 Best Practices

- Always combine multiple enumeration tools.
- Never rely on a single passive source.
- Remove duplicate results before validation.
- Validate DNS records before HTTP probing.
- Automate repetitive reconnaissance tasks.
- Monitor targets regularly for newly deployed assets.
- Organize results into structured project directories.
- Keep detailed notes during every engagement.

---

# 🎯 Final Thoughts

Subdomain Enumeration is not a single command—it's a **layered reconnaissance methodology**.

The strongest results come from combining:

- Passive Enumeration
- Active Enumeration
- Certificate Transparency
- DNS Brute Forcing
- HTTP Probing
- Technology Fingerprinting
- Permutation Scanning
- Continuous Monitoring
- Automation

The objective isn't to run more tools—it's to build a repeatable workflow that consistently uncovers hidden attack surface.

> **Recon wins bug bounties. Better recon finds better vulnerabilities.**

---

# 📖 Read the Full Article

**Medium Article**

🔗 https://medium.com/@nitishmukhiya/subdomain-enumeration-mastery-subdomain-enumeration-like-pro-5ab2c934c880

---

# 👨‍💻 About the Author

## Nitish Mukhiya

Security Researcher • Bug Bounty Hunter • Cyber Security Learner

Currently focused on:

- Web Application Security
- Bug Bounty Hunting
- Recon Automation
- Offensive Security
- PortSwigger Web Security Academy

---

# 🌐 Connect With Me

<p align="center">

<a href="https://github.com/nitishmukhiyaji">
<img src="https://img.shields.io/badge/GitHub-nitishmukhiyaji-181717?style=for-the-badge&logo=github">
</a>

<a href="https://linkedin.com/in/nitishmukhiya">
<img src="https://img.shields.io/badge/LinkedIn-Nitish%20Mukhiya-0077B5?style=for-the-badge&logo=linkedin">
</a>

<a href="https://medium.com/@nitishmukhiya">
<img src="https://img.shields.io/badge/Medium-Articles-12100E?style=for-the-badge&logo=medium">
</a>

<a href="https://x.com/nitishmukhiyaj">
<img src="https://img.shields.io/badge/X-@NITISHMUKHIYAJ-000000?style=for-the-badge&logo=x">
</a>

</p>

---

# ⭐ Support the Project

If you found this repository useful:

⭐ Star the repository

🍴 Fork it

📝 Share it with the cybersecurity community

🤝 Contribute improvements

Every contribution helps make this resource better for everyone.

---

# ⚠️ Disclaimer

This repository is intended **for educational and authorized security testing only**.

Always perform reconnaissance and security testing **only on systems you own or have explicit permission to assess**.

The author is not responsible for any misuse of the information provided.

---

<div align="center">

## ❤️ Happy Hunting!

### Made with ☕ and ❤️ by **Nitish Mukhiya**

**If this repository helped you, don't forget to ⭐ Star it!**

</div>
````
