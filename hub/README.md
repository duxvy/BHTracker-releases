# BHTracker's Hub

The Hub tab in BHTracker shows Brawlhalla's news back to 2014, what each patch changed for every legend and weapon since
2016, official esports events and results, and countdowns. BHTracker never reads those websites itself: this folder's
collector does, on GitHub Actions, and puts everything on the `hub-data` branch: one small file, `hub.json`, which
BHTracker downloads, and the history, one file a year (`history/2026.json`), which it downloads only when its News list
or patch history opens. When a site changes, the collector is fixed here once and every player gets the fix without an
app update.

## What runs
- `.github/workflows/hub.yml` runs the collector every 4 hours and on demand. It commits to `hub-data` only when a file
  actually changed. Once a month it also re-enables itself, because GitHub switches off timed workflows in a repo with
  no activity for 60 days.
- The history is made from every official post once (Steam's news API paged back to 2014, a second between pages), and
  again whenever the collector's rules change (`History.Version`). After that, each run puts the newest posts in.
- No secrets in the Hub's own workflow: it uses its job's token, for this repo only.

- `.github/workflows/discord.yml` posts new official Steam posts in BHTracker's Discord, looking every 30 minutes (GitHub
  may run it later). A title with a patch number goes to the patch notes channel, the rest to news: the headline, at most
  300 characters of the post's opening, the link and Steam's own picture by its address. No pings. Each post goes out
  once: `hub/discord-posted.txt` on `main` holds the ids (never the text). The first run sends the newest 3 news and 2
  patch notes and saves the older ones as posted; an old post that comes back in the feed is never sent. Its two secrets
  are the channels' webhooks, `DISCORD_WEBHOOK_BHNEWS` and `DISCORD_WEBHOOK_BHPATCH`; while one is missing, its posts
  wait. Run by hand, it only prints those first 5 messages unless `dry_run` is off.
- `.github/workflows/discord-release.yml` posts a BHTracker release in the Discord's announcements: the notes (at most 1800
  characters), the download link and a ping for the Update Pings role only. Its secret is `DISCORD_WEBHOOK_ANNOUNCE`. It
  runs by hand only, never by a release: it prints the message and a code made from that text, and posts only when it's run
  again with that code (`approved`).

## Where the content comes from
- **News and patch notes:** Brawlhalla's official posts on Steam (the public news API, app 291550; only Blue Mammoth's own
  announcements, not news sites' articles).
- **Esports:** upcoming official events from the same posts and from `dates.json`. Recent results come from
  [Liquipedia](https://liquipedia.net/brawlhalla/) (CC-BY-SA 3.0), which BHTracker credits wherever they show.
  The collector follows [Liquipedia's API terms](https://liquipedia.net/api-terms-of-use): the API only, at most one
  request every 2 seconds and one parse every 30, gzip, a User-Agent naming this repo, and each answer kept for 12 hours.
- **Countdowns:** the collector adds one by itself only when an official post states it for certain: one thing on its
  lists (a Battle Pass, a ranked season, an event, an official esports event) with a month and a day, as a span or as
  the day it starts or ends, and no other post saying otherwise (a newer post that changes it wins). It counts in days
  and never guesses an hour, and it links to the post. Anything less certain is only *suggested* (`date-suggestions.json`
  on `hub-data`) for the owner to check. The owner's `dates.json` always wins: their own entries replace the automatic
  ones, and its `removed` list takes one out.
- **Estimated ends:** while no post says when the current Battle Pass or ranked season ends, the collector estimates it:
  its start plus the typical (median) length of the last 6 of its kind, each lasting until the next one started. The
  starts are in `seasons.json` (the owner's list, from the official posts) and, as newer posts give them (a dated
  sentence, or the first headline naming the new one), `season-starts.json` on `hub-data`. No estimate when the last 6
  are more than 3 weeks apart in length, once the next one's start or its end is known or a post names the next one, and
  only while the current one is shorter than the shortest of the 6 (after that it may already be over). BHTracker shows
  it in weeks ("ends in about 7 weeks"), marked "estimated". `dates.json`'s entries and `removed` list replace or take
  one out. When a start is missing, the run's log says so (`Estimates:` warnings): add it to `seasons.json`.
- **Resets:** `dates.json`'s `resets` (each on the owner's word): a name, every day or a weekday, a time and
  the time zone it keeps. BHTracker works out the next one in the player's own time.

## Summaries, not copies
`hub.json` holds only BHTracker's own summaries, facts and links. It never holds a sentence from anyone's post.
- A summary is built by plain code from names on fixed lists (legends, crossovers, events) and counts, for example
  "New legend: Qinghua & Baobao · Back to School event · 28 balance changes · 5 bug fixes".
- A balance change becomes a fact in a fixed format, like "Side Light: damage 12 → 14". ↑ or ↓ is shown only when the
  direction is certain. A change that isn't a clean fact names its legend or weapon and its move ("changed").
- Nothing is ever given to AI. Every item links to the full post. No images, logos or art. (Only the Discord posts above quote a post's
  opening; the quote is never saved here.)

## Running it locally
```
dotnet run --project hub/collector -- --out out --dates hub/dates.json --seasons hub/seasons.json --cache .cache
dotnet run --project hub/collector -- --check-dates hub/dates.json
```
