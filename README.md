# HTTP Threat Blocklist

This repository provides a **daily-updated blocklist** of IP addresses involved in malicious HTTP attacks targeting servers. Designed to protect both your systems and mine, the blocklist defends against common HTTP-based threats, including **probing**, **exploit attempts**, and **malicious bots**.

[![Threat Level](https://img.shields.io/badge/Threat%20Level-MEDIUM-yellow)](.)
[![IPs Blocked](https://img.shields.io/badge/IPs%20Blocked-343-blue)](.)
[![Last Updated](https://img.shields.io/badge/Updated-2026--12--26-brightgreen)](.)

## 🔍 About This List

This is my **private blocklist**, built from traffic that actually made it through multiple layers of defense — including **Cloudflare**, **CrowdSec**, and IP rate limits. I also block entire regions like **China** and **Russia**, so if something shows up here, it means it **slipped through all of that** and still tried something shady.

*In short: this list catches the ones that got further than they should have.*

## 📈 Current Threat Status

```
+--------------------------------------+
|           THREAT OVERVIEW            |
+--------------------------------------+
| Status: MEDIUM                       |
| Active IPs: 343                      |
| Total Reports: 23,940                |
| Unique Sources: 6,258                |
+--------------------------------------+
```

*Threat levels: moderate activity detected.*

## 🎯 Attack Patterns

```
🔥 Most Common Attack Types
──────────────────────────

                HTTP Probing ▏ 7213 ███████████████████████████████████ ( 30.4%)
         HTTP Bad User Agent ▏ 3905 ██████████████████ ( 16.4%)
HTTP Admin Interface Probing ▏ 2999 ██████████████ ( 12.6%)
        HTTP Sensitive Files ▏ 2921 ██████████████ ( 12.3%)
         HTTP Wordpress Scan ▏ 1599 ███████ (  6.7%)
      HTTP Crawl Non Statics ▏ 1398 ██████ (  5.9%)
            HTTP CVE Probing ▏ 1021 ████ (  4.3%)
       CVE-2017-9841 Exploit ▏  755 ███ (  3.2%)
     HTTP Backdoors Attempts ▏  699 ███ (  2.9%)
   CVE-2018-20062 (Thinkphp) ▏  385 █ (  1.6%)
      CVE-2022-41082 Exploit ▏  290 █ (  1.2%)
                 Netgear RCE ▏  192 █ (  0.8%)
 HTTP Path Traversal Probing ▏  180 █ (  0.8%)
       CVE-2021-26086 (Jira) ▏  112 █ (  0.5%)
      CVE-2019-18935 Exploit ▏   75 █ (  0.3%)
```

## 🌍 Geographic Distribution

```
🗺️ Top Source Countries
───────────────────────

 United States ▏ 7777 ███████████████████████████████████ ( 41.8%)
United Kingdom ▏ 2079 █████████ ( 11.2%)
   Netherlands ▏ 1703 ███████ (  9.2%)
        France ▏ 1360 ██████ (  7.3%)
       Ireland ▏ 1284 █████ (  6.9%)
     Singapore ▏ 1087 ████ (  5.8%)
       Germany ▏  864 ███ (  4.6%)
      Bulgaria ▏  824 ███ (  4.4%)
        Canada ▏  820 ███ (  4.4%)
         Japan ▏  792 ███ (  4.3%)
```

## 📊 Activity Timeline

```
📅 Recent Activity (7 days)
──────────────────────────

2026-12-19 ▏   42 ███████████████████████████████████ ( 19.2%)
2026-12-20 ▏   35 █████████████████████████████ ( 16.0%)
2026-12-21 ▏   25 ████████████████████ ( 11.4%)
2026-12-22 ▏   29 ████████████████████████ ( 13.2%)
2026-12-23 ▏   27 ██████████████████████ ( 12.3%)
2026-12-24 ▏   27 ██████████████████████ ( 12.3%)
2026-12-25 ▏   34 ████████████████████████████ ( 15.5%)
```

## 🔒 Security Notes

- **False Positives**: This blocklist is generated from automated threat detection.
- **Legitimate Traffic**: Review before implementing in production environments.
- **Rate Limiting**: Consider implement rate limiting alongside IP blocking.
- **Monitoring**: Monitor your logs for blocked legitimate traffic.

## 🤝 Contributing

If you have any improvements, additional information, or notice any IPs that shouldn't be on the list, we'd love to hear from you! Feel free to open a pull request with your suggestions or details.

If you believe your IP has been mistakenly blocked and would like to request an unban, please provide all relevant information in an issue. I will review your case and address it promptly. Your contributions, suggestions, and feedback are always welcome and appreciated!