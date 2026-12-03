<p align="center">
  <img src="https://clone-ddos.org/img/brand/clone-ddos-banner-1280x640.jpg" alt="clone-DDOS — passive intrusion detection network" width="100%">
</p>

# clone-DDOS

**clone-DDOS is a passive intrusion detection network.** Probes spread across Europe, North America and Asia record every unsolicited connection attempt they receive — port scans, brute-force logins, exploit attempts — and identify the IP addresses, networks (ASNs) and countries behind them.

Everything the probes see is published on **[clone-ddos.org](https://clone-ddos.org)**: a live attack map, public profiles for every network, and free blocklists you can load into your own firewall.

---

## What is it for?

- **See who is scanning the internet right now** — live map, 24-hour and 5-day views, attack volume per hour, top countries and top networks.
- **Check an IP, a network or a country** — every ASN, country and /24 block seen by the probes has a public profile: activity, targeted ports, history.
- **Protect your own servers** — build a blocklist from the probes' observations and let your firewall drop the attackers before they reach you.
- **Keep an eye on the networks that matter to you** — weekly summary and immediate alert when a network or country you follow suddenly becomes more active.
- **Understand what is going on** — articles on commercial scanners, botnets and hostile networks, written from the probes' data.

The probes do not run any service of their own: whatever reaches them is unsolicited by definition. An IP is reported once it has been banned for repeated unsolicited connection attempts.

## How to use it

### 1. Browse — no account needed
Open **[clone-ddos.org](https://clone-ddos.org)**:
- **live** → global overview and **activity** (bans per period, top 10 countries and ASNs, click to filter);
- **attack** → the map (live / 24 h / 5 days);
- **networks (ASN)**, **countries**, **/24 blocks** → public profiles;
- **articles** → analyses.

Available in English, French, German, Italian and Spanish.

### 2. Create a free account — just an email address
Click **sign up**, enter your email address and confirm the link you receive. No password, no probe, no server required.

After confirming, a short **guided tour** shows what your account offers, and you choose what to receive:

| Email list | Content | Frequency |
|---|---|---|
| New articles | Analyses published on clone-ddos.org | 1–2 a month |
| Monthly network report | Most active networks and countries, most targeted ports | monthly |
| Watch networks or countries | Up to 10 ASNs or countries: weekly summary + immediate alert if one enters the top 20 or doubles its activity | weekly + alerts |
| Service news | New features | rare |

Sign in again at any time with the **person icon**: you receive a single-use link and a 6-digit code by email. Every email contains an unsubscribe link.

### 3. Reports on demand
Signed-in subscribers can use the **get report** button on the live map to produce a printable report of what is displayed (a list, or the detail of an IP or a network), with a reference number.

### 4. Blocklists for your firewall
From your account (**blocklists**), build your own list and get a private URL:

```
https://feeds.clone-ddos.org/v1/<your-key>/blocklist.txt
```

- Plain text, one IP address or CIDR block per line, **regenerated every minute** from all probes.
- **Sources**: countries, networks (the active IPs of an ASN, or all of its address blocks), your own IPs.
- **Time window**: IPs seen in the last 30 min, 1 h, 6 h or 24 h.
- **Bad reputation** (optional): IPs active on 3, 7 or 14 days out of the last 30, or seen by at least 3 probes — added even when not currently active.
- **Allowlist**: IPs or networks that must never be blocked. Known internet research scanners (Censys, Shodan…) can be kept or excluded.
- **One key per device** (up to 10), each revocable at any time; you can see when each device last fetched its list.

Load it into your firewall:

| Firewall | How |
|---|---|
| **Linux (iptables / ipset)** | `git clone https://github.com/clone-ddos/firewall-clients.git && cd firewall-clients/linux && ./install.sh --url '<your URL>'` (as root) |
| **pfSense / OPNsense** | Firewall → Aliases → type *URL Table (IPs)*, paste the URL, then use the alias in a block rule (pfBlockerNG for refreshes under one day on pfSense) |
| **FortiGate** | Security Fabric → External Connectors → Threat Feeds → IP Address: paste the URL, refresh every 1–5 min, then use it in a *deny* rule |
| **Anything else** | Any tool able to fetch a plain-text list of IPs/CIDRs over HTTPS |

## Data and privacy

- Only what reaches the probes is recorded: source IP, ports, time. Nothing is collected from third-party networks.
- Subscriber data is limited to the email address and the chosen lists; double opt-in, unsubscribe at any time.
- Privacy policy: [clone-ddos.org/privacy.php](https://clone-ddos.org/privacy.php)

## Contact

- Abuse reports, false positives, delisting requests: **abuse@clone-ddos.org**
- Security contact: [security.txt](https://clone-ddos.org/.well-known/security.txt)

---

<sub>clone-DDOS infrastructure is maintained by AIC Ingénierie (Lyon, France).</sub>
