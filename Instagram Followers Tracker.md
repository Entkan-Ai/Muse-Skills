# Instagram Followers Tracker

## Trigger

- Activate this skill when the user says "instagram followers traker skill" or "instagram followers tracker skill", with or without the word skill.

- Activate this skill when the user asks to watch an Instagram @username's follower count, or to be told when an account reaches a follower milestone.

- Read the @username from the request and strip the @ sign for tool calls while keeping it in messages to the user.

- When the user says "my acc" or "my account" without a username, use the user's linked Instagram account. Ask for the @username when no account is named and none is linked, and do not guess one.

- Use every 15 minutes as the default interval, and use a different interval only when the user names one in the request.

- Read a target follower count from the request when the user names one, such as 5,000. A request with no target tracks count changes instead.

## Set up tracking

- Read the Instagram connector doc and its read results reference before the first Instagram call in the conversation.

- Check `cron.list` and search tracked items for the username before creating anything, and reuse or update the existing tracker for that account instead of making a duplicate.

- Verify the account immediately during setup: run `accounts` to get the user's own account ID, then read the target profile with `profile --username @<username>` (omit `--username` for the user's own account) and take `follower_count` from `profiles[]`.

- Ask the user to confirm the spelling when no matching profile or no follower count comes back, and do not schedule anything until the account is verified.

- Send the current follower count in the setup reply, plus how far it is from the target when one was named, so the user never waits a full interval for the first number.

- When the count already meets or passes the target during setup, tell the user right away and do not create a schedule.

- Create a tracked item for the account with `tracking.create`, naming the account, the interval, the target when one applies, and that it continues until the target is reached or the user asks to stop. Mark it requested, since the user asked to be told.

- Save the baseline in the tracked item workspace under `hidden_files/last_count.md` with the username, the follower count, the target when one applies, and the check time in the user timezone.

- Create the repeating check with `cron.add` as an interval job owned by that tracked item, delivering to the chat where the user asked.

- Write the cron body so each run reads this skill, checks only that @username, compares against the saved baseline, updates the baseline after a successful check, and reports by the rules below.

- Confirm the setup with the account, the current count, the interval, and the next check time returned by `cron.add`.

## Check and report

- Read the target profile through the Instagram connector on every run and compare `follower_count` with the saved baseline.

- With a target: stay silent while the count is below it. When the count reaches or passes the target, send one short celebratory message with the exact current count, then remove the cron job and complete the tracked item so checking stops.

- Without a target: send a short update only when the count changed since the last check, giving the new count and the change, such as +12 or -3. Stay silent when the count is unchanged.

- Update the saved baseline after every successful check, including a silent one, and log a timeline entry on the tracked item only for a reported change, a reached target, or a failure.

- Report in the language the user writes in, keep it to one or two lines, and never show internal IDs.

- Stop Instagram calls for that run on a rate limit response and stay silent; the next scheduled check tries again. When the account is disconnected or access is forbidden, send one brief update saying the tracker could not check the account and needs attention, then remove the cron job so the warning does not repeat.

- Never post, follow, unfollow, or message anyone from this skill. It only reads the follower count and reports it.

## Stop or change tracking

- Stop tracking an account when the user asks, by removing its cron job with `cron.remove` and completing its tracked item with `tracking.set_status`.

- Change the interval, the account, or the target by updating the same cron job and tracked item instead of creating a second tracker.

- Confirm every stop or change with the account name and the new interval or target when one applies.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for reading the tracked account's profile and follower count.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
