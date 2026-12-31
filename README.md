# blood-cal

Pure-Blood zero-capability civil date, RFC 5545 iCalendar (`.ics`), and recurrence packages for the Blood language.

| Package | Path | Caps | Description |
|---|---|---|---|
| date | pkg/date | [] | Civil date and time-of-day arithmetic, parsing, formatting, weekday calculation, and epoch-millisecond timezone conversion (Howard Hinnant algorithm). |
| ics | pkg/ics | [] | RFC 5545 iCalendar (`.ics`) parser (line unfolding, text unescaping, `VEVENT` extraction with `DTSTART`/`DTEND`/`RRULE`/`SUMMARY`/`LOCATION`/`DESCRIPTION`/`UID`, nested `VALARM` isolation) and pure recurrence rule matching & occurrence expansion (`daily`, `weekdays`, `weekends`, `weekly`, `monthly`, `yearly`, `INTERVAL`, `UNTIL`, `COUNT`, `BYDAY`). |

## Install

Add packages from Git with path `pkg/date` or `pkg/ics`:

```blood
deps: [
    Dep { name: "date", source: .Git { url: "https://github.com/adonm/blood-cal", tag: "v0.1.0", path: "pkg/date" }, caps: [] }
    Dep { name: "ics", source: .Git { url: "https://github.com/adonm/blood-cal", tag: "v0.1.0", path: "pkg/ics" }, caps: [] }
]
```

## Verify

```sh
blood check
blood test
blood lint
bandage audit
```

## License

Apache-2.0.
