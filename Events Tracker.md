# Events Tracker

## Trigger

- Activate this skill when the user says "events traker skill" or "events tracker skill", with or without the word skill.

- Activate this skill when the user asks to track any topic on a repeating schedule: events in a category or place (for example pharmacy events), a brand's branches or opening in a country (for example McDonald's branches opening in Iraq), a product or service launch, a restaurant or shop opening, or anything else that can appear or change over time.

- Read the topic to track from the request, plus the place when the user names one.

- Ask what to track when the request names no topic, and do not guess one.

- When the topic is local and the user names no place, ask which city or country before scheduling, because the place changes what counts as a match. When the topic is not local, do not ask for a place.

- Use every 6 hours as the default interval, and use a different interval only when the user names one in the request.

## Set up tracking

- Check `cron.list` and search tracked items for the topic and place before creating anything, and reuse the existing tracker for that topic instead of making a duplicate.

- Run the first check immediately during setup and send the user what exists now, so they never wait a full interval for the first result. If nothing is found yet, say so plainly and confirm tracking is on.

- Create a tracked item for the topic with `tracking.create`, naming the topic, the place when one applies, the interval, and that it continues until the user asks to stop.

- Save a seen-items record in the tracked item workspace under `hidden_files/seen-items.md` with each reported item's name, date or status, and source link, plus the last check time in the user timezone.

- Create the repeating check with `cron.add` as an interval job owned by that tracked item, delivering to the chat where the user asked.

- Write the cron body so each run reads this skill, checks only that topic and place, compares against the seen-items record, updates the record after a successful check, and reports in the format below.

- Confirm the setup with the topic, the place when one applies, the interval, and the next check time returned by `cron.add`, then include the first results in the same reply.

## Check and report

- Search the web in English and, when the place is Iraq or another Arabic-speaking place or the topic is commonly announced in Arabic, also in Arabic.

- Prefer official sources: the organizer, the brand, the venue, or the company itself. Verify each item on its official page when possible.

- Never invent facts. When a detail is not announced, say "not announced yet" instead of guessing. Clearly label anything that is only a rumor, only on an aggregator or social post, or otherwise unverified, and never present a rumor as confirmed.

- Use only exact URLs returned by search or page-open tools, never guessed URLs.

- Report only items that are new or materially changed since the last check, marked "NEW" or "UPDATED", so the user never receives the same item twice. A material change includes a date, venue, or address change, registration opening, an opening date being announced, or a branch changing status.

- Stay silent on a check with nothing new or changed, and only update the seen-items record and last check time. Tell the user about a failed check only when it affects what they were promised.

- Keep the reply in the language the user writes in, concise and clear.

### Report format by topic type

- Events: event name, a one-sentence brief, date and time in the user's timezone (say the time is not announced yet when only dates are known), location or venue, organizer or who manages it, and the official registration link, or the official event page when registration is not open yet.

- Branches and openings: brand or shop name, current status (rumored, announced, under construction, opening soon, or open), location or address, opening date and time when announced, who manages it or the franchisee when officially named, and the official source link.

- Anything else: what it is, what is new or changed, the relevant date, the location when one applies, who is behind it when known, and the official source link.

- Exclude events that have already ended, and say when an item's date has passed instead of reporting it as upcoming.

## Stop or change tracking

- Stop tracking a topic when the user asks, by removing its cron job with `cron.remove` and completing its tracked item with `tracking.set_status`.

- Change the interval, topic, or place by updating the same cron job with `cron.update` instead of creating a second tracker.

- Confirm every stop or change with the topic name and the new interval when one applies.

## Available connectors

- Use `muse.connector_search` to find connectors and `muse.skill_search` to find related skills when a topic is better checked through a connected service than the open web.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
