# Calendar

A read-only snapshot of Liam's calendars. It exists so other AI agents can read the calendar without access to the calendar accounts.

- **Exported:** 2026-12-27 22:59 UTC (2026-12-28 09:59 Melbourne time)
- **Reading time zone:** Australia/Melbourne. All times in `calendar.md` use this zone.
- **Sources:** Google Calendar (`liamshaw9801@gmail.com`). The Outlook account (`liamshawau@icloud.com`) was checked and has no events.
- **Visibility:** private repository. An agent can read it when it can use GitHub as `liam9801` or has been given access to this repository.

## Files

| File | What it is |
| --- | --- |
| [`calendar.md`](calendar.md) | Readable agenda. **Read this first.** It has the upcoming instances of recurring events (2026-12-28 to 2027-03-31), the rules of every recurring series, all single events, and the 2026–2027 public holidays. |
| [`calendars/google-primary.json`](calendars/google-primary.json) | Full event data for the Personal calendar (the Google primary calendar). |
| [`calendars/google-work.json`](calendars/google-work.json) | Full event data for the Work calendar (imported Google calendar). |
| [`calendars/google-sport.json`](calendars/google-sport.json) | Full event data for the Sport calendar (imported Google calendar). |
| [`export-info.json`](export-info.json) | Export metadata, event counts, and the calendars that were checked but are empty. |

Calendars that returned no events at export time: Compass ScheduleSHA0042 and World Rugby (Google Calendar), plus the two Outlook calendars ("Calendar" and "Your family").

The subscribed public calendar "Holidays in Australia" is not copied into this repository because it is public data, not personal data. `calendar.md` lists its 2026–2027 holidays, and the full 2021–2031 feed is at:
<https://calendar.google.com/calendar/ical/en.australian%23holiday%40group.v.calendar.google.com/public/basic.ics>

## Data model

Each file in `calendars/` has this shape:

```json
{
  "calendar": {"name": "...", "calendar_id": "...", "account": "...", "provider": "...", "time_zone": "...", "access_role": "...", "api_updated": "..."},
  "exported_at": "2026-12-27T22:59:00Z",
  "event_count": 18,
  "events": [ ... ]
}
```

Event fields follow the Google Calendar API:

| Field | Meaning |
| --- | --- |
| `summary` | Event title. |
| `start`, `end` | Timed event: `{"dateTime": "<ISO 8601 with offset>", "timeZone": "..."}`. All-day event: `{"date": "YYYY-MM-DD"}`; `end.date` is exclusive (the day after the last day). |
| `recurrence` | Present on a series master. Lines in RFC 5545 form, for example `RRULE:FREQ=WEEKLY;BYDAY=SA` or `EXDATE;TZID=Australia/Melbourne:20250329T120000`. The series starts at `start` and follows the rule. No `UNTIL` and no `COUNT` means it repeats forever. |
| `recurringEventId` | Present on an exception to a series. It equals the master's `id`. `originalStartTime` is the instance it applies to. `status: "cancelled"` means that instance does not happen. Any other exception replaces that instance: use the exception's own `start`, `end`, `summary`, `location`, and so on. |
| `status` | `confirmed` or `cancelled`. |
| `location`, `description` | Place and notes. Events with `eventType: "fromGmail"` have boilerplate descriptions. |
| `transparency` | `transparent` = shown as free, `opaque` = busy. |
| `visibility` | `private` on some events. |
| `id` | Stable event ID. |
| Other fields | `attendees`, `eventType`, `source`, `endTimeUnspecified`, `guestsCanInviteOthers`. |

### How to read a calendar file

1. Series masters are events that have `recurrence` and no `recurringEventId`. Exceptions have `recurringEventId`. All other events are single events.
2. Ignore any event with `status: "cancelled"`, except exceptions that cancel a single instance (step 5).
3. A single event happens at `start` to `end`.
4. For a series master, expand its `RRULE` starting at `start` in the event's `timeZone`. Skip times listed in `EXDATE` lines. Stop at `UNTIL` or after `COUNT` occurrences if present. For timed events in the Work and Sport files, `dateTime` ends in `Z` (UTC); `timeZone` (`Australia/Melbourne`) is the zone the wall-clock time belongs to, so convert it to Melbourne local time.
5. For each expanded instance, look for an exception with the same `recurringEventId` and and `originalStartTime` equal to the instance start. If the exception is `cancelled`, drop the instance. Otherwise use the exception instead of the generated instance.
6. All-day events have no times. Multi-day all-day events use an exclusive `end.date`.

### Counts

| Calendar | Events in file | Breakdown |
| --- | ---: | --- |
| Personal — `liamshaw9801@gmail.com` | 18 | 3 series masters, 9 single events, 2 edited instances, 4 cancelled instances |
| Work | 26 | 7 series masters, 18 single events, 1 edited instance |
| Sport | 3 | 3 series masters |

Event counts include masters and exceptions, not expanded instances. See `export-info.json` for details.

### Notes

- `calendar.md` expands recurring events only inside its upcoming window (2026-12-28 to 2027-03-31). The rules in the JSON files apply to all dates, including earlier and later ones.
- Bookkeeping fields are removed: `etag`, `htmlLink`, `iCalUID`, `display_url`, `kind`, `created`, `updated`, `sequence`, `organizer`, `creator`, `reminders`, `colorId`.
- This repository is a snapshot. It does not update by itself. To refresh it, ask Freebuff to export the calendars again and update `liam9801/calendar`.
