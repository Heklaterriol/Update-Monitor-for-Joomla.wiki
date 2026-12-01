[Manual](Manual) › Notifications

# Notifications

This page explains **what** is sent, **to whom**, **when** and **how often**. Chat tools and webhooks are covered in [Notification Channels](Notification-Channels); every option is listed in [Settings](Settings).

## What triggers a message

| Trigger | Sent to |
|---|---|
| A **new update** is detected | Email and channels |
| A known update gets a **higher severity** | Email and channels |
| An update stays open longer than the **reminder interval** | Email and channels |
| A **new security finding** appears (vulnerable extension, end of life) | Email and channels |
| A **weekly or monthly report** is due | Email and channels |

Channels only receive the events you select under *Options → Channels*.

## What a message looks like

Emails are built the same way every time:

- **Subject:** `[Site name] 2 new update notification(s)`. If any listed update is a security update, the subject starts with `[SECURITY: HIGH]` (the highest level shown).
- **Block "Joomla Core":** the Joomla update, in its own table.
- **Block "New updates":** updates that are new or became more severe, with a note such as *New* or *Security severity increased: Low → High*.
- **Block "Further open updates":** everything else that is still open, with *Open since* dates.
- Each table row shows name, type, installed and available version (with the Patch / Minor / Major mark), severity and notes.
- Links at the end open Joomla's update list and the monitor.

So one message always shows the **full picture**, with what is new on top.

## Who receives emails

### Default recipients

- All active **Super Users who have *Receive System Emails* switched on** in their profile (this can be switched off under [Settings](Settings#notifications)).
- Plus any **additional addresses** you list under *Options → Notifications*.

### Recipients per kind

Under *Options → Rules* you can name different recipients for four kinds of mail:

| Kind | Typical use |
|---|---|
| **Joomla Core updates** | The person who runs the server |
| **Extension updates** | The person who maintains the site |
| **Security findings** | Whoever is responsible for security |
| **Weekly and monthly reports** | Management or the client |

Rules:

- **Empty** means the default recipients.
- **Filled** means **only these addresses** receive this kind of mail.
- Separate addresses with a comma or a new line. Write `@superusers` to include the Super Users who receive system emails.
- If Joomla Core and extensions have the **same** recipients, they get one combined mail. If they are **different**, each group gets its own mail containing only its kind.

Example: *Joomla Core* → `server@example.com`, *Extension updates* → `@superusers, editor@example.com`. The server person gets a mail only for Joomla; the other group gets the extension updates.

## When messages are sent

| Check started by | Sends messages? |
|---|---|
| The **scheduled task** | If *Send emails after a scheduled check* is on (default). Also controls reminders and reports |
| **Run check now** | If *Send emails after a manual check* is on (default) |
| **Opening the monitor** | Never |

These two switches also govern chat messages. Updates found by a check that sends nothing are still stored; the next check that may send reports them.

## Thresholds

*Options → Rules* lets you decide **which updates trigger** a message:

| Option | Triggers for |
|---|---|
| All | Every new update, security or not (default) |
| Security updates only | Any update with a security note, whatever the level |
| Security: Low or higher | Low, Medium, High, Critical |
| Security: Medium or higher | Medium, High, Critical |
| Security: High or higher | High, Critical |
| Security: Critical only | Critical |

Good to know:

- A security update **without a level counts as Medium**.
- A threshold only decides what **triggers** a message. Every message still lists **all** open updates, so nothing disappears from sight.
- Updates below the threshold are **not marked as notified**. If you lower the threshold later, they are announced then.
- A second threshold applies to **security findings** (vulnerable extensions, end of life). For findings, *All* and *Security updates only* mean the same because every finding has a severity.

## No duplicates

- Each update is announced **once**. A second message follows only if the severity increases, or if a reminder is due.
- Two checks can never run at the same time, so overlapping runs cannot produce double messages.
- If no message could be delivered at all, the update is **not** marked as announced and is tried again at the next check.

## Reminders

An update that stays open is mentioned again after the **reminder interval** (7 days by default, `0` switches reminders off). The interval counts from the last announcement or reminder. A reminder lists all open updates. Reminders only come from scheduled checks, only after a successful check, and respect the threshold and the per-kind recipients. Ignored updates are never reminded.

## Reports

A report is a summary for people who do not read every alert. Switch weekly and/or monthly reports on under *Options → Status reports*.

- **Weekly:** sent by the first scheduled check on or after the weekday you choose, once per week.
- **Monthly:** sent by the first scheduled check on or after the day of the month you choose (1 to 28), once per month.

A report contains the number of open updates (by severity), the number newly detected and resolved in the period, the number of ignored updates, the **median time to fix**, and the list of open updates. Reports go to the *Recipients for weekly and monthly reports*. Thresholds do not apply.

## Testing

- **Send test mail** (dashboard) sends a short mail to the default recipients.
- **Send test message to channels** sends a short message to every configured channel, whatever events are selected.

Both buttons are for Super Users only.

---
← Previous: [Security Checks](Security-Checks) | Next: [Notification Channels](Notification-Channels) →
