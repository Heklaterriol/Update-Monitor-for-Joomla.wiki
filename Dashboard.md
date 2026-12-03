[Manual](Manual) › Dashboard

# Dashboard

The dashboard is the first page of the monitor (*Components → Update Monitor for Joomla*). It answers one question: **do I need to do something?**

## Layout from top to bottom

1. **Tabs:** Dashboard, Updates, Security checks, Statistics, History, Activity Log, Update Servers.
2. **Buttons:** *Run check now*, *Send test mail*, *Send test message to channels*, and the time of the last (successful) check.
3. **Banners** (only when something needs attention).
4. **Joomla card:** the Joomla update, or the confirmation that Joomla is up to date.
5. **Counters:** five small cards, each linking to its list.
6. **Extension updates** and **Recent activity**.

## Banners

| Banner | Meaning | What to do |
|---|---|---|
| **Red:** installed extensions match the list of vulnerable extensions | An extension on your site appears on the public Joomla list of vulnerable extensions | Open [Security Checks](Security-Checks#vulnerable-extensions) and act first |
| **Red:** scheduled checks are not running | No scheduled check succeeded within the maximum age (48 hours by default) | Read the causes listed in the banner, see [Troubleshooting](Troubleshooting#the-banner-says-scheduled-checks-are-not-running) |
| **Yellow:** the last scheduled check had errors, or nothing was recorded yet and a cause is visible | Something is wrong with the task, plugin or scheduler | Same as above |
| **Blue:** no scheduled check has run yet | Normal right after installation | Wait for the first scheduled run |
| **Yellow:** no check has run yet | The monitor has not checked anything | Press *Run check now* |

The warning about stopped checks only counts checks started by Joomla's scheduler. Pressing *Run check now* or opening the monitor does not hide it, so a broken cron job cannot be masked by your own visits. You can switch the warning off under [Settings](Settings#general).

## Joomla card

Shows the pending Joomla update as *installed version → available version*, with a mark for the size of the step (Patch, Minor, Major) and the severity if the release is a security release. Buttons lead to the release notes and to Joomla's own update page. If Joomla is up to date, the card says so and shows your version.

## Counters

Click a counter to open its list.

| Counter | Shows | Opens |
|---|---|---|
| **Pending updates** | All open updates that you have not ignored, including Joomla | Updates tab |
| **Security updates** | Open updates that fix a known security problem | Updates tab, filter *Security updates* |
| **Security risks** | Dangers that exist even without a pending update: vulnerable extensions, end-of-life software, disabled and outdated extensions. Information about update sources is not counted | Security checks tab |
| **Ignored** | Updates you chose to ignore | Updates tab, filter *Ignored* |
| **Resolved (last 30 days)** | Updates closed in the last 30 days (installed, replaced or removed) | History tab, filter *Resolved* |

**Security updates vs. security risks.** A *security update* is a fix you can install now. A *security risk* is a danger that is there whether or not a fix exists, for example a vulnerable extension without any patch, or a PHP version that no longer gets security fixes. Details: [Security Checks](Security-Checks).

## Extension updates

The ten most important open updates (by severity). If there are extension updates, a yellow button opens Joomla's own extension update page, where you install them. Joomla updates are shown in the card above, not in this table.

## Recent activity

The last ten entries of the [activity log](History-and-Statistics#activity-log).

## Check when opening

Opening the monitor starts a check automatically, so you always see current data. This happens

- only for Super Users (people who may run actions),
- at most once a minute,
- without ever sending an email or chat message.

You can switch this off under [Settings](Settings#general) (*Run a check when opening the component*).

## Home-screen module

The package adds the module **Update Monitor for Joomla - Dashboard** to the home screen of the Joomla administrator. It shows Joomla's status, the number of extension updates, security updates, security risks, the warning about stopped checks, and the time of the last check, plus a button to the monitor.

- It only reads stored data. It never starts a check or contacts a server.
- It is visible to users who may use the monitor.
- It is published automatically once, at installation. You can move it to another position, unpublish or delete it in the list of Administrator Modules; later updates will not change that.

---
← Previous: [Installation and Setup](Installation-and-Setup) | Next: [Updates and Ignoring](Updates-and-Ignoring) →
