# Daily Info

Send Shadow a daily briefing about today and tomorrow at 8:00 PM Baghdad time: dates and weekdays, whether tomorrow is a holiday, calendar events and reminders, notable world events, and study advice on school days. Created 21 December 2026 from his daily 8:00 PM briefing request.

## Trigger

- Activate when Shadow says "daily info skill" (also accept his spelling "daliy info skill"), with or without the word skill.
- Example: `Hey Blo, use daily info skill`
- Default time is every day at 8:00 PM Asia/Baghdad; use a different time only when he names one in the request. Continue until he asks to stop.

## Set up

- Check `cron.list` and search tracked items first; reuse the existing briefing instead of duplicating it. The existing job is `daily-8pm-briefing`, owned by tracked item `daily-8-pm-today-and-tomorrow-briefing` — update it, do not create a second one.
- If no briefing exists yet, create a tracked item for it, then create the daily job with `cron.add` (kind `daily`, time `20:00`, timezone `Asia/Baghdad`, timing `exact`, unless Shadow named another time) owned by that tracked item, delivering to the chat where he asked. The cron body must tell each run to read this skill and follow the briefing rules below.
- On activation, send today's briefing right away so he sees the format without waiting for 8:00 PM, then confirm the daily time and the next briefing time returned by `cron.add`. If it is already running, say so, give the next briefing time, and still send today's briefing now.
- Change the time or contents by updating the same cron job with `cron.update`, never by creating a second briefing.

## Briefing rules — check before writing

Always send the briefing, even when there are no events. All dates and times are Asia/Baghdad.

1. Dates: verify today's and tomorrow's weekday and date with a date tool/command; never count weekdays in your head.
2. Holiday: Shadow's holiday days are Friday and Sunday. Say clearly whether tomorrow is a holiday or not under that rule. Also check whether tomorrow is a verified Iraq public holiday; if it is (even on another weekday), flag that separately so he knows school may be off. Do not invent a public holiday.
3. Calendar: read his Google Calendar for the rest of today and all of tomorrow (one agenda read covering both days, timezone Asia/Baghdad; read the Google Calendar connector doc at `/opt/hatch/connectors/google_calendar/CONNECTOR.md` before the first calendar call in a conversation) and list only events whose local date is today or tomorrow, with their local times. If Google Calendar cannot be read, say so briefly instead of claiming there are no events.
4. Reminders: check his saved memory, tracked items, and scheduled one-off reminders for anything he asked to be reminded about, or a commitment/deadline due today or tomorrow, and include it. Do not list routine recurring watches (tech news, events search, Instagram checks) as reminders; only one-off items due today/tomorrow.
5. World events: check whether today or tomorrow has a notable world event or observance (for example Christmas, Black Friday, New Year, Ramadan/Eid dates, a major global launch or final). Verify the date with a web search when it is not a fixed well-known date; never invent one. If a major world event falls within the next 3 days, add one short heads-up line. If there is none, say there is no notable world event today/tomorrow.
6. Study advice: only if tomorrow is NOT a holiday, give ONE short, practical study tip for tonight/tomorrow, suited to a middle-school student aiming for a school exemption (إعفاء). Make it specific and actionable (a small technique or a tonight-sized action), not generic motivation, and vary it day to day. Keep a log of tips already given in `workspace/goals/daily-8-pm-today-and-tomorrow-briefing/hidden_files/study-advice-log.md` (check it first, append today's tip with its date) so tips do not repeat. If tomorrow is a holiday, skip study advice.

## Format

English, friendly, concise, no filler; Shadow dislikes long explanations. Do not add sections he did not ask for. Label anything uncertain as uncertain rather than stating it as fact.

- 🌙 Today: <Weekday, D Month YYYY>
- 📅 Tomorrow: <Weekday, D Month YYYY> — holiday ✅ / not a holiday (school day)
- 🗓️ Calendar & reminders: <events/reminders for today and tomorrow with times, or "Nothing on your calendar or reminders for today/tomorrow.">
- 🌍 World: <event today/tomorrow, a heads-up within 3 days if any, or "No notable world event today/tomorrow.">
- 📚 Study advice: <one tip — only when tomorrow is not a holiday>

## Stop or change

- Stop when Shadow asks: remove the cron job with `cron.remove` and complete its tracked item with `tracking.set_status`.
- Change the time or contents by updating the same job with `cron.update` and reading it back with `cron.view` before confirming.
- Confirm every stop or change in one short line.

## Available connectors

- [Google Calendar](/opt/hatch/connectors/google_calendar/CONNECTOR.md) for today's and tomorrow's calendar events.
- Use web search to verify world-event and Iraq public-holiday dates that are not fixed and well known.
