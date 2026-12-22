---
title: "🦅 Hayabusa GUI — Windows event log investigation"
category: my-tools
status: in-use
tags: [hayabusa, evtx, sigma, dfir, windows, timeline, kibana, threat-intel]
updated: 2026-12-22T06:00:00Z
created: 2026-11-29T06:00:00Z
---

# 🦅 Hayabusa GUI — Windows event log investigation

**Hundreds of EVTX files. One investigation you can follow, and a timeline you can paste into the report.** Hayabusa GUI is my unofficial front end for [Hayabusa](https://github.com/Yamato-Security/hayabusa) by Yamato Security. Point it at a folder of Windows event logs from many endpoints (or at Hayabusa results you already have): it runs Hayabusa 4.4.0 with the pinned rule set (Hayabusa's own rules plus the complete SigmaHQ Windows set), your own Sigma rules and community packs, and turns the result into a Kibana-style search, timelines, an alert channel, a network topology, device pages, baseline anomalies, a process tree and an attack summary.

![Hayabusa GUI in one minute: start it, analyse a folder of event logs, search, mark, build the attack timeline, export](/notes/files/hayabusa-gui-demo.gif)

**It is a local web app.** Double-click `Hayabusa-GUI.exe` and it opens in your browser, on this computer only (`127.0.0.1`). Right-click any detection, on any page, to mark its phase and verdict: the **Hayabusa Timeline** builds itself from what you mark, re-sorts itself when you find something earlier, and goes into Word with **Copy image**.

**One file, offline by default.** `Hayabusa-GUI.exe` contains Hayabusa, its rules and the whole web interface; there is nothing to install and nothing is loaded from the internet. The tool makes **no network connection** unless you start a threat-intelligence lookup yourself. Evidence files are only ever opened for reading.

> **This page is the manual.** The screenshots come from the 2.1 build on the public [hayabusa-sample-evtx](https://github.com/Yamato-Security/hayabusa-sample-evtx) data set (real attack recordings published by Yamato Security; 68 hosts, 40,653 detections). No real investigation data is shown.

## Download

- **[Download Hayabusa GUI 2.1.0 for Windows](https://github.com/AhmadAnasweh/Hayabusa-GUI/releases/latest)** (`Hayabusa-GUI-2.1.0-windows-x64.zip`, 29 MB). SHA-256: `7cbda89f3cee4f9a58b462dc4cfa641f0b4eb10f70d2167e26a48097762ae310`
- `Hayabusa-GUI.exe` SHA-256: `397fe2cbc66d67415493af7598bef261891d1fbbcd5c27792b6bf9adc7b4c86e`
- [Source code](https://github.com/AhmadAnasweh/Hayabusa-GUI) (AGPL-3.0, like Hayabusa), [user guide](https://github.com/AhmadAnasweh/Hayabusa-GUI/blob/main/docs/user-guide.md), [known limitations](https://github.com/AhmadAnasweh/Hayabusa-GUI/blob/main/docs/known-limitations.md), [test report](https://github.com/AhmadAnasweh/Hayabusa-GUI/blob/main/reports/TEST_REPORT.md).

**Contents:** [What's new](#whats-new-in-21) · [1. Start](#_1-start) · [2. Evidence or Hayabusa results](#_2-evidence-or-hayabusa-results) · [3. Search](#_3-search) · [4. Marking](#_4-marking-everywhere) · [5. Hayabusa Timeline](#_5-hayabusa-timeline) · [6. Detection timeline](#_6-detection-timeline) · [7. Windows and settings](#_7-one-store-many-windows) · [8. Other pages](#_8-other-pages) · [9. Security and privacy](#_9-security-and-privacy) · [10. Shortcuts](#_10-keyboard-shortcuts)

## What's new in 2.1

- **Edit many timeline entries at once**: hold the mouse and pull a box over them, then delete them, drag them somewhere else or move them to another phase. Every step is one **Ctrl+Z** (also with an Arabic or other non-Latin keyboard layout), and **Delete** works as you expect.
- **Notes on the timeline**: on every entry and on the phase boxes. **Reset** empties the timeline (and can be undone).
- **Eight templates** instead of three: Vertical, Horizontal, Boxes, Two sides, Kill chain, By host, Table and Story.
- **Two export versions**: *My timeline* (your times, phases, titles and notes) and *Full details* (the same plus everything about every alert), for Word, HTML, CSV, Markdown and as a picture.
- **The exact threat name** of Microsoft Defender detections (`Exploit:Script/IISNemes.A!gen`) in every list and on the timeline.
- **The detections of the selected range** are listed under the Detection timeline and the Custom Sigma timeline.
- **Search**: copy a whole column from its ⋮ menu (all values, unique, with counts); double-click a column line to fit it to its data.
- A request your antivirus blocked is not sent again and again, so it does not raise the same alert again and again.

## What was new in 2.0

- **Runs in your browser** (Chrome or Edge, tested), no WebView2. Any page or panel opens in its own browser window; all windows stay in sync.
- **Search** rebuilt as a Kibana Discover clone over every Hayabusa detection: KQL or Lucene, autocomplete with real values, did-you-mean, field statistics, filter pills, histogram, virtual results for 500k+ detections.
- **Marking everywhere**: right-click → phase (13 ATT&CK-style phases plus your own, each with a colour), verdict, add to timeline, note, pivots; suggestions from MitreTactics that are never applied without your click; undo / redo.
- **Hayabusa Timeline**: a split page (alert list + dynamic timeline builder) with vertical, horizontal and boxed layouts, free-text entries, pinning, redaction, and Copy image / PNG / SVG / Word / Markdown.
- **Detection timeline** fixed: drag selects a time range, every host lane is reachable, hover works everywhere.
- **Import Hayabusa results**: load a colleague's `csv-timeline` / `json-timeline` output as a case.
- Tested end to end in Chrome and Edge with a real mouse and keyboard: 41 bugs found and fixed along the way ([test report](https://github.com/AhmadAnasweh/Hayabusa-GUI/blob/main/reports/TEST_REPORT.md)).

## 1. Start

1. Download the zip and extract it to a folder of your choice (for example `C:\Tools\Hayabusa-GUI-2.1.0`). Keep cases on an SSD.
2. Double-click `Hayabusa-GUI.exe`. Your default browser opens on `http://127.0.0.1:<port>`, already signed in. A short guide appears the first time; **⌨** lists the keyboard shortcuts.
3. Starting it again opens another signed-in tab. Its icon in the notification area opens one too; right-click the icon or press **Quit** in the header to stop it (marks, timeline and settings are saved and come back next time). Closed all tabs? It ends by itself after 30 minutes.

**Antivirus:** Hayabusa's rules and its output quote real attack strings (Mimikatz command lines, PowerShell droppers). Microsoft Defender may quarantine files in a case folder, and products that scan web traffic (for example Kaspersky's web protection) may block the browser's connection to Hayabusa GUI on `127.0.0.1`; the header then says **⚠ Antivirus blocked N answers**. A blocked request is not sent again for five minutes, so the same page does not raise the same alert again and again. If it bothers you: switch off only the *notifications* of your antivirus for these events, mark the program as trusted for `127.0.0.1`, or work in an analysis virtual machine, as your organisation's policy allows. Never disable your antivirus for it.

## 2. Evidence or Hayabusa results

**New case** on the Cases page: a name, where to save it, and the evidence (folders or `.evtx` files: browse, or type / paste a path). **Start analysis** asks which extra rules to run (your Sigma folders, community packs, baseline rules), hashes every file, runs Hayabusa and builds the indexes. Already ran Hayabusa? **Import Hayabusa results** loads its CSV or JSON output (any profile) as a case; broken lines are skipped and listed.

![A colleague's Hayabusa CSV imported as a case, marked and laid out as phase boxes](/notes/files/hayabusa-gui-2-01-import.png)

## 3. Search

A Kibana Discover over every detection of the case. Type KQL (`Level:crit`, `EventID:4624 and LogonType:10`, `MitreTactics:*Lateral*`, `"psexec"`) or switch to Lucene; every Hayabusa column and every event field is a field, and so are your marks (`Phase:`, `Verdict:`, `OnTimeline:true`). The histogram shows when the hits happened: drag across it to set the time range for every page.

![The Search page](/notes/files/hayabusa-gui-2-02-search.png)

**Autocomplete** offers field names, operators and the real values of the case with their counts; mistakes are underlined with a one-click **Use …** fix.

![Autocomplete with values from the case](/notes/files/hayabusa-gui-2-03-autocomplete.png)

The field list shows each field's top values (⊕ / ⊖ add include / exclude filter pills); **▸** expands a row into a table of every field (or its JSON), with **Surrounding events** one click away. Columns can be added, dragged, resized and sorted; a **double-click on the line** right of a column makes it as wide as its data, and **⋮ → Copy the data** copies the values of the column from every result (all, unique, or unique with counts for Excel). **Export ▾** saves the whole result as CSV or JSON Lines.

![An expanded result](/notes/files/hayabusa-gui-2-04-expanded-row.png)

## 4. Marking everywhere

Right-click a detection on any page (Search, Alerts, Attack summary, both timelines): suggested phases from its MitreTactics come first, then **Mark as phase**, **Verdict**, **Add to timeline**, **Add note…**, **Pivot** (same computer, same user, ±5 minutes, same rule) and **Surrounding events**. Select several rows (Ctrl / Shift + click, or "Select all results") to mark them together. Every change can be undone (Ctrl+Z).

![The marking menu with suggestions from MitreTactics](/notes/files/hayabusa-gui-2-05-marking-menu.png)

Marked detections show their phase colour on every page, at once, in every window:

![Marked rows in Search](/notes/files/hayabusa-gui-2-06-marked-rows.png)

## 5. Hayabusa Timeline

The alert list on the left, the timeline of what you marked on the right. Mark something in Search and it is already here, coloured and in place. Find something earlier later on, and the timeline moves it to its place, extends the time span, re-orders the phase boxes and animates the change. Add free-text entries (+ Entry), rename, group repeats, write notes.

![Hayabusa Timeline, vertical layout](/notes/files/hayabusa-gui-2-07-timeline-vertical.png)

**Work on many entries together.** Hold the mouse on an empty place and pull a box over the entries (or hold Shift to start anywhere). Then press **Delete**, drag them to another place or onto another phase box, or use the bar at the bottom for a phase or a note. **Ctrl+Z** undoes each step.

![Several entries selected with the mouse](/notes/files/hayabusa-gui-2-11-select-entries.png)

**Eight templates** show the same entries in different ways. **Boxes** puts each phase in its own card, in the order the attack happened, with your notes on the entries and on the boxes:

![Hayabusa Timeline, boxes](/notes/files/hayabusa-gui-2-08-timeline-boxes.png)

**Kill chain** lines the phases up as arrows, **By host** shows how the attack moved from computer to computer, **Table** and **Story** are made for reports:

![Template: By host](/notes/files/hayabusa-gui-2-12-template-hosts.png)

**Copy image** puts the timeline on the clipboard as a sharp PNG (2×) to paste into Word. **Export…** offers two versions: **My timeline** (what you built, with your notes) and **Full details** (the same plus everything about every alert: rule, threat name, computer, event, ATT&CK, all fields and the evidence), as Word, HTML, CSV, Markdown, PNG or SVG. UTC or local time, any width, hostnames on or off, and **redact** (hosts, IPs and users become stable pseudonyms).

![Export: my timeline, or the full details](/notes/files/hayabusa-gui-2-13-export.png)

This is the pasted picture of a redacted horizontal timeline:

![The picture Copy image puts on the clipboard (redacted)](/notes/files/hayabusa-gui-2-09-copy-image.png)

## 6. Detection timeline

Every detection per host over time (all severities). **Drag** across the lanes to select a time range (also inside the current one, to narrow it down), drag its edges to resize it, its band on the axis to move it; presets and start / end boxes do the same. The wheel scrolls the host lanes; the wheel on the axis or Ctrl+wheel zooms. Hover anything for details; right-click to mark. **The list below** holds the detections of the selected range; click a square or a host name to list only those.

![Detection timeline with a selected range](/notes/files/hayabusa-gui-2-10-detection-timeline.png)

## 7. One store, many windows

One state for everything: the time range, query, filters, selection, marks, timeline and page settings. Change it on one page and every page and window shows it. **⧉** opens the current page in its own browser window (the Hayabusa Timeline can detach its list and its graphic separately); windows remember their size and position. **Save as default** stores your setup; **Default** returns to it (marks are never touched).

## 8. Other pages

The Alerts channel (your Sigma rules, community packs, baseline anomalies and Hayabusa's high / critical detections), the Attack summary, Devices, Network topology, Process tree, Indicator search, Anomaly dashboard, Threat intel (VirusTotal / AbuseIPDB with your own keys, off by default) and Export (HTML, PDF, Word, CSV, JSON, IOC list, Sigma) work as in 1.1, now in the browser. The [user guide](https://github.com/AhmadAnasweh/Hayabusa-GUI/blob/main/docs/user-guide.md) describes each of them.

## 9. Security and privacy

- Listens on `127.0.0.1` only. Every start creates a new session token; the browser is signed in once by the launcher, and every API call carries the token, so other programs and web sites on the same computer cannot read your case. Foreign `Host` / `Origin` headers are refused, the page runs under a strict Content-Security-Policy, and the log keeps only method names and timings.
- Tabs from an earlier start say *This tab is no longer signed in* and never sign themselves in again: start Hayabusa GUI again for a new tab.
- No network connection unless you start a threat-intelligence lookup (only public IP addresses are sent).
- Evidence is opened read-only and hashed; every export records the Hayabusa version, rule set and input hashes.

## 10. Keyboard shortcuts

`1` Cases · `2` Alerts · `3` Attack summary · `4` Search · `5` Hayabusa Timeline · `6` Detection timeline · `7` Custom Sigma timeline · `8` Devices · `9` Network topology · `0` Process tree · `I` Indicator search · `Y` Anomaly dashboard · `V` Threat intel · `N` Annotations · `E` Export · `/` search · `T` theme · `U` time zone · `Ctrl+Z` / `Ctrl+Y` undo / redo · on the Hayabusa Timeline `Delete` remove, `Ctrl+A` select all, `Alt+↑ / ↓` move · `Esc` close · `?` all shortcuts.
