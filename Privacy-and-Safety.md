[Manual](Manual) › Privacy and Safety

# Privacy and Safety

## What the monitor never does

- It never installs, updates or changes extensions or Joomla files.
- It never sends data about your site to the developer. There is no telemetry and no tracking.
- It never writes passwords, tokens or webhook addresses to its log.

## Who it talks to

| Contacted | Why | What is sent |
|---|---|---|
| **Update servers of Joomla and your extensions** | To find new versions, exactly as when you press *Find Updates* in Joomla | What Joomla itself sends for update searches |
| **Changelog addresses** given by extension authors | To read security notes | An ordinary request for the file |
| **extensions.joomla.org** | The public list of vulnerable extensions | A request for the public list. Nothing about your site |
| **endoflife.date** | Support end dates of PHP, database and Joomla | Only the product name in the address. Nothing about your site |
| **Your mail server** (Joomla's mail settings) | Emails | The message |
| **Channels you set up** (Slack, Teams, Discord, Telegram, webhook) | Chat messages | The notification text and, for a webhook, the structured data |

If you do not want the two public services to be contacted, switch off the matching checks under [Settings](Settings#security-checks).

## What is stored

In your site's database:

| Data | Content |
|---|---|
| Update history | Extension names, versions, severity, dates, ignore notes |
| Activity log | What the monitor did. Failed deliveries may contain the recipient address |
| State | Time of the last check, caches of the public lists, which findings were announced |
| Options | Your settings, including channel addresses, tokens and the webhook secret |

Email addresses are used only from your user accounts (Super Users with system emails) and from the lists you enter. They are not copied anywhere.

Everything is deleted when you uninstall the extension. A shorter [retention](Settings#retention) deletes old records earlier.

## Secrets

Webhook URLs, the Telegram token and the webhook secret are saved in the component options like passwords: masked in the form, not logged, but readable by anybody who has access to the database or who can open the options as administrator. Use a separate webhook or bot for every site and replace them if an administrator account might be compromised.

## Who may do what

The monitor uses Joomla's permissions (see [Settings](Settings#permissions)). Anyone who may open the monitor can read the lists. Running checks, ignoring updates, sending test messages, clearing the log and changing options need the higher permission and a valid form token.

## How it protects itself

Update information comes from servers you do not control, so the monitor treats it with care:

- Links from update data are used only if they are plain `http` or `https` addresses.
- Downloads go only to public addresses, are limited in size and time, and redirects are checked step by step.
- Texts from outside are cleaned and always escaped before display; chat messages cannot be used to fake links or mention people.
- A faulty entry from one update server is skipped and cannot stop the check for the others.
- Two checks never run at once, and nothing is announced twice.

## Good practice

- Make a backup before installing updates, whichever tool told you about them.
- Keep Joomla, PHP and the database on supported versions; the [Security Checks](Security-Checks#end-of-life) tell you when they are not.
- Do not leave updates ignored forever: set a date.

---
← Previous: [Troubleshooting](Troubleshooting) | Next: [Glossary](Glossary) →
