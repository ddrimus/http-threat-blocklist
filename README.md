# HTTP Threat Blocklist

This repository provides a **daily-updated blocklist** of IP addresses involved in malicious HTTP attacks targeting servers. Designed to protect both your systems and mine, the blocklist defends against common HTTP-based threats, including **probing**, **exploit attempts**, and **malicious bots**.

[![Threat Level](https://img.shields.io/badge/Threat%20Level-MEDIUM-yellow)](.)
[![IPs Blocked](https://img.shields.io/badge/IPs%20Blocked-347-blue)](.)
[![Last Updated](https://img.shields.io/badge/Updated-2026--12--07-brightgreen)](.)

## 🔍 About This List

This is my **private blocklist**, built from traffic that actually made it through multiple layers of defense — including **Cloudflare**, **CrowdSec**, and IP rate limits. I also block entire regions like **China** and **Russia**, so if something shows up here, it means it **slipped through all of that** and still tried something shady.

*In short: this list catches the ones that got further than they should have.*

## 📈 Current Threat Status

```
+--------------------------------------+
|           THREAT OVERVIEW            |
+--------------------------------------+
| Status: MEDIUM                       |
| Active IPs: 347                      |
| Total Reports: 23,366                |
| Unique Sources: 6,083                |
+--------------------------------------+
```

*Threat levels: moderate activity detected.*

## 🎯 Attack Patterns

```
🔥 Most Common Attack Types
──────────────────────────

                HTTP Probing ▏ 7032 ███████████████████████████████████ ( 30.3%)
         HTTP Bad User Agent ▏ 3830 ███████████████████ ( 16.5%)
HTTP Admin Interface Probing ▏ 2923 ██████████████ ( 12.6%)
        HTTP Sensitive Files ▏ 2825 ██████████████ ( 12.2%)
         HTTP Wordpress Scan ▏ 1572 ███████ (  6.8%)
      HTTP Crawl Non Statics ▏ 1352 ██████ (  5.8%)
            HTTP CVE Probing ▏  992 ████ (  4.3%)
       CVE-2017-9841 Exploit ▏  753 ███ (  3.2%)
     HTTP Backdoors Attempts ▏  695 ███ (  3.0%)
   CVE-2018-20062 (Thinkphp) ▏  384 █ (  1.7%)
      CVE-2022-41082 Exploit ▏  280 █ (  1.2%)
                 Netgear RCE ▏  188 █ (  0.8%)
 HTTP Path Traversal Probing ▏  164 █ (  0.7%)
       CVE-2021-26086 (Jira) ▏  111 █ (  0.5%)
      CVE-2019-18935 Exploit ▏   72 █ (  0.3%)
```

## 🌍 Geographic Distribution

```
🗺️ Top Source Countries
───────────────────────

 United States ▏ 7608 ███████████████████████████████████ ( 41.9%)
United Kingdom ▏ 1992 █████████ ( 11.0%)
   Netherlands ▏ 1642 ███████ (  9.0%)
        France ▏ 1323 ██████ (  7.3%)
       Ireland ▏ 1284 █████ (  7.1%)
     Singapore ▏ 1072 ████ (  5.9%)
       Germany ▏  821 ███ (  4.5%)
        Canada ▏  820 ███ (  4.5%)
      Bulgaria ▏  798 ███ (  4.4%)
         Japan ▏  790 ███ (  4.4%)
```

## 📊 Activity Timeline

```
📅 Recent Activity (7 days)
──────────────────────────

2026-11-30 ▏   50 ███████████████████████████████████ ( 23.3%)
2026-12-01 ▏   50 ███████████████████████████████████ ( 23.3%)
2026-12-02 ▏   19 █████████████ (  8.8%)
2026-12-03 ▏   23 ████████████████ ( 10.7%)
2026-12-04 ▏   17 ███████████ (  7.9%)
2026-12-05 ▏   34 ███████████████████████ ( 15.8%)
2026-12-06 ▏   22 ███████████████ ( 10.2%)
```

## 🔒 Security Notes

- **False Positives**: This blocklist is generated from automated threat detection.
- **Legitimate Traffic**: Review before implementing in production environments.
- **Rate Limiting**: Consider implement rate limiting alongside IP blocking.
- **Monitoring**: Monitor your logs for blocked legitimate traffic.

## 🤝 Contributing

If you have any improvements, additional information, or notice any IPs that shouldn't be on the list, we'd love to hear from you! Feel free to open a pull request with your suggestions or details.

If you believe your IP has been mistakenly blocked and would like to request an unban, please provide all relevant information in an issue. I will review your case and address it promptly. Your contributions, suggestions, and feedback are always welcome and appreciated!