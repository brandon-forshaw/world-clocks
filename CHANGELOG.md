# Changelog

Each release needs a section here before running `release.sh`. The section is
sent to Mozilla as the version's release notes and used for the GitHub release.

## 1.8.5

- Fix: "Couldn't save: QuotaExceededError". Firefox limits synced storage to about 8 KB per item and all settings were one item, so a long list of client links stopped saving. Settings are now stored in several smaller items, which allows far more links. Settings saved by older versions are read as before and converted the next time you save

## 1.8.4

- Shared links: new "Environments" choice, to show a link only in production environments, or only in everything except production. An environment counts as production if its name starts with PR (PR01, PROD)
- Clients with no environments are left out of production-only and non-production-only shared links

## 1.8.3

- Settings: new "All clients" block at the top of Client links, for links that are the same for every client (a ticketing portal, a status page, a wiki). It has the same three types as a client's links
- Shared links show after each client's own links, and use that client's environment and short name for $environment and $client. A client without those is skipped for that link
- "Show for" ticks under each shared link leave it out for chosen clients, and a shared pattern has the same environment tick boxes as before
- Shared links are included in Export and Import. Settings exported before this version still import fine

## 1.8.2

- Same as 1.8.1, which was signed but didn't reach the update site:
- Pattern links: tick which environments a pattern applies to. Unticked ones are left out of the links menu for that environment, and new environments are included automatically
- Switching a per-environment link to a pattern leaves the environments that had no address unticked
- Settings: environment column headings only show when a client has a per-environment link

## 1.8.1

- Pattern links: tick which environments a pattern applies to. Unticked ones are left out of the links menu for that environment, and new environments are included automatically
- Switching a per-environment link to a pattern leaves the environments that had no address unticked
- Settings: environment column headings only show when a client has a per-environment link

## 1.8.0

- Pattern links: one address with $environment and $client in it, filled in for each environment, with a live preview on the settings page
- Short name per client, used for $client
- Each link now has a type: one address, per environment, or pattern. Switching a per-environment link to a pattern suggests one from its addresses
- Fixed a new blank link row disappearing when ticking "Same in all"

## 1.7.0

- Display settings: 12 or 24-hour clock, seconds on or off, date style and language
- Working days per site, for teams that don't work Monday to Friday
- Globe settings: spin and speed, arcs, pulses, night shading, and a compact mode without the globe
- Light theme (or follow the system), and reduced motion
- Choose which bottom tab opens first, the converter's default length and starting zone, and how the client pills are ordered
- New "Upcoming holidays" tab: every site's public holidays for the next 30, 60 or 90 days
- Client links with environments: a 🔗 menu on each client pill and a links bar when it's open, with a switch between environments (e.g. DV02, NP02). Set up under Client links on the settings page
- Copied text now uses the full date and the time zone, e.g. "Tuesday 29 December 2026, 14:00-15:00 GMT"
- Tabs renamed to "Find a time" and "Convert a time"; removed the one-line copy

## 1.6.0

- Updates automatically from GitHub
- Extra holidays on the settings page, for dates the built-in rules don't know
- Warnings when upcoming holiday data is missing
- "Copy for change request" on the overlap tab renamed to "Copy suggested window"

## 1.5.1 and earlier

- Globe with arcs, pulses, day and night shading and per-site status
- Client pills, 24-hour bars, public holidays, overlap finder, time converter
- Copy for change request, toolbar popup and settings page
