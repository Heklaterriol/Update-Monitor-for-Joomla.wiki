[Manual](Manual) › Glossary

# Glossary

| Term | Meaning |
|---|---|
| **Activity log** | The monitor's own record of what it did, see [History and Statistics](History-and-Statistics#activity-log) |
| **Update source information** | The list at the bottom of the Security checks tab of extensions Joomla cannot check for updates. Information, not a warning |
| **Changelog** | A file in which an extension author lists what changed in a version, including security fixes |
| **Check** | One run of the monitor: ask for updates, read changelogs, run the security checks, record, announce. It is started by the *scheduler*, by *Run check now*, or by opening the monitor |
| **Channel** | A destination for messages besides email: Slack, Teams, Discord, Telegram or a webhook |
| **Cron job** | A task the server runs at fixed times. Used to start Joomla's scheduler |
| **End of life (EOL)** | The date after which a software version no longer gets security fixes |
| **Finding** | A *security risk* shown on the Security checks tab |
| **Ignore** | Setting an update aside, with a note and optionally a date, so it is not announced or counted as open |
| **Lazy Scheduler** | A Joomla feature that starts due tasks while visitors load pages |
| **Median** | The middle value of a list. The typical time to fix, not distorted by single outliers |
| **Overdue** | An update that has been open longer than the target for its severity |
| **Remediation target** | The number of days within which an update of a given severity should be installed |
| **Resolved** | An update that is no longer open, for one of four reasons: installed, removed, superseded, withdrawn |
| **Scheduled task** | An entry of Joomla's Scheduled Tasks that runs at an interval. The monitor's task starts a check |
| **Scheduler** | The part of Joomla that runs scheduled tasks when they are due |
| **Security risk** | A danger that exists without a pending update: vulnerable extension, end-of-life software, disabled and outdated extension |
| **Security update** | A pending update that fixes a known security problem, as stated by the extension author |
| **Severity** | The level of a security fix or risk: Low, Medium, High, Critical, or *level unknown* |
| **Site URL** | The address of your site, used for links in messages. Needed with cron |
| **Super User** | The highest Joomla user group. Receives emails by default if *Receive System Emails* is on |
| **Threshold** | The lowest severity that triggers a message |
| **Update server** | The address where an extension publishes its new versions. Joomla asks it for updates |
| **Vulnerable Extensions List (VEL)** | The public list of Joomla extensions with known vulnerabilities, maintained by the Joomla project |
| **Version step** | The size of an update: *Patch*, *Minor* or *Major*, derived from the version number |
| **Webhook** | An address that accepts messages from other programs over HTTP |
| **Web cron** | A service or address that triggers Joomla's scheduler from outside |

---
← Previous: [Privacy and Safety](Privacy-and-Safety) | [Back to the Manual](Manual)
