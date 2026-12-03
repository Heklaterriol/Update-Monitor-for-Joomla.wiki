[Manual](Manual) › History and Statistics

# History and Statistics

The monitor remembers what it saw. Four tabs show it from different angles.

## History

The **History** tab lists every update the monitor has ever recorded, newest first (up to the 300 most recent). The buttons above switch between **All** and **Resolved**.

| Column | Meaning |
|---|---|
| Name, Type | The extension |
| Installed / Available | Versions at the time, with the Patch / Minor / Major mark |
| Security | Severity, if any |
| Status | **Pending**, **Ignored** or **Resolved** (with the reason) |
| First detected | When the monitor first saw this update |
| Resolved | When it was closed |
| Notified | When it was announced; a number in brackets shows how often it was announced (for example after a severity increase) |

### Why an update is resolved

| Reason | Meaning |
|---|---|
| **installed** | The installed version reached the available version. This is the only reason that counts as "fixed" in the statistics |
| **removed** | The extension was uninstalled |
| **superseded** | A newer version of the same extension appeared; the older entry closes |
| **withdrawn** | The update disappeared from the server for three successful checks in a row without being installed |

To avoid wrong entries, the monitor closes nothing after a failed update search. An update that merely vanishes from the list stays open until one of the reasons above applies.

Each version of an extension is its own entry. An update that comes back (for example the server lists it again) is reopened.

## Statistics

The **Statistics** tab answers: *how quickly do we install updates?*

**Time to fix** is measured from the moment the monitor first saw an update until the new version was installed. Only entries resolved as *installed* count. Withdrawn, removed and replaced updates and ignored updates are left out.

Pick the period with the buttons: **30 days, 90 days, 1 year, All**. The period applies to fixed updates; the open updates are always current.

| Table | Shows |
|---|---|
| **Time to fix** | Per group (Critical, High, Medium, Low, Security (level unknown), No security info, and a total): number fixed, **median**, average, longest time, and the share fixed **within target** |
| **Open now** | Per group: how many are open, their average and longest age, and how many are **overdue** |
| **Oldest open updates** | The ten longest-waiting updates with age and target |
| **Last 6 months** | Per month: detected, fixed and the median time to fix |

Reading tips:

- The **median** is more honest than the average: one forgotten update can push the average up, the median shows the typical case.
- **Within target** compares each fix with the target of its group (see [Settings](Settings#remediation-targets)). Groups with target `0` are not evaluated.
- Durations: `h` hours, `d` days. `< 1 h` means under an hour.
- If you set a short [retention](Settings#retention) for resolved history, older fixes disappear from the statistics.

Reports (weekly, monthly) include the median time to fix of their period.

## Activity log

The **Activity Log** shows what the monitor did, newest first (the latest 300 entries).

| Column | Meaning |
|---|---|
| Date | When it happened |
| Level | **info**, **warning** or **error** |
| Event | The area: `check`, `detected`, `resolved`, `notification`, `reminder`, `report`, `ignore`, `security`, `channel`, `cleanup` |
| Message | What happened |

Use the log to find out why something did or did not happen. Typical lines and their meaning are explained in [Troubleshooting](Troubleshooting#reading-the-activity-log).

The log is cleaned automatically (see [Retention](Settings#retention)). **Clear activity log** deletes all entries at once; this cannot be undone. Passwords, tokens and webhook addresses are never written to the log.

## Update servers

The **Update Servers** tab lists the update sources that Joomla knows about:

| Column | Meaning |
|---|---|
| Update server | Name of the source |
| Extension | The extension it serves. Names are shown in readable form |
| Type | Kind of source (collection or extension) |
| Location | Address Joomla asks for updates |
| Enabled | Whether Joomla uses the source |
| Last checked | When Joomla last asked it |

Look here when an extension never shows updates: a disabled source, a very old *Last checked* date or an unexpected address explain it. The [information about update sources](Security-Checks#information-update-sources) on the Security checks tab points to the same problems.

---
← Previous: [Settings](Settings) | Next: [Troubleshooting](Troubleshooting) →
