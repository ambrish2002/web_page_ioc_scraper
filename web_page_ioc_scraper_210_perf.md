# Web Page IOC Scraper 2.1.0: performance feed (100,000 IOCs)

There are three files with the same 100,000 IOCs, one per format:

| File | Size | Raw URL |
|---|---|---|
| `web_page_ioc_scraper_210_perf.html` | 6.2 MB | `https://raw.githubusercontent.com/ambrish2002/web_page_ioc_scraper/refs/heads/main/web_page_ioc_scraper_210_perf.html` |
| `web_page_ioc_scraper_210_perf.json` | 5.4 MB | `https://raw.githubusercontent.com/ambrish2002/web_page_ioc_scraper/refs/heads/main/web_page_ioc_scraper_210_perf.json` |
| `web_page_ioc_scraper_210_perf.xml` | 5.6 MB | `https://raw.githubusercontent.com/ambrish2002/web_page_ioc_scraper/refs/heads/main/web_page_ioc_scraper_210_perf.xml` |

## Content

There are 12,500 records, each holding one value of every IOC type the plugin supports. That gives 12,500 each of SHA256, MD5, URL, Domain, IPv4, IPv6, IPv4 CIDR and IPv6 CIDR: **100,000 IOCs**.
- Every value is unique.
- Each URL's host is the domain of the same record.
- The files hold no other text: no table headers, titles or string IDs. A JSON `id` is a number, and XML/HTML labels are attributes, so nothing else is pulled.
- All addresses are in reserved ranges and do not point at real hosts:
  - IPv4 and IPv4 CIDR: 198.18.0.0/15 (benchmarking);
  - IPv6 and IPv6 CIDR: 2001:db8::/32 (documentation);
  - domains: `.example`, `.test` and `.invalid`.

## Configuration and expected result

Use Source Type Public Website and select all 8 types in "Type of Threat data to pull".

| File Type | Extract Domains from URL | IOCs in CE | By type |
|---|---|---|---|
| Matching the file (HTML / JSON / XML) | **No** | **100,000** | 12,500 of each of the 8 types |
| Matching the file | Yes (default) | 87,500 | URL = 0: each URL becomes its domain, which is already listed |
| Plain Text | Yes | 87,500 with the IPv6 fix; 62,500 (HTML, XML) or 75,000 (JSON) without it | Without the fix there is no IPv6, and no IPv6 CIDR in HTML/XML |
| Plain Text | No | **Do not use** | Every leftover piece of markup (`</Record>`, `"<hash>",`, …) is stored as a URL IOC, about 112,500 of them. This is existing plugin behavior for Extract Domains = No. |

Expected "Pull Stats" log line for the first row: `12500 SHA256, 12500 MD5, 12500 URL, 12500 DOMAIN, 12500 IPV4, 12500 IPV6, 12500 IPv4 CIDR, 12500 IPv6 CIDR`.
