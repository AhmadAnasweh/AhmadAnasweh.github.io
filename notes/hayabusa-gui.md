---
title: "🦅 Hayabusa GUI — Windows event log investigation"
category: my-tools
status: in-use
tags: [hayabusa, evtx, sigma, dfir, windows, threat-intel, virustotal, abuseipdb]
updated: 2026-11-29T06:00:00Z
created: 2026-11-29T06:00:00Z
---

# 🦅 Hayabusa GUI — Windows event log investigation

**Hundreds of EVTX files. One investigation you can follow.** Hayabusa GUI is my unofficial desktop front end for [Hayabusa](https://github.com/Yamato-Security/hayabusa) by Yamato Security. You point it at a folder of Windows event logs from many endpoints; it runs Hayabusa 4.4.0 with the pinned rule set (Hayabusa's own rules plus the complete SigmaHQ Windows set), your own Sigma rules and community packs, and turns the result into an alert channel, timelines, a network topology, device pages, baseline anomalies, a process tree, a Kibana-style search and an attack summary.

**One file, offline by default.** `Hayabusa-GUI.exe` contains Hayabusa and its rules; there is nothing to install. The tool makes **no network connection** unless you start a threat-intelligence lookup yourself (VirusTotal / AbuseIPDB, with your own API key). Evidence files are only ever opened for reading.

Hayabusa is the detection engine. Every detection is shown with its Sigma rule, rule ID, version, matched fields, severity and ATT&CK mapping. Baseline anomalies and threat-intel verdicts are computed by Hayabusa GUI and labelled as such; they are leads to check, not proof.

> **This page is the manual.** Every screenshot below comes from the released 1.1.0 build on a **synthetic demo case** (ACME: four fictional hosts over six days, built from a public attack-sample log, with documentation IP addresses 192.0.2.x). The threat-intel answers in the screenshots come from a local stand-in for VirusTotal and AbuseIPDB. No real investigation data is shown. The red numbered boxes mark what each step is about.

## Download

- **[Download Hayabusa GUI 1.1.0 for Windows](https://github.com/AhmadAnasweh/Hayabusa-GUI/releases/latest)** (`Hayabusa-GUI-1.1.0-windows-x64.zip`, 28 MB). SHA-256: `edd61bc88dcecf76dcc05e1def463c175fa824e2518876c2fecc7759e927728d`
- `Hayabusa-GUI.exe` SHA-256: `c7d6653ae9a2cd17100d81d25fe93ee572c96e73ad9e44a207de659644096b39`
- [Source code](https://github.com/AhmadAnasweh/Hayabusa-GUI) (AGPL-3.0, like Hayabusa), [user guide](https://github.com/AhmadAnasweh/Hayabusa-GUI/blob/main/docs/user-guide.md), [known limitations](https://github.com/AhmadAnasweh/Hayabusa-GUI/blob/main/docs/known-limitations.md).

**Contents:** [1. Install](#_1-install-and-first-start) · [2. Analyse evidence](#_2-create-a-case-and-analyse-evidence) · [3. Tabs](#_3-tabs-several-pages-open-at-once) · [4. Alerts](#_4-alerts) · [5. Search](#_5-search) · [6. Indicator search](#_6-indicator-search) · [7. Threat intel](#_7-threat-intel-virustotal-and-abuseipdb) · [8. First-seen rules](#_8-first-seen-rules-ba-015-and-ba-016) · [9. Network topology](#_9-network-topology) · [10. Other pages](#_10-timeline-devices-anomalies-export) · [11. Shortcuts](#_11-keyboard-shortcuts) · [12. Privacy and limits](#_12-privacy-and-limitations)

## 1. Install and first start

1. Download the zip and extract it to a folder of your choice (for example `C:\Tools\Hayabusa-GUI-1.1.0`). Keep cases on an SSD; the app tells you when a location is on a slow disk.
2. Double-click `Hayabusa-GUI.exe`. Windows 10 and 11 need the Microsoft Edge WebView2 runtime, which current Windows already has.
3. A short guide opens on the first start; **Guide** in the header shows it again, **⌨** lists the keyboard shortcuts.

**Antivirus:** Hayabusa's rules and its output quote real attack strings (Mimikatz command lines, PowerShell droppers), so Microsoft Defender may quarantine files in a case folder. On an analysis workstation, keep cases in a folder excluded from real-time scanning, as your organisation's policy allows. Never disable your antivirus for it.

## 2. Create a case and analyse evidence

A **case** is a folder (`<name>.case`) that holds everything about one investigation: the database, the search index, Hayabusa's own output (kept as evidence, with SHA-256 checks) and your notes. Create one on the start page with a name and a location, or open an existing case.

![The case page of the demo case](/notes/files/hayabusa-gui-01-case.png)

*The case page: evidence, hosts and clocks, provenance (exact Hayabusa build and rule commit). The pages are on the left; each has a key. [Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-01-case.png).*

1. **Add folder…** (or type / paste a path, or drag folders onto the window). Subfolders are searched for `.evtx` files; a folder per endpoint works well.
2. Press **Start analysis**.

![Evidence chosen, ready to start](/notes/files/hayabusa-gui-02-add-evidence.png)

*Evidence added. [Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-02-add-evidence.png).*

Before every analysis a dialog asks which rules run besides Hayabusa's built-in set: **your own Sigma rules** (any folder of `.yml`; generic Sigma is converted for Sysmon and built-in logs), the bundled **community packs**, and the **built-in baseline rules**. At the bottom it **offers threat intelligence**: tick it and enter your VirusTotal and/or AbuseIPDB API key (or use the saved one) to check every public IP address of the case as soon as the analysis is done (see [section 7](#_7-threat-intel-virustotal-and-abuseipdb)).

![The dialog before an analysis, with the threat-intel offer](/notes/files/hayabusa-gui-03-analysis-dialog-intel.png)

*① Optional threat intelligence, asked before the analysis starts. [Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-03-analysis-dialog-intel.png).*

The progress bar shows files, bytes, events and detections with an estimated time; you can keep working while it runs.

## 3. Tabs: several pages open at once

Every page opens in a **tab**, like pages in a browser or searches in Kibana Discover. A tab keeps everything as you left it: the query, filters, time range, results, scroll position and its own detail panel. Jump between tabs and nothing is reloaded or lost.

- Click a page on the left to go to its tab. **Ctrl+click** or **middle click** a page (or **＋** at the end of the tab bar) to open it in a **new tab**: two Search tabs, three Indicator searches, each with its own time range.
- Drill-downs ("Show in search", "Open evidence events", "Indicator search for this value") open a new tab, so the page you came from stays as it was.
- Close a tab with **✕**, a middle click or **Ctrl+W**; **Ctrl+Tab** switches. Right-click a tab to duplicate it, move it or close the others; drag to reorder.
- The tabs of a case are remembered: open the case again tomorrow and they are back.

![Two Search tabs and other pages open](/notes/files/hayabusa-gui-09-two-search-tabs.png)

*① Two Search tabs side by side with their own queries; ② Ctrl+click a page for a new tab. [Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-09-two-search-tabs.png).*

Every page fits the window: long lists scroll inside their own box instead of making the page endless.

## 4. Alerts

The **Alerts** page is the alert channel: one card per rule and host, from your own Sigma rules, community packs, IOC lists, the baseline rules and Hayabusa's high/critical detections. Each card says what was detected, on which host and file, which rule caught it, the key fields, and lets you **acknowledge**, **escalate** or mark a **false positive**. **Show events** opens the raw events in a new Search tab.

![Alerts with a first-seen alert](/notes/files/hayabusa-gui-04-alerts.png)

*① The tab bar; ② a first-seen alert (BA-015) raised by the threat-intel rules. [Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-04-alerts.png).*

## 5. Search

Search over all **detections** and all **raw events**, the way Kibana Discover works.

![The Search page](/notes/files/hayabusa-gui-05-search.png)

*① Query bar; ② histogram of the hits; ③ the fields of the results; ④ detections or raw events. [Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-05-search.png).*

**The query bar** takes free text and `Field:value` together. Field names work in any letter case and Windows paths work as typed:

| You type | It finds |
| --- | --- |
| `mimikatz` | the word anywhere in the event |
| `administrator EventID:4625` | failed logons that mention administrator |
| `EventID:4624 AND LogonType:3` | network logons |
| `image:svchost.exe` | `Image` (any letter case) |
| `C:\Windows\Temp\x.exe` | the path as typed |
| `User:"NT AUTHORITY\SYSTEM"` | backslashes inside quotes as typed |
| `(EventID:4624 OR EventID:4625) AND NOT host:DC01` | logons anywhere except DC01 |
| `powershell -enc` | the text "-enc" (a command-line switch) |
| `NOT EventID:4624` | everything except 4624 |

When the tool had to adjust what you typed (field names, quoting), the line *searched as* shows the exact query it ran.

**Right-click any value** (host, Event ID, channel, or any field in the *Event data* column) for **Include**, **Exclude**, **Contains**, **Does not contain**, search it in a new tab, run an Indicator search for it, or copy it. In a Search tab the filter is added to that search; on any other page it opens a new Search tab.

![Right-click on an Event ID](/notes/files/hayabusa-gui-06-search-right-click.png)

*① Right-click a value, here Event ID 4624; ② the menu. [Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-06-search-right-click.png).*

**No syntax needed:** **＋ Add filter** opens a form. Pick a field (the fields of this case, those in the current results first), an operator and a value (the most common values in the results are offered):

![The filter builder](/notes/files/hayabusa-gui-07-filter-builder.png)

*① Field, ② operator (is, is not, contains, does not contain, is one of, is none of, exists, does not exist, is between), ③ value. [Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-07-filter-builder.png).*

*Is* matches the whole words of the value (letter case does not matter); *contains* also inside words (`mimi` finds `mimikatz.exe`). Filters show as pills under the query bar: click one to edit it, **±** switches include/exclude, **●** switches it off without removing it, **✕** removes it.

![Filter pills](/notes/files/hayabusa-gui-08-filter-pills.png)

*① An exclude filter (from the right-click menu) and a "contains" filter (from the builder). [Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-08-filter-pills.png).*

**Histogram:** drag across the bars to search only that period; click one bar for its bin. **Fields:** click a field for its most common values with **＋** / **－**, or *Add as column*. Each Search tab has its own time range (From / To, *Whole case*, *Timeline selection*).

Click a row for its details. The detail panel opens **inside the tab**, next to the results; hover a value and press **＋** / **－**, or right-click it.

![The detail panel inside a Search tab](/notes/files/hayabusa-gui-10-detail-panel.png)

*① The raw event of the selected row: detections on it, source file with SHA-256, every field. [Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-10-detail-panel.png).*

## 6. Indicator search

Type any value (IP address, user, file name, hash, host or text) to see **where it appears in the case**: hosts light up on the map, the activity strip shows when, and the lists at the bottom give the events, detections, rules and related values. The lists scroll in their own box, so the map stays in view; every Indicator search tab has its own value and time range.

![Indicator search for an IP address](/notes/files/hayabusa-gui-11-indicator-search.png)

*① The value; ② its threat-intel verdict and country; ③ events, detections, rules and related values. [Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-11-indicator-search.png).*

## 7. Threat intel: VirusTotal and AbuseIPDB

Optional and **off by default**. The **Threat intel** page (key **V**) lists every IP address of the case: how often it connected in and out, successful logons from it, which hosts it touched and when. When you start a lookup, the **public** addresses are checked with VirusTotal and/or AbuseIPDB.

1. Open **API keys & settings**, paste your VirusTotal key ([get one](https://www.virustotal.com/gui/my-apikey)) and/or your AbuseIPDB key ([get one](https://www.abuseipdb.com/account/api)). **Test** checks a key without sending case data; **Save** stores it encrypted with Windows DPAPI for your Windows account. Keys are never written into a case or an export.
2. Set the **requests per minute** of your plan (VirusTotal public API: 4 a minute, 500 a day; AbuseIPDB free: 1,000 checks a day).
3. Edit the **high-risk countries** if you need to.

![Threat intel settings](/notes/files/hayabusa-gui-12-intel-settings.png)

*① Your API keys; ② the high-risk countries; ③ the first-seen rules and their window. [Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-12-intel-settings.png).*

4. Tick the services and press **Start lookup**. Addresses are checked most relevant first (logons from them, then inbound connections). **Stop** stops after the current request; **Continue** checks the rest later (for example when the daily quota is reset).

![Threat intel results](/notes/files/hayabusa-gui-13-intel-results.png)

*① Start / stop and progress per service; ② verdict counts (click a card to list only those); ③ the table: verdict, country, VirusTotal engines, AbuseIPDB confidence, owner and the reason. [Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-13-intel-results.png).*

**Verdicts** (Hayabusa GUI's reading of the answers, with the reason shown):

| Verdict | When |
| --- | --- |
| **malicious** | VirusTotal: 3 or more engines say malicious, **or** AbuseIPDB confidence ≥ 75 %, **or** the address is in a **high-risk country** |
| **suspicious** | VirusTotal: 1–2 engines malicious (or 2+ suspicious), **or** AbuseIPDB 25–74 % |
| **clean** | checked, none of the above |
| **not checked** | no answer yet |

The default **high-risk countries** are the Netherlands, Russia, Ukraine, China, Singapore, Thailand, Vietnam and Iran (NL, RU, UA, CN, SG, TH, VN, IR). An address registered there is marked malicious even when both services call it clean, so review it: a country is where an address is registered, not who used it. Changing the list changes the verdicts at once without new requests.

Click an address for an Indicator search (Ctrl+click: new tab). The verdict also appears in Indicator search and on the Network topology.

## 8. First-seen rules (BA-015 and BA-016)

Two built-in rules run after every lookup (switch them off or change the window in the settings):

- **BA-015, per device:** an internet address, or a **country**, connected to a device for the first time within the window (default **1 day**): nothing from it to that device in the 24 hours before.
- **BA-016, whole case:** the same for the case as a whole; the first device it reached is named.

With a 2-day window, "first time" means nothing from that address (or country) in the 2 days before. Inbound connections and logons always count; outbound connections count when the address is malicious or in a high-risk country. A device needs as many days of logs as the window before the connection, otherwise there is nothing to compare with and no alert is made. Severity is **high** for a high-risk country or a malicious address, **medium** for a new country or a suspicious address, **low** for a new address otherwise. The alerts appear on **Alerts** (see the screenshot in [section 4](#_4-alerts)) and on the **Anomaly dashboard**, with the exact reason ("country RU: never before in the logs; address 192.0.2.3: never before").

## 9. Network topology

Who connected to whom: case endpoints in the middle, the internet on the left, internal subnets and other hosts on the right; **Attack flow**, **Host-centric**, **Matrix** and **Entity graph** are other views of the same connections. The time window above it filters the drawing; hover a node to highlight its links, click it for details. Malicious addresses are drawn in red with their country.

![Network topology in the light theme](/notes/files/hayabusa-gui-14-topology-light.png)

*① Malicious addresses with their country; ② light / dark theme (key T). [Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-14-topology-light.png).*

## 10. Timeline, devices, anomalies, export

- **Hayabusa timeline** (key 4): detections of the built-in rules per host over time. **Shift+drag** selects a time range that the attack summary and exports use.

![Hayabusa timeline](/notes/files/hayabusa-gui-15-timeline.png)

*[Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-15-timeline.png).*

- **Devices** (key 6): every endpoint as a computer on a network map; click one for its own page (alerts, timelines, connections, anomalies, accounts, evidence files).

![Devices](/notes/files/hayabusa-gui-16-devices.png)

*[Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-16-devices.png).*

- **Anomaly dashboard** (key 8): the built-in baseline rules BA-001 to BA-016 (volume spikes against each host's own history, first-time contacts, logons after password guessing, rare processes, new services, and the first-seen threat-intel rules).

![Anomaly dashboard](/notes/files/hayabusa-gui-17-anomaly.png)

*[Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-17-anomaly.png).*

- **Export** (key E): HTML, PDF, DOCX reports, CSV/JSON timelines, IOC lists and Sigma rules, for the selected range or the whole case.

![Export](/notes/files/hayabusa-gui-18-export.png)

*[Open full size](https://ahmad.anasweh.com/notes/files/hayabusa-gui-18-export.png).*

## 11. Keyboard shortcuts

| Key | Action |
| --- | --- |
| `1`–`9`, `0`, `I`, `V`, `N`, `E` | pages (the key is shown next to each) |
| Ctrl+click / middle click a page | open it in a new tab |
| Ctrl+W · Ctrl+Tab | close the tab · next tab |
| `/` | Search: type a query |
| right-click a value | include / exclude / contains / copy / Indicator search |
| `T` · `U` | dark / light theme · UTC / local time |
| Shift+drag on the timeline | select a time range |
| Esc | close the detail panel, menu or dialog |

## 12. Privacy and limitations

- **No network access** unless you start a threat-intel lookup; then only **public** IP addresses are sent (never private, loopback, link-local or documentation addresses), one per HTTPS request through Windows' own TLS, to the services you choose. API keys are encrypted with Windows DPAPI.
- Evidence files are opened read-only and hashed (SHA-256) before the analysis; Hayabusa's own output is kept in the case and re-verified when you open a detection's original line.
- Baseline anomalies, first-seen alerts and threat-intel verdicts are statistics and lookups, not detections: check them.
- With the VirusTotal public API (500 lookups a day), a case with more than 500 public addresses takes more than one day; *Continue* picks up where it stopped.
- The full list is in [known limitations](https://github.com/AhmadAnasweh/Hayabusa-GUI/blob/main/docs/known-limitations.md).

Hayabusa GUI is an unofficial tool and is not affiliated with Yamato Security. Hayabusa is © Yamato Security (AGPL-3.0); the detection rules are under the Detection Rule License 1.1; licences of every bundled component ship in the `licenses` folder.
