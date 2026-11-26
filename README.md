# htw-calendar

htw-calendar merges the LSF iCal feeds of your HTW course groups into one calendar file and
publishes it on GitHub Pages every hour. You subscribe to that one URL in Google Calendar, and
changes in LSF reach it by themselves. Importing the LSF files instead gives a one-time copy that
misses every moved room or date; subscribing to each feed gives one calendar per course group.

```
LSF: one public .ics feed per course group
        │  GitHub Actions, every hour
        ▼
main.go: fetch every feed in FEEDS -> merge -> one .ics
        │  GitHub Pages
        ▼
https://<your-user>.github.io/htw-calendar/<FEED_NAME>.ics
        │  Google "From URL", refreshes every 12–24 h
        ▼
your Google calendar
```

## Setup

1. Fork this repo.
2. **Actions** tab -> enable the workflows. A fork starts with them switched off.
3. **Settings -> Pages -> Source:** GitHub Actions.
4. **Settings -> Secrets and variables -> Actions**, two repository secrets:
   - `FEEDS`: your LSF iCal links, one per line. Blank lines and lines starting with `#` are skipped.
   - `FEED_NAME`: the file name, without `.ics`. Pick one nobody can guess, e.g. `openssl rand -hex 16`.
5. **Actions -> publish -> Run workflow.**
6. Google Calendar -> **Other calendars -> + -> From URL:**
   `https://<your-user>.github.io/htw-calendar/<FEED_NAME>.ics`

## Finding the LSF links

Open the course page in LSF for the current semester. Next to each group's dates is an iCalendar
icon: right-click the one of your group and copy the link. It works without a login.

## Good to know

- The workflow runs every hour and on every push to `main`.
- Google refreshes a subscribed calendar only every 12–24 hours, and there is no manual refresh.
  Apple Calendar lets you set the interval yourself.
- Anyone with the URL can read the calendar: Google's "From URL" has no login.
- A feed that fails or has no events fails the run, and the last published file stays up. LSF
  answers an old or wrong link with an empty calendar, so a dropped course shows up as a failed run.
  The error names the feed by its position in `FEEDS`, never by its URL, since the run log of a
  public repo is public.
- New semester: the LSF links change -> replace `FEEDS`.
- URL leaked: set a new `FEED_NAME` and subscribe to the new URL. The old one is gone after the next run.

## Run locally

Needs Go 1.26. `feeds.txt` and `out/` are in `.gitignore`.

```sh
printf '%s\n' '<LSF link 1>' '<LSF link 2>' > feeds.txt
mkdir -p out
go run . feeds.txt out/htw.ics
```
