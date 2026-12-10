# Gyeonggipan J.League Calendar for Korean Players

Public subscription guide and auto-updating RFC 5545 `.ics` calendar feeds for J.League club fixtures involving tracked Korean players, maintained by Gyeonggipan.

## Schedule Pages (KST / JST, UTC+9)

- English Guide: https://gyeonggipan.com/en/overseas/jleague/
- Korean Schedule: https://gyeonggipan.com/overseas/jleague/
- Japanese Schedule: https://gyeonggipan.com/ja/overseas/jleague/

## Auto-Updating `.ics` Feed URLs

- Korean `.ics` Feed: https://gyeonggipan.com/overseas/jleague.ics
- Japanese `.ics` Feed: https://gyeonggipan.com/ja/overseas/jleague.ics

Both feeds share stable fixture UIDs and output timestamps in UTC (`Z`).

## How to Subscribe

- **Google Calendar (Web):** Open **Other calendars** → **From URL**, then paste one of the HTTPS `.ics` URLs above.
- **Apple Calendar (macOS):** Choose **File** → **New Calendar Subscription…**, then paste one of the HTTPS `.ics` URLs above.

### URL Subscription vs. One-Time Import

- **Subscribe by URL (recommended):** Your calendar app periodically fetches updates according to its own refresh schedule.
- **Download & one-time import:** Importing a downloaded `.ics` file creates a one-time static snapshot and will not receive later schedule or kickoff updates.

## Schedule & Data Notes

- **Kickoff time TBD:** Matches with no announced kickoff time remain on the web schedule pages only and are excluded from the `.ics` feeds (no placeholder all-day events).
- **Confirmed vs. tentative times:** Matches with a kickoff time that have not yet been cross-checked against the official J.League schedule may appear with `STATUS:TENTATIVE` in the feed; officially verified kickoff times use `STATUS:CONFIRMED`.
- **Club fixtures vs. player appearances:** These schedules track each player's **club fixtures**, not guaranteed appearances or starting lineups. Check official matchday announcements for actual player participation.
