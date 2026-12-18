# HTTP Threat Blocklist

This repository provides a **daily-updated blocklist** of IP addresses involved in malicious HTTP attacks targeting servers. Designed to protect both your systems and mine, the blocklist defends against common HTTP-based threats, including **probing**, **exploit attempts**, and **malicious bots**.

[![Threat Level](https://img.shields.io/badge/Threat%20Level-MEDIUM-yellow)](.)
[![IPs Blocked](https://img.shields.io/badge/IPs%20Blocked-336-blue)](.)
[![Last Updated](https://img.shields.io/badge/Updated-2026--12--18-brightgreen)](.)

## 🔍 About This List

This is my **private blocklist**, built from traffic that actually made it through multiple layers of defense — including **Cloudflare**, **CrowdSec**, and IP rate limits. I also block entire regions like **China** and **Russia**, so if something shows up here, it means it **slipped through all of that** and still tried something shady.

*In short: this list catches the ones that got further than they should have.*

## 📈 Current Threat Status

```
+--------------------------------------+
|           THREAT OVERVIEW            |
+--------------------------------------+
| Status: MEDIUM                       |
| Active IPs: 336                      |
| Total Reports: 23,684                |
| Unique Sources: 6,181                |
+--------------------------------------+
```

*Threat levels: moderate activity detected.*

## 🎯 Attack Patterns

```
🔥 Most Common Attack Types
──────────────────────────

                HTTP Probing ▏ 7123 ███████████████████████████████████ ( 30.3%)
         HTTP Bad User Agent ▏ 3878 ███████████████████ ( 16.5%)
HTTP Admin Interface Probing ▏ 2970 ██████████████ ( 12.6%)
        HTTP Sensitive Files ▏ 2876 ██████████████ ( 12.2%)
         HTTP Wordpress Scan ▏ 1580 ███████ (  6.7%)
      HTTP Crawl Non Statics ▏ 1380 ██████ (  5.9%)
            HTTP CVE Probing ▏ 1010 ████ (  4.3%)
       CVE-2017-9841 Exploit ▏  755 ███ (  3.2%)
     HTTP Backdoors Attempts ▏  696 ███ (  3.0%)
   CVE-2018-20062 (Thinkphp) ▏  385 █ (  1.6%)
      CVE-2022-41082 Exploit ▏  286 █ (  1.2%)
                 Netgear RCE ▏  191 █ (  0.8%)
 HTTP Path Traversal Probing ▏  173 █ (  0.7%)
       CVE-2021-26086 (Jira) ▏  112 █ (  0.5%)
      CVE-2019-18935 Exploit ▏   73 █ (  0.3%)
```

## 🌍 Geographic Distribution

```
🗺️ Top Source Countries
───────────────────────

 United States ▏ 7686 ███████████████████████████████████ ( 41.8%)
United Kingdom ▏ 2045 █████████ ( 11.1%)
   Netherlands ▏ 1664 ███████ (  9.1%)
        France ▏ 1347 ██████ (  7.3%)
       Ireland ▏ 1284 █████ (  7.0%)
     Singapore ▏ 1087 ████ (  5.9%)
       Germany ▏  861 ███ (  4.7%)
        Canada ▏  820 ███ (  4.5%)
      Bulgaria ▏  798 ███ (  4.3%)
         Japan ▏  792 ███ (  4.3%)
```

## 📊 Activity Timeline

```
📅 Recent Activity (7 days)
──────────────────────────

2026-12-11 ▏   24 ██████████████████████ ( 13.0%)
2026-12-12 ▏   38 ███████████████████████████████████ ( 20.7%)
2026-12-13 ▏   23 █████████████████████ ( 12.5%)
2026-12-14 ▏   20 ██████████████████ ( 10.9%)
2026-12-15 ▏   25 ███████████████████████ ( 13.6%)
2026-12-16 ▏   37 ██████████████████████████████████ ( 20.1%)
2026-12-17 ▏   15 █████████████ (  8.2%)
2026-12-18 ▏    2 █ (  1.1%)
```

## 🔒 Security Notes

- **False Positives**: This blocklist is generated from automated threat detection.
- **Legitimate Traffic**: Review before implementing in production environments.
- **Rate Limiting**: Consider implement rate limiting alongside IP blocking.
- **Monitoring**: Monitor your logs for blocked legitimate traffic.

## 🤝 Contributing

If you have any improvements, additional information, or notice any IPs that shouldn't be on the list, we'd love to hear from you! Feel free to open a pull request with your suggestions or details.

If you believe your IP has been mistakenly blocked and would like to request an unban, please provide all relevant information in an issue. I will review your case and address it promptly. Your contributions, suggestions, and feedback are always welcome and appreciated!