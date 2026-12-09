# HTTP Threat Blocklist

This repository provides a **daily-updated blocklist** of IP addresses involved in malicious HTTP attacks targeting servers. Designed to protect both your systems and mine, the blocklist defends against common HTTP-based threats, including **probing**, **exploit attempts**, and **malicious bots**.

[![Threat Level](https://img.shields.io/badge/Threat%20Level-MEDIUM-yellow)](.)
[![IPs Blocked](https://img.shields.io/badge/IPs%20Blocked-359-blue)](.)
[![Last Updated](https://img.shields.io/badge/Updated-2026--12--09-brightgreen)](.)

## 🔍 About This List

This is my **private blocklist**, built from traffic that actually made it through multiple layers of defense — including **Cloudflare**, **CrowdSec**, and IP rate limits. I also block entire regions like **China** and **Russia**, so if something shows up here, it means it **slipped through all of that** and still tried something shady.

*In short: this list catches the ones that got further than they should have.*

## 📈 Current Threat Status

```
+--------------------------------------+
|           THREAT OVERVIEW            |
+--------------------------------------+
| Status: MEDIUM                       |
| Active IPs: 359                      |
| Total Reports: 23,460                |
| Unique Sources: 6,105                |
+--------------------------------------+
```

*Threat levels: moderate activity detected.*

## 🎯 Attack Patterns

```
🔥 Most Common Attack Types
──────────────────────────

                HTTP Probing ▏ 7059 ███████████████████████████████████ ( 30.3%)
         HTTP Bad User Agent ▏ 3845 ███████████████████ ( 16.5%)
HTTP Admin Interface Probing ▏ 2938 ██████████████ ( 12.6%)
        HTTP Sensitive Files ▏ 2841 ██████████████ ( 12.2%)
         HTTP Wordpress Scan ▏ 1574 ███████ (  6.8%)
      HTTP Crawl Non Statics ▏ 1367 ██████ (  5.9%)
            HTTP CVE Probing ▏  994 ████ (  4.3%)
       CVE-2017-9841 Exploit ▏  753 ███ (  3.2%)
     HTTP Backdoors Attempts ▏  695 ███ (  3.0%)
   CVE-2018-20062 (Thinkphp) ▏  384 █ (  1.7%)
      CVE-2022-41082 Exploit ▏  281 █ (  1.2%)
                 Netgear RCE ▏  188 █ (  0.8%)
 HTTP Path Traversal Probing ▏  164 █ (  0.7%)
       CVE-2021-26086 (Jira) ▏  111 █ (  0.5%)
      CVE-2019-18935 Exploit ▏   73 █ (  0.3%)
```

## 🌍 Geographic Distribution

```
🗺️ Top Source Countries
───────────────────────

 United States ▏ 7618 ███████████████████████████████████ ( 41.8%)
United Kingdom ▏ 2034 █████████ ( 11.2%)
   Netherlands ▏ 1646 ███████ (  9.0%)
        France ▏ 1325 ██████ (  7.3%)
       Ireland ▏ 1284 █████ (  7.0%)
     Singapore ▏ 1081 ████ (  5.9%)
       Germany ▏  830 ███ (  4.6%)
        Canada ▏  820 ███ (  4.5%)
      Bulgaria ▏  798 ███ (  4.4%)
         Japan ▏  790 ███ (  4.3%)
```

## 📊 Activity Timeline

```
📅 Recent Activity (7 days)
──────────────────────────

2026-12-02 ▏   19 ████████████ (  9.1%)
2026-12-03 ▏   23 ███████████████ ( 11.0%)
2026-12-04 ▏   17 ███████████ (  8.1%)
2026-12-05 ▏   34 ██████████████████████ ( 16.3%)
2026-12-06 ▏   22 ██████████████ ( 10.5%)
2026-12-07 ▏   41 ███████████████████████████ ( 19.6%)
2026-12-08 ▏   52 ███████████████████████████████████ ( 24.9%)
2026-12-09 ▏    1 █ (  0.5%)
```

## 🔒 Security Notes

- **False Positives**: This blocklist is generated from automated threat detection.
- **Legitimate Traffic**: Review before implementing in production environments.
- **Rate Limiting**: Consider implement rate limiting alongside IP blocking.
- **Monitoring**: Monitor your logs for blocked legitimate traffic.

## 🤝 Contributing

If you have any improvements, additional information, or notice any IPs that shouldn't be on the list, we'd love to hear from you! Feel free to open a pull request with your suggestions or details.

If you believe your IP has been mistakenly blocked and would like to request an unban, please provide all relevant information in an issue. I will review your case and address it promptly. Your contributions, suggestions, and feedback are always welcome and appreciated!