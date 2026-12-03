# Update Monitor for Joomla: Manual

Update Monitor for Joomla checks your Joomla site for updates and security risks every day and tells the right people. It never installs anything: you stay in control.

This manual explains the extension from the first installation to every single setting.

> This manual describes version 1.5. Menu names refer to Joomla 5 and 6. **Options** means the *Options* button in the toolbar of the monitor.

## How it works in a minute

```
Joomla scheduler ──► check ──► dashboard, history, statistics
                       │
                       └──► emails and chat messages (only what matters)
```

1. Joomla's scheduler starts a **check**, usually once a day.
2. The check asks the update servers of Joomla, your extensions and your language packs what is new, reads the security notes, and compares your site with the public list of vulnerable extensions and with support end dates of PHP, database and Joomla.
3. Everything is stored: what is open, how long it has been open, what was fixed.
4. What deserves attention is sent out as **email** or as a **message to Slack, Teams, Discord, Telegram or a webhook**. You decide what counts as important.

## Contents

| Page | What you find there |
|---|---|
| [Installation and Setup](Installation-and-Setup) | Install, create the scheduled task, make the scheduler run, first check |
| [Dashboard](Dashboard) | The start page of the monitor, its counters, banners and the home-screen module |
| [Updates and Ignoring](Updates-and-Ignoring) | The update list, severity and version marks, ignoring updates with a note and date |
| [Security Checks](Security-Checks) | Vulnerable extensions, end-of-life software, disabled and outdated extensions, information about update sources |
| [Notifications](Notifications) | What triggers a message, who gets it, thresholds, reminders, reports |
| [Notification Channels](Notification-Channels) | Step-by-step setup for Slack, Microsoft Teams, Discord, Telegram and webhooks |
| [Settings](Settings) | Every option, tab by tab, with defaults and advice |
| [History and Statistics](History-and-Statistics) | History, time to fix, activity log, update servers |
| [Troubleshooting](Troubleshooting) | Symptoms and fixes, how to read the activity log |
| [Privacy and Safety](Privacy-and-Safety) | What the monitor contacts, stores and never does |
| [Glossary](Glossary) | Short explanations of the terms used |

## I want to…

| Goal | Go to |
|---|---|
| Get started quickly | [Installation and Setup](Installation-and-Setup) |
| Get alerts in Slack, Teams, Discord or Telegram | [Notification Channels](Notification-Channels) |
| Only be told about security updates | [Notifications](Notifications#thresholds) and [Settings](Settings#rules) |
| Send Joomla updates to one person and extension updates to another | [Notifications](Notifications#who-receives-emails) |
| Pause an update I cannot install yet | [Updates and Ignoring](Updates-and-Ignoring#ignoring-an-update) |
| Know whether my site runs vulnerable extensions | [Security Checks](Security-Checks#vulnerable-extensions) |
| See how fast we install updates | [History and Statistics](History-and-Statistics#statistics) |
| Understand a warning banner | [Dashboard](Dashboard#banners) |
| Find out why nothing arrives | [Troubleshooting](Troubleshooting) |

## Reading order

New users: [Installation and Setup](Installation-and-Setup) → [Dashboard](Dashboard) → [Updates and Ignoring](Updates-and-Ignoring) → [Notifications](Notifications). Everything else is reference you can open when needed.
