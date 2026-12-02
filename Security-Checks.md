[Manual](Manual) › Security Checks

# Security Checks

The monitor looks at security from two sides.

| | Security updates | Security risks |
|---|---|---|
| **What** | A pending update that fixes a known security problem | A danger that exists whether or not an update is pending |
| **Source** | The changelog of the extension | The public vulnerable extensions list, support end dates, your own installation |
| **Action** | Install the update | Update, replace, remove or upgrade |
| **Where** | Updates tab | Security checks tab |

## Severity from changelogs

For each pending update the monitor reads the changelog that the extension author points to in the update server. If the entry for that version has a **security** section, the update is marked as a security update.

The level comes from, in this order:

1. a `severity` attribute on the entry (or on the whole security section), or
2. a word in the text of the entry: critical, high, medium (or moderate), low (German equivalents are understood too).

If there is a security entry without a recognisable level, the update shows **Security (level unknown)**. For notifications, an unknown level counts as *Medium*.

A changelog that the monitor reads looks like this:

```xml
<changelogs>
  <changelog>
    <element>com_example</element>
    <type>component</type>
    <version>1.2.3</version>
    <security>
      <item severity="high">Fixed an SQL injection in the search form.</item>
    </security>
  </changelog>
</changelogs>
```

**Limits.** Only what authors publish can be shown. Many extensions publish no changelog or no security notes. The monitor never guesses, so **a missing mark does not prove an update is harmless**. Reading changelogs can be switched off under [Settings](Settings#general) (*Read security info from changelogs*).

## The Security checks tab

The tab lists the current *security risks*, grouped by kind, each with a severity and a short explanation. Each check can be switched on or off under [Settings](Settings#security-checks).

### Vulnerable extensions

The Joomla project publishes a list of extensions with known vulnerabilities. The monitor compares your installed third-party extensions with it. A match is reported **even if the developer has not released a fix**.

**Which extensions are compared.** Only third-party extensions, never Joomla's own. Plugins and modules that belong to a package are not compared on their own: their version numbers have nothing to do with the version of the product, so the package or component stands for them.

**How an extension is matched with an entry.**

1. The monitor asks the public list at most every 6 hours. It first fetches a small checksum; the full list is downloaded only if it changed, or immediately if your installed extensions changed.
2. An entry matches an installed extension by **name**. If the entry carries installation data, its type (and, if both sides name one, its author) must agree as well.
3. Components, packages, libraries, modules and templates may also match through the name in their technical identifier (for example `com_jce` and the entry "JCE"). **Plugins never match this way**, because many unrelated plugins share their name with a product.
4. An entry that fits several installed extensions (a component and its package, for example) is reported **once**, for the main extension. The others are named as *Also matches*.

**How the version is judged.** The monitor decides only when it is clear:

- An entry **with a patched version**: your version is affected if it is older than the patched version (and not older than the entry's start version).
- An entry **without a patch**: affected only up to the most recent version the entry names as vulnerable.
- If the entry names **no usable version range** (empty, or text such as "pre version 12.00"), or your version is not a plain number, the monitor cannot tell. It does **not** assume the worst.

**Where the result goes.**

| Result | Listed as | Red banner | Announced |
|---|---|---|---|
| Your version is affected | *Vulnerable Extensions List* | yes | yes, once |
| Unclear | *Vulnerable Extensions List: possible matches* (Low) | no | no |

Both appear in the **Security risks** counter, and the tab shows both. Check the possible matches by hand: open the linked notice and compare it with your version.

**Severity** is the risk level of the entry if it has one. Otherwise an entry without a patch counts as *High* and an entry with a patch as *Medium*.

**What to do.** Read the linked notice, update if a patch exists, otherwise remove or replace the extension. Treat a match as a strong hint, not as proof: matching is by name and can be wrong, for example for renamed extensions or generic names.

A red banner on the dashboard appears as long as at least one affected extension is found.

### End of life

PHP, the database server (MySQL, MariaDB or PostgreSQL) and Joomla itself get security fixes only for a limited time. The monitor looks up the support end date of the version you run (data from endoflife.date, cached for 24 hours) and reports

| Situation | Severity |
|---|---|
| Support has ended | High |
| Ends within 90 days | Medium |
| Ends within 180 days | Low |

Some versions have no known end date; they are not reported. If the service cannot be reached, the last known result is used.

### Disabled but outdated

Extensions that are switched off but have a pending update. A disabled extension is still on your server and its files can often still be reached. Update it, or uninstall it if you no longer need it. Ignored updates are left out.

### Update blind spots

Third-party extensions that Joomla cannot check for updates:

| Finding | Meaning |
|---|---|
| **No update source** | The extension has no update server. Updates must be checked by hand on the developer's site |
| **Update server disabled** | The update server exists but is switched off in Joomla's *Update Sites* list |
| **Update server not checked recently** | The server has not been reached for the number of days set in the options (7 by default). It may be unreachable or the extension may be abandoned |

Extensions that are part of a package are covered by the package and are not listed. Joomla's own extensions are never reported here: they are recognised by the *protected* flag, by the author "Joomla! Project" and by Joomla's list of core extensions.

## Which findings are announced

New findings from **vulnerable extensions** (affected versions, not possible matches) and **end of life** are sent by email and to your channels **once each**. If a finding disappears and later returns, it is announced again. *Disabled but outdated* and *blind spots* appear on the dashboard only. A threshold limits which findings are announced; see [Notifications](Notifications#thresholds).

---
← Previous: [Updates and Ignoring](Updates-and-Ignoring) | Next: [Notifications](Notifications) →
