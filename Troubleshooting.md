[Manual](Manual) › Troubleshooting

# Troubleshooting

Start with the **Activity Log** tab: it usually says what happened. The last section of this page explains typical lines.

## Quick answers

| Problem | What to do |
|---|---|
| The dashboard says no check has run | Press **Run check now**, then open the Activity Log |
| Nothing is listed although Joomla shows updates | Press **Run check now** and read the line *Installer update list…* in the log, see [below](#reading-the-activity-log). Joomla's update page can also list packages you have not installed (for example all translations); the monitor counts only what is installed |
| A banner says scheduled checks are not running | See [next section](#the-banner-says-scheduled-checks-are-not-running) |
| No emails arrive | See [No emails](#no-emails) |
| No chat messages arrive | See [Notification Channels](Notification-Channels#troubleshooting-channels) |
| Links in messages point to the wrong address | Enter the **Site URL** under *Options → General* |
| No severity is shown for an update | The extension author publishes no security information. Also check that *Read security info from changelogs* is on |
| An update is marked Overdue but I need more time | Ignore it with a note and a date, or adjust the [remediation targets](Settings#remediation-targets) |
| An extension I expected is missing from the vulnerable list | Matching is by name, type and author. The extension may be named differently in the list. Check the list itself at extensions.joomla.org |
| A finding for the Vulnerable Extensions List that does not fit my site | Each finding names the *list entry* it is based on. Compare it with the entry on extensions.joomla.org. If the list shows nothing for your extension, report an issue with the entry's title |
| I want to see list entries that could not be judged | Switch on *Show possible matches of the Vulnerable Extensions List* under *Options → Security checks*. They are shown as possible matches and never trigger a message |
| Extensions without update source are listed at the bottom of the Security checks tab | This is information, not a warning. Joomla's own extensions and plugins updated together with their component are not listed. If one still appears wrongly, report it as an issue with its name |
| An update I ignored still appears in messages | It was ignored for a different version, or its date has passed. Open *Updates → Ignored* to check |
| The home-screen module does not appear | Publish it in the list of Administrator Modules and give it a dashboard position. It is shown only to users who may use the monitor |
| A check takes a long time | Normal for sites with many extensions: every update server is asked, then one changelog per update. Run it from cron, not the lazy scheduler. You can switch off *Read security info from changelogs* to save time |
| A check seems stuck | A check that runs longer than 30 minutes no longer blocks the next one. The next scheduled check starts normally |

## The banner says scheduled checks are not running

The banner appears when no check started by Joomla's scheduler succeeded within the maximum age (48 hours by default). It lists likely causes:

| Cause shown | What to do |
|---|---|
| The plugin "Task - Update Monitor for Joomla" is disabled | Enable it in the plugin manager |
| There is no scheduled task of this type | Create it, see [Installation and Setup](Installation-and-Setup#create-the-scheduled-task) |
| The scheduled task is disabled or in the trash | Enable or restore it |
| The task has been due for a while | Joomla's scheduler is not being triggered. Check the cron job, or the lazy scheduler setting |
| The task is marked as running or locked | It may be stuck. Open the task in Scheduled Tasks and check its status and last run |
| The last scheduled check ended with errors | Read the Activity Log |

Pressing **Run check now** or opening the monitor does not clear the banner: only a successful *scheduled* check does.

## No emails

1. Press **Send test mail** on the dashboard. If that fails, the problem is Joomla's mail setup (*System → Global Configuration → Server → Mail*).
2. Make sure at least one active Super User has **Receive System Emails** switched on in their profile, or enter addresses under *Options → Notifications*. If you use recipient lists under *Options → Rules*, make sure they contain valid addresses.
3. Check the switches *Send emails after a manual check* and *Send emails after a scheduled check*.
4. Check the threshold under *Options → Rules*. An update below it triggers no message.
5. Remember that a message is sent only for **new** news: each update is announced once. Use the Activity Log to see whether the update was already announced (*Notified* column in the update list).
6. Look at the spam folder of the recipients.

## Reading the activity log

| Message (shortened) | Meaning |
|---|---|
| *Manual check started.* / *Scheduled check started.* / *Check started by opening the component* | Who started the check |
| *Installer update list (#__updates): N entries, X for installed extensions (…), Y for packages that are not installed (ignored)* | What Joomla's update table held. The log says how many entries belong to your installed extensions and how many were counted. Entries for software you have not installed (for example translations) are ignored on purpose. A **warning** here means entries of installed extensions could not be matched |
| *Check finished: N update(s) available, X new, Y resolved.* | The result of the check |
| *Check skipped: another check is still running.* | Two checks never run together. Try again shortly |
| *Update search failed: …* | Joomla's own search for updates failed. Nothing is closed in this case. Check the network and the update servers |
| *Update "X" could not be processed: …* | One entry of an update server was malformed or too large and was skipped. The others are unaffected |
| *Security checks finished: N finding(s).* | Result of the security checks |
| *Vulnerable Extensions List could not be downloaded; using the last known result.* | `extensions.joomla.org` was not reachable (firewall? offline?) |
| *End-of-life data for … could not be downloaded.* | `endoflife.date` was not reachable. The last known result is used |
| *Emails are disabled for this kind of check (see Options).* | The matching *Send emails after…* switch is off |
| *No recipients configured / no Super User with "Receive System Emails".* | Nobody to send to. See [No emails](#no-emails) |
| *Mail to … failed: …* | Joomla could not send to that address; the reason follows |
| *Notification for N update(s): mail to X of Y recipient(s), Z channel(s).* | What was delivered. If everything failed, the updates are tried again next time |
| *Slack (updates): delivered* / *failed* (also Teams, Discord, Telegram, Webhook) | Result per channel. Addresses and tokens are never shown |
| *Ignore expired, update is open again: …* | An ignore date has passed |
| *Cleanup: N log entries and M history entries removed.* | Automatic retention at work |
| *Check failed: …* | An unexpected error. Switch on *Detailed error messages* under *Options → General*, run the check again and use the message when you ask for help |

If the log itself cannot be written, Joomla's own log gets a warning in the category `updatemonitor`.

## Asking for help

Open an issue on the project's page and include:

- the version of Update Monitor for Joomla, Joomla, PHP and the database,
- what you expected and what happened,
- the relevant lines of the Activity Log (with *Detailed error messages* on if there is an error).

Do not paste webhook addresses, tokens or secrets.

---
← Previous: [History and Statistics](History-and-Statistics) | Next: [Privacy and Safety](Privacy-and-Safety) →
