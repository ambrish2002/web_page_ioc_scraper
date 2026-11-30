# IPv6 fix: test files and expected results

Test files for the Web Page IOC Scraper 2.1.0 IPv6 fix. Before the fix, an IPv6 address was found only when whitespace surrounded it. The fix also finds an address next to quotes, a comma, a period, brackets, `=` or `|`, or inside an HTML/XML tag. IPv6 CIDR ranges inside tags are found too.

Install the plugin build with the IPv6 fix, then create one configuration per row below. These are the raw URLs to use:

- `https://raw.githubusercontent.com/ambrish2002/web_page_ioc_scraper/refs/heads/main/bce-2575-ipv6-fix/ipv6_cases.html`
- `https://raw.githubusercontent.com/ambrish2002/web_page_ioc_scraper/refs/heads/main/bce-2575-ipv6-fix/ipv6_cases.xml`
- `https://raw.githubusercontent.com/ambrish2002/web_page_ioc_scraper/refs/heads/main/bce-2575-ipv6-fix/ipv6_cases.json`

GitHub's raw CDN caches files for up to 5 minutes, so a just-pushed change can take that long to show.

## Files

| File | What it holds |
|---|---|
| `ipv6_cases.html` | Table cells, sentences, a list, `<code>` blocks |
| `ipv6_cases.xml` | Elements, notes and nested items |
| `ipv6_cases.json` | Pretty-printed values, text values and one compact (minified) object |
| `expected_*.json` | The exact expected IOCs and the values that must not appear, per file |

Each file uses its own values, so configurations can run side by side: the HTML file uses `2001:db8:4a…`, `192.0.2.x` and `10.41.0.0/16`; XML uses `…4b…`, `198.51.100.x` and `10.42.0.0/16`; JSON uses `…4c…`, `203.0.113.x` and `10.43.0.0/16`.

## Configuration

- Source Type: Public Website
- Type of Threat data to pull: all 8 types
- Extract Domains from URL: Yes (default)
- File Type: as in the table. Run each file twice: once with its own type, once with Plain Text.

## Expected results (verified offline with the plugin code)

| Configuration (file, File Type) | Fixed build | Current build (before fix) |
|---|---|---|
| `ipv6_cases.html`, HTML | **21 IOCs**: 12 IPv6, 2 IPv6 CIDR | 15: misses 6 IPv6 |
| `ipv6_cases.html`, Plain Text | **21** | 7: no IPv6, no IPv6 CIDR |
| `ipv6_cases.xml`, XML | **21** | 15: misses 6 IPv6 |
| `ipv6_cases.xml`, Plain Text | **21** | 7: no IPv6, no IPv6 CIDR |
| `ipv6_cases.json`, JSON | **21** | 15: misses 6 IPv6 |
| `ipv6_cases.json`, Plain Text | **21** | 9: no IPv6 (both IPv6 CIDRs found) |

The 21 IOCs per file are:
- 12 IPv6;
- 2 IPv6 CIDR;
- 2 IPv4 and 1 IPv4 CIDR;
- 2 Domains: one listed, plus the host of the URL, because Extract Domains = Yes;
- 1 MD5 and 1 SHA256.

In CE's log, "Pull Stats" should read `1 SHA256, 1 MD5, 0 URL, 2 DOMAIN, 2 IPV4, 12 IPV6, 1 IPv4 CIDR, 2 IPv6 CIDR`.

### The 12 IPv6 cases (HTML values shown; XML uses `4b`, JSON uses `4c`)

| # | Case | Value | Before fix, own File Type | Before fix, Plain Text |
|---|---|---|---|---|
| 1 | Alone in a cell or element | `2001:db8:4a1::1` | found | missed |
| 2 | Full form with leading zeros | `2001:0db8:04a1:0000:0000:0000:0000:00f1` | found | missed |
| 3 | Link-local | `fe80::4a1:1` | found | missed |
| 4 | End of a sentence: `block 2001:db8:4a1::4.` | `2001:db8:4a1::4` | **missed** | missed |
| 5 | First value of a comma list: `…::5, …::6` | `2001:db8:4a1::5` | **missed** | missed |
| 6 | Last value of the same list | `2001:db8:4a1::6` | found | missed |
| 7 | Brackets with a port: `[2001:db8:4a1::7]:443` | `2001:db8:4a1::7` | **missed** | missed |
| 8 | Key=value: `src=2001:db8:4a1::8` | `2001:db8:4a1::8` | **missed** | missed |
| 9 | Pipe-separated: `2001:db8:4a1::9\|tcp\|443` | `2001:db8:4a1::9` | **missed** | missed |
| 10 | Quoted: `"2001:db8:4a1::a"` (JSON: single quotes) | `2001:db8:4a1::a` | **missed** | missed |
| 11 | List item / compact JSON object | `2001:db8:4a1::b` | found | missed |
| 12 | List item / array in compact JSON | `2001:db8:4a1::c` | found | missed |

Case 1 appears twice in each file and must be stored once.

The two IPv6 CIDR cases are `2001:db8:4a1:100::/56` (in a cell or element) and `2001:db8:4a2::/48` (end of a sentence).

### Must NOT be pulled (any build, any File Type)

| Value | Why |
|---|---|
| `00:1a:2b:3c:4d:5e` | MAC address |
| `10:45:30` | Time |
| `fe80::4a1:2%eth0` | IPv6 with a zone ID; not supported, same as before |
| `2001:db8:4a1::12345` | Invalid: a 5-digit group |
| `::/0` | Catch-all range; rejected on purpose |
| `interface::1` | Code text |

## Not covered by these files (unchanged behavior, not part of this fix)

- An IPv4 address directly before a sentence-ending period (`block 192.0.2.42.`) is not pulled with any File Type. The files therefore put IPv4 mid-sentence.
- With File Type Plain Text, a URL wrapped in a tag or quotes (`<td>http://…</td>`, `"http://…",`) gives no Domain or URL. The files put the URL in a sentence, with spaces around it.
