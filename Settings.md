[Manual](Manual) › Settings

# Settings

All settings are in the **Options** of the monitor. Open the monitor (*Components → Update Monitor for Joomla*) and press **Options** in the toolbar. Only Super Users (and groups with the permission *Configure ACL & Options* for this component) can change them. Use **Save** to stay on the page or **Save & Close** to leave it.

The options are grouped in tabs: [General](#general), [Notifications](#notifications), [Channels](#channels), [Rules](#rules), [Status reports](#status-reports), [Retention](#retention), [Remediation targets](#remediation-targets), [Security checks](#security-checks) and [Permissions](#permissions).

The defaults suit most sites. If you change nothing but the scheduled task, the monitor already works.

## General

How checks run and how they look at the world.

| Setting | Default | What it does |
|---|---|---|
| **Search for updates before each check** | Yes | Starts the same search as the *Find Updates* button of Joomla's installer, so the monitor sees fresh data. It uses the *minimum stability* you set in the installer's options. Switch off only if something else refreshes Joomla's update list; the monitor then reads the cached list and may show old data. |
| **Read security info from changelogs** | Yes | Downloads the changelog of each pending update (one request each) to find security notes and their level. Without it you get no severity marks. Switch off to make checks faster or on networks that block the downloads. See [Security Checks](Security-Checks#severity-from-changelogs). |
| **Site URL (optional)** | empty | Address used in links of emails and messages, for example `https://www.example.com`. **Needed when checks start from a cron job**, because Joomla then does not know the address. Must start with `http://` or `https://`. |
| **Run a check when opening the component** | Yes | Opening the monitor starts a check, so the dashboard is current. It never sends messages, runs only for Super Users and at most once a minute. |
| **Detailed error messages in the activity log** | No | Adds the file name and line number to logged errors. Switch on when you troubleshoot or report a problem, then switch off again. |
| **Warn on the dashboard when scheduled checks stop** | Yes | Shows a banner if no *scheduled* check succeeded within the maximum age below. Switch off if you only check by hand. |
| **Maximum age of last successful check (hours)** | 48 | Used twice: for the warning banner, and as a safety net for reminders and reports, which are only sent if the last successful check is not older than this. Choose a value larger than your task interval: with a daily task, 48 tolerates one missed day. |

## Notifications

Who is told, and for which checks.

| Setting | Default | What it does |
|---|---|---|
| **Send emails after a manual check** | Yes | Whether the *Run check now* button may send messages. Also applies to channels. |
| **Send emails after a scheduled check** | Yes | Whether checks started by Joomla's scheduler may send messages. **Also controls reminders and reports.** Also applies to channels. |
| **Notify Super Users** | Yes | Sends to every active Super User who has *Receive System Emails* switched on in their profile. Switch off if only the addresses below should receive mail. |
| **Additional recipients** | empty | More addresses, separated by comma, semicolon or new line. Invalid addresses are ignored. |
| **Notify about new updates** | Yes | A new update triggers a message. Switch off to hear only about severity increases, reminders, findings and reports. |
| **Notify when security severity increases** | Yes | An update you already know about triggers another message when its severity goes up (for example from Low to High). |
| **Reminder interval (days)** | 7 | An update that stays open is mentioned again after this many days, counted from the last message. `0` switches reminders off. Only scheduled checks send reminders. |

Opening the monitor never sends messages, whatever you set here. Details: [Notifications](Notifications).

## Channels

Chat and webhook messages in addition to email. Each channel is off while its field is empty. Setup steps for each service: [Notification Channels](Notification-Channels).

| Setting | Default | What it does |
|---|---|---|
| **Events sent to channels** | New and changed updates, New security findings | Tick the events that go to channels: *New and changed updates*, *New security findings*, *Reminders*, *Weekly and monthly reports*. Applies to all channels. |
| **Slack incoming webhook URL** | empty | The webhook address of your Slack app. Treat it like a password. |
| **Microsoft Teams webhook URL (Workflows)** | empty | The HTTP POST address of a Teams workflow. |
| **Discord webhook URL** | empty | The webhook address of a Discord channel. |
| **Telegram bot token** | empty | Token from @BotFather. Needs the chat ID below. |
| **Telegram chat ID** | empty | Numeric chat ID (groups start with a minus sign) or `@channelname`. The bot must be a member of the chat. |
| **Generic webhook URL (JSON)** | empty | Receives a JSON document for every message. |
| **Webhook secret** | empty | If set, requests carry a signature header so the receiver can verify the sender. |
| **Allow the generic webhook on private networks or plain http** | No | By default every webhook must use `https://` and a public address. Switch on only for trusted internal receivers. |

Channels follow the two *Send emails after…* switches and the thresholds in [Rules](#rules). The recipient lists do not apply to them.

Values of the URL, token and secret fields are shown masked and are never written to the log.

## Rules

Which updates trigger a message, and who receives which kind of mail.

| Setting | Default | What it does |
|---|---|---|
| **Notify about updates from** | All | Threshold for new-update messages, channel messages and reminders: *All*, *Security updates only (any level)*, *Security: Low or higher*, *Medium or higher*, *High or higher*, or *Critical only*. A security update without a level counts as Medium. |
| **Notify about security findings from** | All | The same threshold for vulnerable-extension and end-of-life findings. For findings, *All* and *Security updates only* are equivalent. |
| **Recipients for Joomla Core updates** | empty | Only these addresses receive mails about Joomla updates. Empty = default recipients. |
| **Recipients for extension updates** | empty | The same for extension updates. |
| **Recipients for security findings** | empty | The same for vulnerable extensions and end of life. |
| **Recipients for weekly and monthly reports** | empty | The same for reports. |

Notes:

- A threshold only decides what **triggers** a message. Every message still lists all open updates.
- Updates below the threshold are not marked as notified; lowering the threshold later announces them.
- In the recipient fields separate addresses with comma or new line. `@superusers` stands for the Super Users who receive system emails.
- If Joomla Core and extensions have different recipients, they get separate mails.

Examples are on the page [Notifications](Notifications#who-receives-emails).

## Status reports

Summaries for people who do not read every alert.

| Setting | Default | What it does |
|---|---|---|
| **Weekly report** | No | Sends a report once a week. |
| **Weekly report: day of week** | Monday | The first scheduled check on or after this weekday sends the report. |
| **Monthly report** | No | Sends a report once a month. |
| **Monthly report: day of month (1-28)** | 1 | The first scheduled check on or after this day sends the report. The limit of 28 makes sure the day exists in every month. |

Reports are sent only by scheduled checks, only after a successful check, and only if *Send emails after a scheduled check* is on. They go to the *Recipients for weekly and monthly reports*. The day is evaluated in your site's time zone.

## Retention

How long the monitor keeps its records.

| Setting | Default | What it does |
|---|---|---|
| **Automatic cleanup** | Yes | Removes old entries. Runs at most once a day, during a scheduled check. |
| **Keep activity log (days)** | 90 | Log entries older than this are deleted. |
| **Keep resolved history (days)** | 365 | **Resolved** history entries older than this are deleted. `0` keeps them forever. Open and ignored updates are never deleted. |

Statistics use the history, so a shorter retention shortens the period you can evaluate.

## Remediation targets

How many days an update may stay open before it counts as **overdue**.

| Setting | Default |
|---|---|
| **Critical security updates (days)** | 2 |
| **High security updates (days)** | 7 |
| **Medium security updates (days, also used for unknown level)** | 30 |
| **Low security updates (days)** | 90 |
| **Updates without security info (days)** | 60 |

`0` means no target for that group. Targets mark updates as **Overdue** in the update list and drive the *Within target* column of the [statistics](History-and-Statistics#statistics). They do not trigger messages.

## Security checks

The checks that look beyond pending updates. Background: [Security Checks](Security-Checks).

| Setting | Default | What it does |
|---|---|---|
| **Check the Vulnerable Extensions List** | Yes | Compares installed extensions with the public list (extensions.joomla.org). No data about your site is sent. |
| **Check PHP, database and Joomla end of life** | Yes | Looks up support end dates at endoflife.date. Only the product name is requested. |
| **Show possible matches of the Vulnerable Extensions List** | No | List entries without a clear version range cannot be judged and are hidden to avoid false alarms. Switched on, they appear as *possible matches* (Low severity, not counted, no message). |
| **Show information about extensions without a working update source** | Yes | Lists, at the bottom of the Security checks tab, extensions without update server, with a disabled update server, or with a server not reached recently. This is information, not a warning, and is not counted as a risk. |
| **Update server not checked after (days)** | 7 | After how many days without a successful check an update server counts as *not checked recently*. |
| **Report disabled extensions that are outdated** | Yes | Lists disabled extensions that have a pending update. |
| **Send emails about new security findings** | Yes | Announces new vulnerable-extension and end-of-life findings, once each. Follows the *Send emails after…* switches. |

## Permissions

The standard Joomla permission tab for this component.

| Permission | Allows |
|---|---|
| **Access Administration Interface** | Opening the monitor and looking at all tabs; seeing the home-screen module |
| **Configure ACL & Options** | Everything above plus running checks, ignoring updates, sending test messages, clearing the log and changing the options |

Super Users have both. Give *Access Administration Interface* to people who should only watch, for example a colleague who reads the dashboard but must not change anything.

## Starting points

| Situation | Suggestion |
|---|---|
| One small site | Keep the defaults. Daily scheduled task, a cron job, reminder interval 7 days. |
| You only want to be woken up for real danger | Set *Notify about updates from* to *Security: High or higher* and add a Slack or Telegram channel for findings. Keep reminders on. |
| Agency with clients | Weekly report to the client address, *Recipients for extension updates* to the maintainer, *Recipients for Joomla Core updates* to the server person, Slack for the team. |
| Many updates pending that you cannot install | Ignore them with a note and a date instead of switching notifications off. |
| Intranet site without internet access | Switch off *Check the Vulnerable Extensions List* and *Check PHP, database and Joomla end of life*, and use *Site URL* for correct links. Update servers must still be reachable for Joomla itself. |

---
← Previous: [Notification Channels](Notification-Channels) | Next: [History and Statistics](History-and-Statistics) →
