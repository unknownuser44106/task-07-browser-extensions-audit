#	Browser	Extension Name	Publisher	Version	Permissions (key)	Keep/Remove	Reason
1	Chrome	uBlock Origin	Raymond Hill	1.55.x	Access all sites (needed for blocking)	Keep	Trusted, open-source, needed
2	Chrome	PDF Converter Pro	Unknown Dev	3.2.x	Read/change all data on all sites	Remove	Not needed; too broad perms
3	Firefox	Grammarly	Grammarly, Inc.	9.x	Read data on visited sites	Keep	Needed for writing; good reviews




# Task 7: Identify & Remove Suspicious Browser Extensions

**Objective:** Learn to spot and remove potentially harmful browser extensions.

## Tools Used
- Google Chrome
- Mozilla Firefox (optional)

## Steps I Performed
1. Opened the extensions manager:
   - Chrome: `chrome://extensions/`
   - Firefox: `about:addons` → Extensions
2. Reviewed each extension’s **Permissions**, **Publisher**, and user reviews.
3. Flagged extensions with broad permissions or poor/unknown reputation.
4. Disabled uncertain ones; removed unnecessary or suspicious ones.
5. Restarted the browser and checked for performance improvements.
6. Documented my findings in the table below.


## Detailed Log

| # | Browser | Extension Name | Publisher | Version | Permissions (key) | Keep/Remove | Reason |
|---|---------|----------------|-----------|---------|-------------------|-------------|--------|
| 1 | Chrome  |Copypaste |Publisher | 1.0.0 | Access all sites | Remove | Unused and unnecessary |
| 2 | Firefox |Add-on   |  Dev        | 2.1.4 | Read browsing history | Keep | Trusted and needed |

## How Malicious Extensions Can Harm Users
- **Data theft:** Read sensitive data from visited web pages.
- **Ad injection/tracking:** Insert unwanted ads or track browsing habits.
- **Phishing/redirects:** Change links or search engine to malicious ones.
- **Credential/session theft:** Steal cookies or login sessions.
- **Browser hijacking:** Change homepage, new tab, or search settings without consent.
- **Performance issues:** High CPU/memory usage, slow page loads, or browser crashes.

## Notes
I followed the **principle of least privilege** — if I don’t need it, I remove it.
