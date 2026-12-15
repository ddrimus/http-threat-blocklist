# HTTP Threat Blocklist

This repository provides a **daily-updated blocklist** of IP addresses involved in malicious HTTP attacks targeting servers. Designed to protect both your systems and mine, the blocklist defends against common HTTP-based threats, including **probing**, **exploit attempts**, and **malicious bots**.

[![Threat Level](https://img.shields.io/badge/Threat%20Level-MEDIUM-yellow)](.)
[![IPs Blocked](https://img.shields.io/badge/IPs%20Blocked-342-blue)](.)
[![Last Updated](https://img.shields.io/badge/Updated-2026--12--15-brightgreen)](.)

## 🔍 About This List

This is my **private blocklist**, built from traffic that actually made it through multiple layers of defense — including **Cloudflare**, **CrowdSec**, and IP rate limits. I also block entire regions like **China** and **Russia**, so if something shows up here, it means it **slipped through all of that** and still tried something shady.

*In short: this list catches the ones that got further than they should have.*

## 📈 Current Threat Status

```
+--------------------------------------+
|           THREAT OVERVIEW            |
+--------------------------------------+
| Status: MEDIUM                       |
| Active IPs: 342                      |
| Total Reports: 23,610                |
| Unique Sources: 6,151                |
+--------------------------------------+
```

*Threat levels: moderate activity detected.*

## 🎯 Attack Patterns

```
🔥 Most Common Attack Types
──────────────────────────

                HTTP Probing ▏ 7102 ███████████████████████████████████ ( 30.3%)
         HTTP Bad User Agent ▏ 3869 ███████████████████ ( 16.5%)
HTTP Admin Interface Probing ▏ 2960 ██████████████ ( 12.6%)
        HTTP Sensitive Files ▏ 2864 ██████████████ ( 12.2%)
         HTTP Wordpress Scan ▏ 1579 ███████ (  6.7%)
      HTTP Crawl Non Statics ▏ 1374 ██████ (  5.9%)
            HTTP CVE Probing ▏ 1004 ████ (  4.3%)
       CVE-2017-9841 Exploit ▏  753 ███ (  3.2%)
     HTTP Backdoors Attempts ▏  696 ███ (  3.0%)
   CVE-2018-20062 (Thinkphp) ▏  384 █ (  1.6%)
      CVE-2022-41082 Exploit ▏  284 █ (  1.2%)
                 Netgear RCE ▏  190 █ (  0.8%)
 HTTP Path Traversal Probing ▏  173 █ (  0.7%)
       CVE-2021-26086 (Jira) ▏  111 █ (  0.5%)
      CVE-2019-18935 Exploit ▏   73 █ (  0.3%)
```

## 🌍 Geographic Distribution

```
🗺️ Top Source Countries
───────────────────────

 United States ▏ 7655 ███████████████████████████████████ ( 41.7%)
United Kingdom ▏ 2041 █████████ ( 11.1%)
   Netherlands ▏ 1662 ███████ (  9.1%)
        France ▏ 1341 ██████ (  7.3%)
       Ireland ▏ 1284 █████ (  7.0%)
     Singapore ▏ 1085 ████ (  5.9%)
       Germany ▏  861 ███ (  4.7%)
        Canada ▏  820 ███ (  4.5%)
      Bulgaria ▏  798 ███ (  4.4%)
         Japan ▏  792 ███ (  4.3%)
```

## 📊 Activity Timeline

```
📅 Recent Activity (7 days)
──────────────────────────

2026-12-08 ▏   39 ███████████████████████████████████ ( 20.5%)
2026-12-09 ▏   18 ████████████████ (  9.5%)
2026-12-10 ▏   21 ██████████████████ ( 11.1%)
2026-12-11 ▏   26 ███████████████████████ ( 13.7%)
2026-12-12 ▏   38 ██████████████████████████████████ ( 20.0%)
2026-12-13 ▏   23 ████████████████████ ( 12.1%)
2026-12-14 ▏   20 █████████████████ ( 10.5%)
2026-12-15 ▏    5 ████ (  2.6%)
```

## 🔒 Security Notes

- **False Positives**: This blocklist is generated from automated threat detection.
- **Legitimate Traffic**: Review before implementing in production environments.
- **Rate Limiting**: Consider implement rate limiting alongside IP blocking.
- **Monitoring**: Monitor your logs for blocked legitimate traffic.

## 🤝 Contributing

If you have any improvements, additional information, or notice any IPs that shouldn't be on the list, we'd love to hear from you! Feel free to open a pull request with your suggestions or details.

If you believe your IP has been mistakenly blocked and would like to request an unban, please provide all relevant information in an issue. I will review your case and address it promptly. Your contributions, suggestions, and feedback are always welcome and appreciated!