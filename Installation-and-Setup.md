[Manual](Manual) › Installation and Setup

# Installation and Setup

About five minutes.

## Requirements

- Joomla 5 or 6
- PHP 8.1 or newer
- MySQL or MariaDB
- Working mail settings in Joomla (*System → Global Configuration → Server → Mail*) if you want emails
- A way to run Joomla's scheduler (see [Make the scheduler run](#make-the-scheduler-run))

## Install

1. Download `pkg_updatemonitor.zip` from the latest release.
2. In Joomla open *System → Install → Extensions*, switch to *Upload Package File* and drop the file in.
3. Joomla installs three things in one go:
   - the **component** (the monitor itself, under *Components*),
   - the **task plugin** that lets Joomla's scheduler start checks (it is enabled automatically),
   - the **dashboard module** for the Joomla home screen (it is published automatically once).

Updating works the same way: install the new package over the old one. Your data and settings are kept.

## Create the scheduled task

The task tells Joomla when to run a check.

1. Open **Scheduled Tasks** in the System menu and click **New**.
2. Choose the task type **Update Monitor for Joomla: check for updates**.
3. Give it a title and set the execution interval. **Once a day** is a good start; sites that need to react to security fixes quickly can run it twice a day.
4. Save and make sure the task is **enabled**.

> The task's interval says how often a check is *due*. It still needs Joomla's scheduler to be triggered; see the next section.

## Make the scheduler run

Joomla's scheduler does not run by itself. Choose one of three ways.

| Way | How it works | Good for |
|---|---|---|
| **Cron job** (recommended) | The server runs the scheduler at fixed times | Every site where you control cron |
| **Web cron** | An external service calls a secret address of your site | Hosting without cron access |
| **Lazy Scheduler** | Due tasks run in the background while visitors load pages | Busy sites; no setup besides switching it on |

### Cron job

Add a cron entry that runs every 5 minutes:

```
*/5 * * * * php /path/to/joomla/cli/joomla.php scheduler:run
```

Replace the path with the folder of your Joomla installation. Use the PHP version that matches your site; on some hosts the command is `php8.2` or a full path such as `/usr/bin/php8.2`. Most hosting panels have a page called *Cron Jobs* where you enter this.

Running every 5 minutes does **not** run the check every 5 minutes: it only lets Joomla look whether a task is due.

### Web cron

In the options of Scheduled Tasks you can enable *Web Cron* and set a secret key; Joomla then shows the exact address that an external cron service must call.

### Lazy Scheduler

In the options of Scheduled Tasks switch the *Lazy Scheduler* on. Due tasks then start when visitors load pages. With few visitors checks run late or not at all, and a check can slow down the page that happens to trigger it. For this reason a cron job is the better choice.

## First check

1. Open *Components → Update Monitor for Joomla*.
2. A first check starts at once. When it is done, the dashboard shows the result. This can take a minute because the update servers of all your extensions are asked.
3. Press **Send test mail** to confirm that email works. Emails go to every Super User who has *Receive System Emails* switched on in their profile.

## Set the Site URL (cron only)

Links in emails and chat messages need your site's address. When a check is started from a cron job, Joomla does not know it. Open **Options → General** and enter your **Site URL**, for example `https://www.example.com`. If your site lives in a sub folder, include it: `https://www.example.com/joomla`.

## Next steps

- Look around: [Dashboard](Dashboard)
- Decide who is told what: [Notifications](Notifications)
- Chat alerts: [Notification Channels](Notification-Channels)
- Fine-tune: [Settings](Settings)

## Uninstall

Remove **Update Monitor for Joomla** in the extensions manager (*System → Manage → Extensions*). This deletes the monitor's data (history, log, state). Remove the scheduled task yourself; it stays in the list otherwise.

---
Next: [Dashboard](Dashboard) →
