# CFMS

![CFMS Overview: tunnel status, PID, uptime, memory and streams above the hostname table with live state, HTTP code, addresses, connections, requests and errors (lab copy, invented data)](assets/cfms-desktop.png)

I made this as my connector to Cloudflare, so that I don't have to set things up by hand. For example, I do my tunnels through it automatically.

CFMS (Cloudflare Management System) is a web console for one person who publishes services from their own server through a Cloudflare Tunnel. The tunnel on the server and the Cloudflare zone in front of it are on one dashboard: which hostnames answer, what the tunnel logs, which rule blocked a visitor, which DNS records exist and what the cache holds. To add a hostname, find out about a block, change a DNS record or purge a page, you no longer need a terminal and several pages of the Cloudflare dashboard.

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The app itself is fully working and deployed: it runs around the clock on my own server and manages the real Cloudflare tunnel and zone behind my services.

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI, WebSockets, httpx |
| Frontend | HTML, CSS, JavaScript |
| Connected systems | Cloudflare Tunnel, Cloudflare APIs |

## Tunnel health

Something doesn't open. Is it that one service, or is the whole tunnel down? The **Overview** asks every hostname the tunnel serves and tells you if it answers, with its HTTP code, resolved addresses, open connections, requests and errors. The line in the header is the tunnel process itself: PID, uptime, memory, CPU and active streams. The page stays current by itself.

**Live Logs** is the output of the tunnel service as it comes. Errors are red and new connections have their own colour.

![Live Logs: tunnel output with registered tunnel connections, requests, warnings and two refused origin connections in red (lab copy, invented data)](assets/screens/logs.png)

## Endpoints and configuration

**Endpoints** is the list of hostnames, each with the local service behind it, its TLS and chunked-encoding options and its health. You remove a hostname right here, and it asks you first.

![Endpoints: hostnames with local service, TLS and chunked-encoding options, health, addresses, connections and a Remove button (lab copy, invented data)](assets/screens/endpoints.png)

To publish something new, open **Add Endpoint**, write the hostname and the address of the service, and that's it. While you type, you see the YAML that will be written.

![Add Endpoint: hostname, service URL and host header with the YAML preview below (lab copy, invented data)](assets/screens/add.png)

If you would rather edit the file yourself, **Edit Config** opens the whole tunnel configuration as text. It refuses to save anything that is not valid YAML.

![Edit Config: the tunnel configuration file in the editor with Save and Reload buttons (lab copy, invented data)](assets/screens/editcfg.png)

Every write makes a copy of the configuration with a timestamp first, and **Backup Now** makes one whenever you want. **Reload** and **Restart** check the file before they touch the service. When the file is wrong, the running tunnel is left alone and you read why. After a restart the console waits until the service is active again and gives you its new PID.

![Config Backups: timestamped copies of the configuration with their sizes (lab copy, invented data)](assets/screens/backups.png)

## Security rules and events

**Zone Status** has the protection settings of the zone in one strip.

![Zone Status: domain, security level, browser check, bot settings, challenge time and rule counts (lab copy, invented data)](assets/screens/cfstatus.png)

Cloudflare keeps its rules in several places. **Rules & Firewall** has every type on one screen: custom rules first, then legacy firewall rules, managed WAF packages, rate limits, IP access rules and page rules. Each section has a count and an empty one shrinks to a single line. When a list cannot be read, you see the error from Cloudflare.

![Rules and Firewall: 10 custom rules with action, state and expression above firewall rules, rate limits, IP access rules and page rules (lab copy, invented data)](assets/screens/cffirewall.png)

Who was blocked, and by what? **Security Events** has the last 100 events of the past 24 hours, with the action, address, country, host, path and the rule that decided.

![Security Events: blocked, challenged and skipped requests with address, country, host, path, source and rule (lab copy, invented data)](assets/screens/secevents.png)

**Live Test & Trace** answers the question "does a search engine get through?". You give it URLs and it requests them with eight identities, among them a normal browser, Googlebot, ClaudeBot and an empty user agent. Each combination comes back as OK or blocked, and the trace below has the address and ray ID that Cloudflare sees for each identity.

![Live Test and Trace: two URLs tested with eight user agents and the trace for each identity (lab copy, invented data)](assets/screens/cflivetest.png)

**CF Controls** holds prepared changes that I use often, so one click replaces several pages of the Cloudflare dashboard.

## DNS, cache, traffic and TLS

**DNS Records** lists the records of the zone. You add, edit and delete them here, and a delete asks for a confirmation.

![DNS Records: address, alias, mail and text records with TTL, proxy state and Edit and Delete buttons (lab copy, invented data)](assets/screens/dns.png)

You changed a page and still see the old one? **Cache Purge** clears the URLs you list, or the whole zone after a confirmation.

![Cache Purge: purge everything, and a list of six URLs to purge (lab copy, invented data)](assets/screens/cache.png)

**Traffic Analytics** covers the last seven days, together and day by day: requests, page views, unique visitors, bandwidth, the share of cache and HTTPS, and threats.

![Traffic Analytics: ten summary tiles above one card for each of the last seven days (lab copy, invented data)](assets/screens/analytics.png)

**SSL / TLS** has six settings that you can read and change: encryption mode, minimum TLS version, always HTTPS, HTTP/3, TLS 1.3 and automatic HTTPS rewrites.

![SSL and TLS settings: six settings with their current value, a selection and a Save button (lab copy, invented data)](assets/screens/ssl.png)

## Screen sharing

Before you share your screen, **Hide sensitive** in the header masks addresses, IDs and record values everywhere.

![Hide all sensitive data, one switch for the whole dashboard (lab copy, invented data)](assets/screens/hide-sensitive.png)

---

Private code: [cfms](https://github.com/logicencoder/cfms)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
