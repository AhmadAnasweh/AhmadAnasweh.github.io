---
title: "🦅 Hayabusa GUI — Windows event log investigation"
category: my-tools
status: in-use
tags: [hayabusa, evtx, sigma, dfir, windows, timeline, kibana, threat-intel]
updated: 2026-12-30T22:05:24Z
created: 2026-11-29T06:00:00Z
---

# 🦅 Hayabusa GUI — Windows event log investigation

**Hundreds of EVTX files. One investigation you can follow, and a timeline you can paste into the report.** Hayabusa GUI is my unofficial front end for [Hayabusa](https://github.com/Yamato-Security/hayabusa) by Yamato Security. Point it at a folder of Windows event logs from many endpoints (or at Hayabusa results you already have): it runs Hayabusa 4.4.0 with the pinned rule set (Hayabusa's own rules plus the complete SigmaHQ Windows set), your own Sigma rules and community packs, and turns the result into a Kibana-style search, timelines, an alert channel, a network topology, device pages, baseline anomalies, a process tree and an attack summary.

![Hayabusa GUI in one minute: start it, analyse a folder of event logs, search, mark, build the attack timeline, export](/notes/files/hayabusa-gui-demo.gif)

**It is a local web app.** Double-click `Hayabusa-GUI.exe` and it opens in your browser, on this computer only (`127.0.0.1`). Right-click any detection, on any page, to put it on the **Hayabusa Timeline**: it sorts itself, also when you find something earlier later on, and goes into Word with **Copy image**.

**One file, offline by default.** `Hayabusa-GUI.exe` contains Hayabusa, its rules and the whole web interface; there is nothing to install and nothing is loaded from the internet. The tool makes **no network connection** unless you start a threat-intelligence lookup yourself. Evidence files are only ever opened for reading.

> **This page is the manual, mostly in moving pictures.** All 37 are in the program, too (**F1**). They show the real program on a made-up company; the film above and the still pictures use the public [hayabusa-sample-evtx](https://github.com/Yamato-Security/hayabusa-sample-evtx) data set (real attack recordings published by Yamato Security; 68 hosts, 40,653 detections). No real investigation data is shown.

## Download

- **[Download Hayabusa GUI 2.2.0 for Windows](https://github.com/AhmadAnasweh/Hayabusa-GUI/releases/latest)** (`Hayabusa-GUI-2.2.0-windows-x64.zip`, 38 MB). SHA-256: `da1321d7a474dae7b04d808c06d62bd65a9232dbf36c83956f9d560ba426a177`
- `Hayabusa-GUI.exe` SHA-256: `b100245a621d1a2d49f93ece08c3de5d7fd2da50cec1039be9adbc6f0abba39a`
- [Source code](https://github.com/AhmadAnasweh/Hayabusa-GUI) (AGPL-3.0, like Hayabusa), [user guide](https://github.com/AhmadAnasweh/Hayabusa-GUI/blob/main/docs/user-guide.md), [changelog](https://github.com/AhmadAnasweh/Hayabusa-GUI/blob/main/CHANGELOG.md), [known limitations](https://github.com/AhmadAnasweh/Hayabusa-GUI/blob/main/docs/known-limitations.md), [test report](https://github.com/AhmadAnasweh/Hayabusa-GUI/blob/main/reports/TEST_REPORT.md).

**Contents:** [New in 2.2](#new-in-22) · [1. Start](#_1-start) · [2. Read the alerts](#_2-read-the-alerts) · [3. Search](#_3-search) · [4. Put it on the timeline](#_4-put-it-on-the-timeline) · [5. Build the timeline](#_5-build-the-timeline) · [6. Choose the time](#_6-choose-the-time) · [7. Look around the case](#_7-look-around-the-case) · [8. Write it down, export it](#_8-write-it-down-export-it) · [9. Make it yours](#_9-make-it-yours) · [10. With an antivirus](#_10-with-an-antivirus) · [11. Security and privacy](#_11-security-and-privacy) · [12. Shortcuts](#_12-keyboard-shortcuts)

## New in 2.2

- **Moving pictures everywhere.** Every page shows on top what can be done there, until you press *Got it*; the start page shows the way from the logs to the report; **F1** has all of them, beside your work.
- **No more half-empty cases.** One file that an antivirus would not let anybody open used to end the whole analysis: detections, but no process tree, devices, topology or anomalies. Such files are left out and named now, and **Read the events now** completes older cases with one click.
- **No detections is never mistaken for clean logs.** When Hayabusa was stopped before it had finished, every page says so.
- **An alert starts with what happened**: the command, the program, the user. The rule and its files are at the bottom. **Show in process tree** leads to its process.
- **Hold the mouse and pull** over alerts to select them, in every list and on the detection timelines. **Select all** takes everything. A double click only shows the details.
- **↓ and ↑** go through the events of a detection timeline with their details open.
- **Custom events** on the timeline, for what the logs do not hold.
- **Phase, verdict and note of a detection are in every export of the case**, and on the Annotations page.
- **Eleven themes**, among them Windows 11 dark and light.
- **Half a window** works without flicker, and any number of windows can be open.
- Tested end to end in Chrome and Edge with a real mouse and keyboard: 434 tests passed, 119 bugs found and fixed since the work on 2.0 began ([test report](https://github.com/AhmadAnasweh/Hayabusa-GUI/blob/main/reports/TEST_REPORT.md)).

**2.1** brought the eight templates, the two export versions, editing many timeline entries at once and the exact threat name of Defender detections; **2.0** made it a web app with the Kibana-style search, marking on every page and the Hayabusa Timeline. Everything is in the [changelog](https://github.com/AhmadAnasweh/Hayabusa-GUI/blob/main/CHANGELOG.md).

## 1. Start

1. Download the zip and extract it to a folder of your choice (for example `C:\Tools\Hayabusa-GUI-2.2.0`). Keep cases on an SSD.
2. Double-click `Hayabusa-GUI.exe`. Your default browser opens on `http://127.0.0.1:<port>`, already signed in. (The program is not signed: Windows may say "Windows protected your PC" the first time. Compare the SHA-256 above with `Get-FileHash`, then *More info* → *Run anyway*.) **The very first start takes longer**, with nothing to see: Hayabusa and its 5,000 rules are unpacked once, in some seconds on an SSD and up to a minute on a hard disk.
3. Starting it again opens another signed-in tab. Its icon in the notification area opens one too; right-click the icon or press **Quit** in the header to stop it (marks, timeline and settings are saved and come back next time). Closed all tabs? It ends by itself after 30 minutes.

### Analyse event logs

From a folder with .evtx files to a case.

<img src="/notes/files/hayabusa-gui-how-new-case.gif" alt="Analyse event logs: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Give the case a name and choose where it is kept.
2. Add the folder with the .evtx files. Subfolders are searched too, and the files are only read.
3. Press "Create case and analyse", and choose extra Sigma rules if you want.
4. When the bar is full, every page of the case is ready: "Open the alerts".

### Use your own Sigma rules

They run beside the 5,000 that are built in.

<img src="/notes/files/hayabusa-gui-how-own-rules.gif" alt="Use your own Sigma rules: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Press "Start analysis": the question which rules shall run comes first.
2. Choose "Yes, run my rules" and add the folder with your .yml files. It says at once how many of them can be used.
3. Community packs are ticked on or off below.
4. What your rules find is on the Alerts page and on the Custom Sigma timeline.

### Open results of Hayabusa you already have

A CSV or JSON timeline, for example of a colleague.

<img src="/notes/files/hayabusa-gui-how-import.gif" alt="Open results of Hayabusa you already have: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Under "Import Hayabusa results" give the case a name and choose where it is kept.
2. Add the file that csv-timeline or json-timeline has written, with any profile.
3. Press "Import as a new case". Searching, marking, the timeline and the exports work with it.
4. What needs the log files themselves (process tree, devices, network topology) stays empty.

## 2. Read the alerts

What needs eyes first: the hits of your own Sigma rules and of the community packs, baseline anomalies, and Hayabusa's high and critical detections, one card for each rule on each computer.

### Read an alert

The command, the user and the process come first.

<img src="/notes/files/hayabusa-gui-how-read-alert.gif" alt="Read an alert: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Click an alert (on the Hayabusa Timeline: double-click it).
2. On top: what was run, by which program and which user. The words the rule looks for are highlighted.
3. "Show in process tree" and "±5 min" show what happened around it.
4. The rule, its file and the evidence hashes are at the bottom.

### Work through the alerts

Acknowledge, escalate, false positive.

<img src="/notes/files/hayabusa-gui-how-triage.gif" alt="Work through the alerts: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. A card stands for one rule on one computer. "Show events" opens what is behind it.
2. "Acknowledge" and "False positive" take the card off the open ones; "Escalate" marks it and keeps it there.
3. "Status" at the top shows again what was put away.
4. "Mark all …" puts every event of the card on the timeline at once.

### Say what an alert is

Malicious, suspicious, benign, false positive.

<img src="/notes/files/hayabusa-gui-how-verdict.gif" alt="Say what an alert is: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Right-click an alert, on any page, and choose "Verdict".
2. "Add note…" in the same menu keeps the reason.
3. The sign of the verdict stands in every list, and it can be searched for: Verdict:malicious.
4. The Annotations page lists them all, and they are in every export.

## 3. Search

A Kibana Discover over every detection of the case. Type KQL (`Level:crit`, `EventID:4624 and LogonType:10`, `MitreTactics:*Lateral*`, `"psexec"`) or switch to Lucene; every Hayabusa column and every event field is a field, and so are your marks (`Phase:`, `Verdict:`, `OnTimeline:true`). The histogram shows when the hits happened: drag across it to set the time range for every page. **Raw events** searches every record of the log files, also those without a detection.

![The Search page](/notes/files/hayabusa-gui-2-02-search.png)

### Search like in Kibana

Every field of every detection.

<img src="/notes/files/hayabusa-gui-how-search.gif" alt="Search like in Kibana: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Type a query, for example Level:crit or EventID:4624 and LogonType:10. Fields and values are suggested while you type.
2. Click a field on the left for its most frequent values; ⊕ and ⊖ filter for them.
3. Open a row with ▸ for all of its fields.
4. The three dots of a column copy all of its values.

### Filter with clicks

Without typing a query.

<img src="/notes/files/hayabusa-gui-how-filters.gif" alt="Filter with clicks: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Click a field on the left for its most frequent values. ⊕ shows only that value, ⊖ hides it.
2. Every filter stands under the query. Click it to turn it round, to switch it off for a moment or to pin it.
3. A pinned filter also counts for the alert list of the Hayabusa Timeline.

### Arrange the results

The columns you need, and their values on the clipboard.

<img src="/notes/files/hayabusa-gui-how-columns.gif" alt="Arrange the results: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. The + beside a field on the left makes it a column.
2. Double-click the line right of a title: the column becomes as wide as its data. Drag a title to move it.
3. The three dots of a column: "Copy the data" copies the values of all results, each one once, or with counts for Excel.

### Keep a search

Saved searches, and your last queries.

<img src="/notes/files/hayabusa-gui-how-saved-searches.gif" alt="Keep a search: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. ★ beside the query, then "Save the current search…". The query, the filters and the columns are kept.
2. A click on its name brings it back, in every case.
3. ⟲ lists your last queries.

### Look around an alert

What happened just before and after it.

<img src="/notes/files/hayabusa-gui-how-pivot.gif" alt="Look around an alert: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Right-click an alert and choose "Pivot".
2. "±5 minutes" shows everything around it, on all computers or on the same one. Or go on with the same user or the same rule.
3. "Surrounding events" in the same menu lists the ten before it and the ten after it.
4. ✕ beside the time at the top goes back to the whole case.

## 4. Put it on the timeline

Right-click works on any page: Search, Alerts, Attack summary, both timelines. Suggested phases from the MitreTactics of a detection are offered and never applied without your click. Every change can be undone (**Ctrl+Z**).

### Put an alert on the timeline

With an attack phase, or without one.

<img src="/notes/files/hayabusa-gui-how-add-to-timeline.gif" alt="Put an alert on the timeline: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Right-click an alert, on any page.
2. "Add to timeline" adds it as it is. "Add to timeline with a phase" also says which step of the attack it was.
3. Faster: point at the alert and press A, or Shift+A to choose a phase. The small + on the row does the same.
4. Wrong one? Ctrl+Z.

### Select many alerts at once

Hold the mouse and pull.

<img src="/notes/files/hayabusa-gui-how-select-many.gif" alt="Select many alerts at once: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Show only what you want, for example critical and high.
2. Hold the mouse button on an alert and pull over the others. The list scrolls on at its edge.
3. Right-click one of them: everything you do counts for all. Or drag them onto the timeline.
4. Ctrl+click adds single alerts. "Select all" (Ctrl+A) takes the whole list, also what is further down; on the Search page the box in the header does the same.

### Take everything a search found

All results at once.

<img src="/notes/files/hayabusa-gui-how-select-all.gif" alt="Take everything a search found: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Search or filter until only what you want is left.
2. The box in the header of the table, or Ctrl+A, selects every result, also those further down.
3. Right-click one of them: what you choose counts for all.
4. One Ctrl+Z takes all of it back.

### Pick events on a detection timeline

Pull a box over them, then right-click.

<img src="/notes/files/hayabusa-gui-how-select-events.gif" alt="Pick events on a detection timeline: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Press "Select events", or hold Ctrl.
2. Pull a box over the events you want.
3. Right-click them: onto the Hayabusa Timeline, with or without a phase.

### Add something that is not in the logs

A phishing mail, a call, a line of the firewall.

<img src="/notes/files/hayabusa-gui-how-custom-event.gif" alt="Add something that is not in the logs: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Press "+ Custom event" (or C).
2. Write what happened and when. Computer, user, command and where you know it from are optional.
3. It takes its place in time between the alerts.
4. The full-details export says that it was added manually.

## 5. Build the timeline

The alert list on the left, the timeline of what you marked on the right. Find something earlier later on, and the timeline moves it to its place, extends the time span, re-orders the phase boxes and animates the change.

![Hayabusa Timeline, one box for each phase](/notes/files/hayabusa-gui-2-08-timeline-boxes.png)

### Arrange the timeline

Move, delete, take notes, change the look.

<img src="/notes/files/hayabusa-gui-how-edit-timeline.gif" alt="Arrange the timeline: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Pull a box over entries, then Delete them or drag them to another place.
2. Double-click an entry for its details; right-click it for a note, a label or another phase.
3. Pick one of eight templates.
4. Every change can be undone with Ctrl+Z.

**Eight templates** show the same entries in different ways: *Vertical*, *Horizontal*, *Boxes* (each phase in its own card, in the order the attack happened), *Two sides*, *Kill chain* (the phases as arrows), *By host* (how the attack moved from computer to computer), and *Table* and *Story*, which are made for reports.

![Template: By host](/notes/files/hayabusa-gui-2-12-template-hosts.png)

### Change how the timeline looks

Eight templates, light and dark.

<img src="/notes/files/hayabusa-gui-how-templates.gif" alt="Change how the timeline looks: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. The small pictures above the timeline are the templates. One click changes it, nothing is lost.
2. "By host" shows how the attack moved from computer to computer; "Table" and "Story" are made for reports.
3. ☀ and ☾ switch the colours of the picture.

### Write on the timeline

Notes on events and on phases.

<img src="/notes/files/hayabusa-gui-how-notes.gif" alt="Write on the timeline: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Click an entry, then "Note…" in the bar at the bottom.
2. In Boxes and Kill chain a phase can have a note, too: click its title.
3. F2 gives an entry another title. The rule behind it stays.
4. Notes are in the copied picture and in both exports.

### Hide names before you share it

Computers, users and addresses.

<img src="/notes/files/hayabusa-gui-how-redact.gif" alt="Hide names before you share it: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Open "Options" above the timeline and tick "redact".
2. Computers, users, IP addresses and account numbers get stand-ins. The same name always gets the same one, so the story can still be followed.
3. The copied picture and every export of the timeline are masked in the same way.
4. Names that only you wrote, in a title or a note, are not known to the program: read them once more.

**Two versions to export**: *My timeline* (what you built: your times, phases, titles and notes) and *Full details* (the same plus everything about every alert: rule, threat name, computer, event, ATT&CK, all fields and the evidence), as Word, HTML, CSV, Markdown, PNG or SVG.

### Put the timeline into a report

As an image, or with everything about every alert.

<img src="/notes/files/hayabusa-gui-how-export.gif" alt="Put the timeline into a report: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. "Copy image", then Ctrl+V in Word.
2. "Export…" offers two versions: your timeline, or full details of every alert.
3. "redact" hides computer names, addresses and users first.

This is the pasted picture of a redacted horizontal timeline:

![The picture that Copy image puts on the clipboard (redacted)](/notes/files/hayabusa-gui-2-09-copy-image.png)

## 6. Choose the time

One time range for every page: set it on one, and all of them follow.

![Detection timeline with a selected range](/notes/files/hayabusa-gui-2-10-detection-timeline.png)

### Look at one period

One time range for every page.

<img src="/notes/files/hayabusa-gui-how-time-range.gif" alt="Look at one period: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Pull over the detection timeline: that period is selected, on every page.
2. The list below holds exactly its detections.
3. Click one for its details, then go through them with ↓ and ↑. After a click in the details the arrows scroll the details.
4. Drag the edges to change it. "Reset" goes back to the whole case.

### Go through events one by one

With the arrow keys, while the details stay open.

<img src="/notes/files/hayabusa-gui-how-arrow-keys.gif" alt="Go through events one by one: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Click an event, in the list or on the chart: its details open.
2. ↓ and ↑ go to the next and the previous one. Hold the key to run through many.
3. A puts the one you are looking at on the timeline.
4. After a click in the details the arrows scroll the details; a click on the list brings them back.

### Set the time exactly

One time range for all pages.

<img src="/notes/files/hayabusa-gui-how-time-picker.gif" alt="Set the time exactly: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Click the time at the top of the window.
2. Choose "Last 24 hours" and the like (counted back from the last event of the case), or type a start and an end.
3. ‹ and › go to the period before and after it, ⊖ makes it longer.
4. ✕ goes back to the whole case.

## 7. Look around the case

### See the whole attack on one page

The attack summary.

<img src="/notes/files/hayabusa-gui-how-summary.gif" alt="See the whole attack on one page: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. The cards count what was found in the case, or in the selected time range.
2. Click a row for its detections. Right-click it to put all of them on the timeline.
3. "What happened" tells the story in sentences. "sources" opens the events behind a sentence.

### Find out what started what

The process tree.

<img src="/notes/files/hayabusa-gui-how-process-tree.gif" alt="Find out what started what: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. In the details of an alert, press "Show in process tree".
2. The process is shown with everything above and below it.
3. Click any process for its command line, detections and connections.
4. Untick "only processes with detections" to see everything that ran.

### See the computers and who talked to whom

Devices and the network topology.

<img src="/notes/files/hayabusa-gui-how-devices.gif" alt="See the computers and who talked to whom: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Devices: every computer of the case, the most serious one first. Click one for its own page.
2. Network topology: who connected to whom, over which protocol.
3. Click a line for the logons behind it.

### Read the connections hour by hour

The time window of the network topology.

<img src="/notes/files/hayabusa-gui-how-hour-by-hour.gif" alt="Read the connections hour by hour: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Drag over the strip above the drawing: only the connections of that time are drawn.
2. "next ▶" goes on to the next period that has connections.
3. Click a line for the accounts and events behind it.
4. "whole case" shows everything again.

### Find what is unusual

The anomaly dashboard.

<img src="/notes/files/hayabusa-gui-how-anomaly.gif" alt="Find what is unusual: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Every computer is compared with its own normal days.
2. Click a rule to see only its findings.
3. Click a finding for the numbers and the events behind it.

### Follow an address, a user or a file

The indicator search.

<img src="/notes/files/hayabusa-gui-how-indicator.gif" alt="Follow an address, a user or a file: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Type an address, a user name, a file name or a hash.
2. Every computer it appears on lights up, with when and how often.
3. Right-click any value in the app and choose "Indicator search" to get here with it.

### Check addresses online

VirusTotal and AbuseIPDB, only when you want it.

<img src="/notes/files/hayabusa-gui-how-threat-intel.gif" alt="Check addresses online: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Enter your own key of VirusTotal or AbuseIPDB (both have a free plan). It is stored encrypted for your Windows account.
2. Press "Start lookup". Only the public addresses of the case are sent, nothing else.
3. Malicious addresses are then marked on every page.

## 8. Write it down, export it

### Tag something and write a note

Suspicious, benign, needs review.

<img src="/notes/files/hayabusa-gui-how-annotate.gif" alt="Tag something and write a note: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Open anything: a process, an event, a connection.
2. At the bottom of its details choose a tag, write a note and press "Save annotation".
3. The Annotations page lists all of them. They are saved in the case and go into the exports.

The whole case goes into HTML, PDF, Word, CSV or JSON, with the phase, verdict and note of every detection. The addresses and hashes of whatever you tagged as suspicious can be exported as a list, or as Sigma rules that Hayabusa runs in the next analysis.

### Export the case

HTML, PDF, Word, CSV, JSON.

<img src="/notes/files/hayabusa-gui-how-report.gif" alt="Export the case: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Choose from which severity on, and whether only for the selected time range.
2. Press a format. The file goes into the exports folder of the case.
3. Every export names the Hayabusa version, the rules and the SHA-256 of every log file.
4. For the attack timeline alone use "Export…" on the Hayabusa Timeline.

## 9. Make it yours

One state for everything: the time range, query, filters, selection, marks, timeline and page settings. Change it on one page, and every page and every window shows it.

### Change the look

Eleven themes, light and dark.

<img src="/notes/files/hayabusa-gui-how-themes.gif" alt="Change the look: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Press "Themes" at the top.
2. Click a theme: it applies at once, in every window.
3. T switches between light and dark. "Same as Windows" follows your Windows setting.

### Work with several windows

Everything stays in step.

<img src="/notes/files/hayabusa-gui-how-windows.gif" alt="Work with several windows: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Ctrl+click a page in the sidebar, or press ⧉: the page opens in a window of its own, for a second screen.
2. What you mark in one window is in the others at once. So are the time range and the filters.
3. The alert list and the graphic of the Hayabusa Timeline can each have their own window, too.

### Your own phases and colours

The steps of the attack, as you name them.

<img src="/notes/files/hayabusa-gui-how-phases.gif" alt="Your own phases and colours: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Open the settings: ⚙ at the top, in a small window behind ⋯.
2. Change a colour, a name or the order, or add a phase.
3. "Save phases": every mark and the timeline take the new colours.

### Save your setup

And come back to it with one click.

<img src="/notes/files/hayabusa-gui-how-defaults.gif" alt="Save your setup: moving picture" width="720" height="450" loading="lazy" style="height:auto">

1. Arrange the theme, the columns, the filters and the template as you like to work.
2. "Save as default" at the top (in a small window behind ⋯) keeps all of that.
3. "Default" brings it back, whatever was changed since. Marks and notes are never touched.

## 10. With an antivirus

Hayabusa's rules and its output quote real attack strings (Mimikatz command lines, PowerShell droppers), so an antivirus may step in. Hayabusa GUI never disguises its data and never gets around a block; it tells you what is missing:

- **Rule or log files that it does not let anybody open** are left out and named on the case page. Everything else is analysed.
- **Answers that it cuts out of the web traffic** between the browser and `127.0.0.1` (seen with Kaspersky's web protection): the page says so in the place of the answer, with **Try again**. A blocked request is not sent again for five minutes, so that it does not raise the same alert again and again.

If it bothers you: mark the program as trusted for `127.0.0.1`, or work in an analysis virtual machine, as your organisation's policy allows. Never disable your antivirus for it.

## 11. Security and privacy

- Listens on `127.0.0.1` only. Every start creates a new session token; the browser is signed in once by the launcher, and every API call carries the token, so other programs and web sites on the same computer cannot read your case. Foreign `Host` / `Origin` headers are refused, the page runs under a strict Content-Security-Policy, and the log keeps only method names and timings.
- Tabs from an earlier start say *This tab is no longer signed in* and never sign themselves in again: start Hayabusa GUI again for a new tab.
- No network connection unless you start a threat-intelligence lookup (only public IP addresses are sent).
- Evidence is opened read-only and hashed; every export records the Hayabusa version, rule set and input hashes.

## 12. Keyboard shortcuts

`F1` help · `1` Cases · `2` Alerts · `3` Attack summary · `4` Search · `5` Hayabusa Timeline · `6` Detection timeline · `7` Custom Sigma timeline · `8` Devices · `9` Network topology · `0` Process tree · `I` Indicator search · `Y` Anomaly dashboard · `V` Threat intel · `N` Annotations · `E` Export · `/` search · `A` / `Shift+A` onto the timeline, without or with a phase · `C` custom event · `↓` / `↑` next and previous event · `Ctrl+A` select all · `T` light / dark · `U` time zone · `Ctrl+Z` / `Ctrl+Y` undo / redo · on the Hayabusa Timeline `Delete` remove, `Alt+↑ / ↓` move, `F2` rename · `Esc` close · `?` all shortcuts. They work with any keyboard layout, also Arabic.
