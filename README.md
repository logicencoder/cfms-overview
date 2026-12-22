# CFMS

![CFMS Overview: tunnel status, PID, uptime, memory and streams above the hostname table with live state, HTTP code, addresses, connections, requests and errors (lab copy, invented data)](assets/cfms-desktop.png)

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The app itself is fully working and deployed: it runs around the clock on my own server and manages the real Cloudflare tunnel and zone behind my services.

CFMS (Cloudflare Management System) is a web console for one person who publishes services from their own server through a Cloudflare Tunnel. It puts the tunnel on the server and the Cloudflare zone in front of it on one dashboard: which hostnames answer, what the tunnel logs, which rule blocked a visitor, which DNS records exist and what the cache holds. Adding a hostname, reading a block, changing a DNS record or purging a page no longer needs a terminal session and several pages of the Cloudflare dashboard.

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI, WebSockets, httpx |
| Frontend | One HTML page with CSS and plain JavaScript |
| Connected systems | Cloudflare Tunnel run by systemd, Cloudflare REST and GraphQL APIs |

## Tunnel health

The **Overview** requests every hostname the tunnel serves and shows whether it answers, its HTTP code, resolved addresses, open connections, requests and errors. The header line shows the tunnel process itself: PID, uptime, memory, CPU and active streams. The page refreshes itself every 15 seconds, so one failing service is told apart from a failing tunnel at a glance.

**Live Logs** streams the output of the tunnel service, with errors in red and new connections in colour.

![Live Logs: tunnel output with registered tunnel connections, requests, warnings and two refused origin connections in red (lab copy, invented data)](assets/screens/logs.png)

## Endpoints and configuration

**Endpoints** lists each hostname with the local service behind it, its TLS and chunked-encoding options and its current health. A hostname is removed from the same table after a confirmation.

![Endpoints: hostnames with local service, TLS and chunked-encoding options, health, addresses, connections and a Remove button (lab copy, invented data)](assets/screens/endpoints.png)

**Add Endpoint** takes a hostname and a service URL and shows the YAML that will be written while you type.

![Add Endpoint: hostname, service URL and host header with the YAML preview below (lab copy, invented data)](assets/screens/add.png)

**Edit Config** opens the whole tunnel configuration as text and refuses to save anything that is not valid YAML.

![Edit Config: the tunnel configuration file in the editor with Save and Reload buttons (lab copy, invented data)](assets/screens/editcfg.png)

Every write makes a timestamped copy of the configuration first, and **Backup Now** makes one on demand. **Reload** and **Restart** validate the file before the service is touched: an invalid file leaves the running tunnel alone and shows the reason. After a restart the console waits until the service is active again and reports its new PID.

![Config Backups: timestamped copies of the configuration with their sizes (lab copy, invented data)](assets/screens/backups.png)

## Security rules and events

**Zone Status** shows the protection settings of the zone in one strip.

![Zone Status: domain, security level, browser check, bot settings, challenge time and rule counts (lab copy, invented data)](assets/screens/cfstatus.png)

**Rules & Firewall** puts every rule type on one screen: custom rules first, then legacy firewall rules, managed WAF packages, rate limits, IP access rules and page rules. Each section has a count, an empty one shrinks to a single line, and a list that cannot be read shows the error from Cloudflare.

![Rules and Firewall: 13 custom rules with action, state and expression above firewall rules, rate limits, IP access rules and page rules (lab copy, invented data)](assets/screens/cffirewall.png)

**Security Events** lists the last 100 events of the past 24 hours with action, address, country, host, path and the rule that decided.

![Security Events: blocked, challenged and skipped requests with address, country, host, path, source and rule (lab copy, invented data)](assets/screens/secevents.png)

**Live Test & Trace** answers the question "does a search engine get through?". It requests the chosen URLs with eight identities, among them a normal browser, Googlebot, ClaudeBot and an empty user agent, and marks each combination as OK or blocked. The trace below shows the address and ray ID that Cloudflare sees for each identity.

![Live Test and Trace: two URLs tested with eight user agents, the login page blocked for all, and the trace for each identity (lab copy, invented data)](assets/screens/cflivetest.png)

**CF Controls** holds three prepared changes: the JavaScript check of Bot Management on or off, a challenge on the WordPress login and admin pages for everyone except the listed addresses (optionally with `xmlrpc.php` blocked), and an update of the rule that lets bots reach the public pages.

![CF Controls: Bot Management JavaScript, WP Hardening with admin addresses, and the bypass rule (lab copy, invented data)](assets/screens/cfedit.png)

## DNS, cache, traffic and TLS

**DNS Records** lists the zone's records and adds, edits and deletes them, with a confirmation before a delete.

![DNS Records: address, alias, mail and text records with TTL, proxy state and Edit and Delete buttons (lab copy, invented data)](assets/screens/dns.png)

**Cache Purge** clears the listed URLs, or after a confirmation the whole zone.

![Cache Purge: purge everything, and a list of six URLs to purge (lab copy, invented data)](assets/screens/cache.png)

**Traffic Analytics** sums up the last seven days and breaks each day down into requests, page views, unique visitors, bandwidth, cache and HTTPS share, and threats.

![Traffic Analytics: ten summary tiles above one card for each of the last seven days (lab copy, invented data)](assets/screens/analytics.png)

**SSL / TLS** shows and changes six settings: encryption mode, minimum TLS version, always HTTPS, HTTP/3, TLS 1.3 and automatic HTTPS rewrites.

![SSL and TLS settings: six settings with their current value, a selection and a Save button (lab copy, invented data)](assets/screens/ssl.png)

## Access and stored keys

CFMS has no login by design; it answers only to clients on the local network and refuses every other address. Stored API keys never leave the server: the **Settings** page shows only whether each one is set, and a new value replaces the old one. **Hide sensitive** in the header masks addresses, IDs and record values on every screen before sharing it.

![Settings: app configuration, Cloudflare credentials shown only as set or not set, and screenshot protection (lab copy, invented data)](assets/screens/settings.png)

---

Private code: [cfms](https://github.com/logicencoder/cfms)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
