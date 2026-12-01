[Manual](Manual) › Updates and Ignoring

# Updates and Ignoring

## The update list

The **Updates** tab lists every open update: Joomla first, then the rest by severity. It has three views, selected by the buttons above the list:

| View | Shows |
|---|---|
| **Pending** | All open updates you have not ignored |
| **Security updates** | Open updates that fix a known security problem |
| **Ignored** | Updates you chose to ignore, with note and date |

### Columns

| Column | Meaning |
|---|---|
| **Name** | Name of the extension. A link opens the developer's information page when one is provided |
| **Type** | Component, Module, Plugin, Template, Library, Package, Language Pack or Joomla Core |
| **Installed / Available** | Your version and the new version, with a mark for the size of the step |
| **Security** | Severity of the security fix, with short notes from the changelog |
| **First detected** | When the monitor saw the update for the first time |
| **Age** | How long the update has been open. **Overdue** appears when it is older than your target for its severity |
| **Notified** | When the update was announced by email or channel |

## Marks

### Severity

| Mark | Meaning |
|---|---|
| **Critical, High, Medium, Low** | The update fixes a security problem. The level is the one the extension author states |
| **Security (level unknown)** | The author mentions a security fix but gives no level |
| *(none)* | No security information was published |

Severity exists only when the extension author publishes it in the changelog. **No mark does not mean the update is safe**; it means nobody said. How it works: [Security Checks](Security-Checks#severity-from-changelogs).

### Version step

| Mark | Example | Meaning |
|---|---|---|
| **Patch** | 5.2.1 → 5.2.2 | Usually bug and security fixes |
| **Minor** | 5.2.4 → 5.3.0 | Usually new features. Test before updating |
| **Major** | 5.4.0 → 6.0.0 | May break compatibility. Test on a copy of the site first |

The mark is derived from the first three numbers of the version. It is a rule of thumb: not every extension follows this scheme, and versions that cannot be read get no mark.

### Overdue

Each severity has a target in days (for example 7 days for *High*). An update that has been open longer than its target is marked **Overdue** in the list and counted on the [Statistics](History-and-Statistics#statistics) tab. Targets are set under [Settings](Settings#remediation-targets).

## Installing updates

The monitor does not install anything. Use Joomla's own pages: **Joomla Update** for Joomla and the extensions manager's **Update** page for everything else. The dashboard has a button that leads there.

## Ignoring an update

Some updates cannot be installed right now: the client has not approved it, the update needs testing, a major step must wait for a maintenance window. Ignore them instead of living with a permanent alert.

1. On the **Updates** tab press **Ignore…** next to the update.
2. Add a **note** (optional, up to 255 characters), for example *Waiting for the client's approval*.
3. Choose a **date** (optional) and press **Ignore**.

### What a date does

- **Without a date** the update stays ignored until it is installed or replaced by a newer version. Each ignore applies to **one specific version**: when a newer version appears, it is a new update and is reported as usual.
- **With a date** the update becomes open again after the end of that day (in the time zone of your site). It is then treated like a new update: it is announced again and reminders resume. The check that follows the date puts it back.

### What ignored means

Ignored updates are

- **not announced** by email or chat,
- **not reminded**,
- **not counted** as open in reports and statistics, but shown in their own counter,
- **still stored** in the history.

Find them under *Updates → Ignored*. There you can **edit** the note and date or press **Stop ignoring** to bring the update back immediately.

> Ignoring hides an update from alerts, not from your risk. Use dates so that nothing is ignored forever by accident.

---
← Previous: [Dashboard](Dashboard) | Next: [Security Checks](Security-Checks) →
