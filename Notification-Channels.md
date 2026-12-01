[Manual](Manual) › Notification Channels

# Notification Channels

Besides email, the monitor can post to **Slack**, **Microsoft Teams**, **Discord**, **Telegram** or to **any system that accepts a webhook**. All channels work the same way, so you can use one, several or none.

> The steps below describe the services as they looked when this manual was written. Menus of third-party services change; if a name differs, look for the same idea in the service's own help ("incoming webhook", "bot").

## How channels work

- **One message per event.** A channel gets one message per event, with everything in it: new updates on top, other open updates below. It never gets one message per update.
- **Which events.** Under *Options → Channels* tick the events that go to channels: *New and changed updates*, *New security findings*, *Reminders*, *Weekly and monthly reports*. The default is the first two.
- **Same rules as email.** Channels follow the switches *Send emails after a manual check* and *Send emails after a scheduled check*, and the severity thresholds under *Options → Rules*. They are sent even if there is no email recipient. The recipient lists do not apply to channels.
- **Empty means off.** A channel with an empty field is not used.
- **Test.** After saving, press **Send test message to channels** on the dashboard. The result is shown per channel; details are in the [activity log](History-and-Statistics#activity-log).

## What a message looks like

Slack, Discord and Telegram show the same plain text:

```
(SECURITY: HIGH) (My Site) 2 new update notification(s)
• Joomla Core (Joomla Core) 5.4.1 → 5.4.2 (Patch) · New
• Example Plugin (Plugin) 1.0.0 → 1.0.1 (Patch) · Security: High · New
• Other Module (Module) 2.1 → 3.0 (Major) · Open since 2026-11-20
• Open updates in total: 3.
https://example.com/administrator/index.php?option=com_installer&view=update
```

- The first line is the title. If a security update is included, it starts with the highest level.
- Joomla comes first. After the version you see the step (Patch, Minor, Major), the severity and a note.
- The link at the end opens the update list (for findings: the Security checks tab).
- Square brackets are shown as round ones on purpose: extension names come from outside, and brackets could be used to fake links.
- Very long messages are shortened (Slack about 3,500 characters, Discord 1,900, Telegram 4,000) and end with "…".

**Microsoft Teams** shows a card with a bold title, the same lines and an **Open** button. A **webhook** receives the data as JSON (see [below](#generic-webhook)).

## Slack

You need the permission to add apps to your workspace.

1. Open `https://api.slack.com/apps` and choose **Create New App → From scratch**. Name it (for example *Update Monitor*) and pick your workspace.
2. In the app's settings open **Incoming Webhooks** and switch **Activate Incoming Webhooks** on.
3. Press **Add New Webhook to Workspace**, choose the channel that should receive the messages, and allow.
4. Copy the **Webhook URL** (it starts with `https://hooks.slack.com/services/`).
5. In Joomla open the monitor, **Options → Channels**, paste the URL into **Slack incoming webhook URL**, tick the events, **Save**.
6. Press **Send test message to channels**.

Tips: use a dedicated channel such as `#site-updates`. A webhook posts to the channel you chose in step 3; to change the channel, add a new webhook.

## Microsoft Teams

Microsoft is retiring the old "Incoming Webhook" connectors of Teams. The replacement is a **Workflow** that receives a web request and posts to a channel. The monitor sends data in the format such a workflow expects (an Adaptive Card).

1. In Teams open the channel that should receive the messages, open the **•••** menu next to the channel name and choose **Workflows** (or open the **Workflows** app).
2. Choose a template such as **Post to a channel when a webhook request is received**. The exact name can differ.
3. Name the workflow, confirm the connection to Teams, pick the team and channel, and finish.
4. Teams shows an **HTTP POST URL**. Copy it. It starts with `https://`.
5. In Joomla open **Options → Channels**, paste it into **Microsoft Teams webhook URL (Workflows)**, tick the events, **Save**.
6. Press **Send test message to channels**.

Tips and cautions:

- A workflow runs with the permissions of the person who created it. If that person leaves the organisation or loses the licence, the workflow stops. Consider creating it with a service account.
- If messages do not arrive, open the workflow's run history (Power Automate) to see whether the request arrived and why posting failed.
- Old connector addresses may stop working at the date Microsoft has announced.

## Discord

You need the permission **Manage Webhooks** for the channel.

1. In Discord open the **channel settings** (gear icon next to the channel) and choose **Integrations → Webhooks → New Webhook**.
2. Name it, choose the channel, and press **Copy Webhook URL**. It looks like `https://discord.com/api/webhooks/…`.
3. In Joomla open **Options → Channels**, paste it into **Discord webhook URL**, tick the events, **Save**.
4. Press **Send test message to channels**.

Notes: messages appear under the name *Update Monitor*. Mentions such as `@everyone` are switched off, so an extension name can never ping anybody.

## Telegram

Telegram needs a **bot** and a **chat ID**.

### 1. Create the bot

1. In Telegram open **@BotFather** and send `/newbot`.
2. Choose a display name and a username that ends in `bot`.
3. BotFather replies with a **token** such as `123456789:AAExampleExampleExampleExample`. Keep it secret: anyone with the token can control the bot.

### 2. Choose where it posts

- **Private chat:** open your bot and press **Start**.
- **Group:** add the bot to the group as a member.
- **Channel:** add the bot as an **administrator** with permission to post messages.

### 3. Find the chat ID

1. Send a message in the chat (in a group with privacy mode on, send `/start@yourbotname`).
2. Open this address in a browser, replacing `<TOKEN>` with your token: `https://api.telegram.org/bot<TOKEN>/getUpdates`
3. Look for `"chat":{"id":…`. Private chats have a positive number, groups a negative one (for example `-4012345678`), supergroups and channels usually start with `-100`. A **public channel** can be addressed as `@channelname` instead.
4. If the result is empty (`"result":[]`), send another message and reload.

### 4. Enter it in Joomla

Open **Options → Channels**, enter the token in **Telegram bot token** and the ID in **Telegram chat ID**. Both fields are needed. Tick the events, **Save**, and press **Send test message to channels**.

The token must have the form `number:letters` and the chat ID a number or `@name`; anything else is refused without contacting Telegram.

## Generic webhook

For anything else: your own scripts, automation tools such as n8n, Make, Zapier ("Catch Hook") or Home Assistant, ticket systems, status boards.

1. Create an endpoint that accepts **HTTP POST with a JSON body** and note its URL.
2. In Joomla open **Options → Channels** and paste the URL into **Generic webhook URL (JSON)**.
3. Optional: enter a **Webhook secret** so that your endpoint can verify that a request really comes from your site.
4. Tick the events, **Save**, and press **Send test message to channels**.

Requirements: the URL must use `https://` and a **public** address. For an internal receiver (for example Home Assistant on your local network, over plain `http`), switch on **Allow the generic webhook on private networks or plain http**. Do this only for receivers you trust.

### What the webhook receives

```json
{
  "event": "updates",
  "site": "My Site",
  "title": "[SECURITY: HIGH] [My Site] 2 new update notification(s)",
  "severity": "high",
  "url": "https://example.com/administrator/index.php?option=com_installer&view=update",
  "timestamp": "2026-11-28T08:00:00+00:00",
  "lines": ["Joomla Core (Joomla Core) 5.4.1 → 5.4.2 (Patch) · New"],
  "items": [
    {
      "name": "Example Plugin",
      "type": "Plugin",
      "installed": "1.0.0",
      "available": "1.0.1",
      "jump": "patch",
      "severity": "high",
      "note": "New"
    }
  ]
}
```

| Field | Content |
|---|---|
| `event` | `updates`, `findings`, `reminders`, `reports` or `test` |
| `site` | Name of your site |
| `title` | Headline of the message |
| `severity` | Highest severity in the message: `critical`, `high`, `medium`, `low`, `unknown` or empty |
| `url` | Link to the relevant page of your site |
| `timestamp` | Time of sending (UTC, ISO 8601) |
| `lines` | The message as readable lines |
| `items` | Structured data. For `updates` and `reminders`: name, type, installed, available, `jump` (`patch`, `minor`, `major`), severity, note. For `findings`: key, kind, severity, title, detail, url. Empty for `reports` and `test` |

Every request has the headers `Content-Type: application/json` and `X-UpdateMonitor-Event` (same as `event`).

### Verifying the sender

If you set a secret, each request also carries `X-UpdateMonitor-Signature: sha256=<hex>`, the HMAC-SHA256 of the **raw request body** with your secret as key. Compute it on your side and compare before you trust a request. Example in PHP:

```php
$body     = file_get_contents('php://input');
$expected = 'sha256=' . hash_hmac('sha256', $body, 'your-secret');
$valid    = hash_equals($expected, $_SERVER['HTTP_X_UPDATEMONITOR_SIGNATURE'] ?? '');
```

Example in Python:

```python
import hmac, hashlib
expected = 'sha256=' + hmac.new(b'your-secret', body, hashlib.sha256).hexdigest()
valid = hmac.compare_digest(expected, signature_header)
```

The `timestamp` lets you reject requests that are too old.

## Using several channels

All configured channels receive every selected event. A common set-up: Slack for the team (new updates and findings), email to the client (weekly report), webhook into a ticket system (findings only). If different channels need different events, the events setting applies to all channels at once; use the receiving side (for example filters in n8n) to route by `event`.

## Troubleshooting channels

| Problem | Likely cause and fix |
|---|---|
| "No channel is configured" after pressing the test button | All channel fields are empty or unsaved. Save the options first |
| Test says *failed* for one channel | See the activity log: it names the channel but never shows addresses or tokens. Check the points below |
| URL is refused | Must start with `https://` and point to a public address. For internal receivers use the private-network switch (generic webhook only) |
| Slack: no message | Webhook belongs to a deleted or different app or channel. Create a new webhook |
| Teams: no message | Workflow disabled, creator left, or request failed. Check the workflow's run history |
| Discord: no message | Webhook deleted. Create a new one and paste the new URL |
| Telegram: failed | Token or chat ID in the wrong format, bot not a member of the chat, bot not allowed to post in the channel |
| Messages arrive for tests but not for updates | The event is not ticked, the threshold excludes the update, or *Send emails after a scheduled check* is off. See [Notifications](Notifications#when-messages-are-sent) |

## Keeping channels safe

- A webhook URL or token is like a password: whoever has it can post to the channel. The monitor stores it in the options (masked in the form) and never writes it to the log.
- Use a **separate webhook or bot for each site**, so that you can revoke one without touching the others.
- If an administrator account might be compromised, create new webhooks and replace the old ones.
- Remember that channel messages contain your update list. Choose channels whose members may see which software your site runs.

---
← Previous: [Notifications](Notifications) | Next: [Settings](Settings) →
