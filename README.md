# HTTP Threat Blocklist

This repository provides a **daily-updated blocklist** of IP addresses involved in malicious HTTP attacks targeting servers. Designed to protect both your systems and mine, the blocklist defends against common HTTP-based threats, including **probing**, **exploit attempts**, and **malicious bots**.

[![Threat Level](https://img.shields.io/badge/Threat%20Level-MEDIUM-yellow)](.)
[![IPs Blocked](https://img.shields.io/badge/IPs%20Blocked-352-blue)](.)
[![Last Updated](https://img.shields.io/badge/Updated-2026--12--12-brightgreen)](.)

## 🔍 About This List

This is my **private blocklist**, built from traffic that actually made it through multiple layers of defense — including **Cloudflare**, **CrowdSec**, and IP rate limits. I also block entire regions like **China** and **Russia**, so if something shows up here, it means it **slipped through all of that** and still tried something shady.

*In short: this list catches the ones that got further than they should have.*

## 📈 Current Threat Status

```
+--------------------------------------+
|           THREAT OVERVIEW            |
+--------------------------------------+
| Status: MEDIUM                       |
| Active IPs: 352                      |
| Total Reports: 23,528                |
| Unique Sources: 6,125                |
+--------------------------------------+
```

*Threat levels: moderate activity detected.*

## 🎯 Attack Patterns

```
🔥 Most Common Attack Types
──────────────────────────

                HTTP Probing ▏ 7075 ███████████████████████████████████ ( 30.3%)
         HTTP Bad User Agent ▏ 3857 ███████████████████ ( 16.5%)
HTTP Admin Interface Probing ▏ 2950 ██████████████ ( 12.6%)
        HTTP Sensitive Files ▏ 2851 ██████████████ ( 12.2%)
         HTTP Wordpress Scan ▏ 1578 ███████ (  6.8%)
      HTTP Crawl Non Statics ▏ 1371 ██████ (  5.9%)
            HTTP CVE Probing ▏  998 ████ (  4.3%)
       CVE-2017-9841 Exploit ▏  753 ███ (  3.2%)
     HTTP Backdoors Attempts ▏  696 ███ (  3.0%)
   CVE-2018-20062 (Thinkphp) ▏  384 █ (  1.6%)
      CVE-2022-41082 Exploit ▏  283 █ (  1.2%)
                 Netgear RCE ▏  189 █ (  0.8%)
 HTTP Path Traversal Probing ▏  165 █ (  0.7%)
       CVE-2021-26086 (Jira) ▏  111 █ (  0.5%)
      CVE-2019-18935 Exploit ▏   73 █ (  0.3%)
```

## 🌍 Geographic Distribution

```
🗺️ Top Source Countries
───────────────────────

 United States ▏ 7637 ███████████████████████████████████ ( 41.8%)
United Kingdom ▏ 2036 █████████ ( 11.1%)
   Netherlands ▏ 1652 ███████ (  9.0%)
        France ▏ 1332 ██████ (  7.3%)
       Ireland ▏ 1284 █████ (  7.0%)
     Singapore ▏ 1085 ████ (  5.9%)
       Germany ▏  841 ███ (  4.6%)
        Canada ▏  820 ███ (  4.5%)
      Bulgaria ▏  798 ███ (  4.4%)
         Japan ▏  792 ███ (  4.3%)
```

## 📊 Activity Timeline

```
📅 Recent Activity (7 days)
──────────────────────────

2026-12-05 ▏   32 █████████████████████ ( 14.8%)
2026-12-06 ▏   22 ██████████████ ( 10.2%)
2026-12-07 ▏   41 ███████████████████████████ ( 19.0%)
2026-12-08 ▏   52 ███████████████████████████████████ ( 24.1%)
2026-12-09 ▏   18 ████████████ (  8.3%)
2026-12-10 ▏   21 ██████████████ (  9.7%)
2026-12-11 ▏   26 █████████████████ ( 12.0%)
2026-12-12 ▏    4 ██ (  1.9%)
```

## 🔒 Security Notes

- **False Positives**: This blocklist is generated from automated threat detection.
- **Legitimate Traffic**: Review before implementing in production environments.
- **Rate Limiting**: Consider implement rate limiting alongside IP blocking.
- **Monitoring**: Monitor your logs for blocked legitimate traffic.

## 🤝 Contributing

If you have any improvements, additional information, or notice any IPs that shouldn't be on the list, we'd love to hear from you! Feel free to open a pull request with your suggestions or details.

If you believe your IP has been mistakenly blocked and would like to request an unban, please provide all relevant information in an issue. I will review your case and address it promptly. Your contributions, suggestions, and feedback are always welcome and appreciated!