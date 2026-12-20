# Instagram Acc News Tracker

## Trigger

- Activate this skill when the user says "instagram acc news traker skill" or "instagram acc news tracker skill", with or without the word skill.

- Activate this skill when the user asks to track an Instagram @username and receive its latest news on a repeating schedule.

- Read the @username from the request and strip the @ sign for tool calls while keeping it in messages to the user.

- Ask for the @username when the request names no account, and do not guess one.

- Use every 6 hours as the default interval, and use a different interval only when the user names one in the request.

## Set up tracking

- Read the Instagram connector doc and its read results reference before the first Instagram call in the conversation.

- Check `cron.list` and search tracked items for the username before creating anything, and reuse the existing tracker for that account instead of making a duplicate.

- Verify the account by reading its recent posts through the Instagram connector before scheduling, and ask the user to confirm the spelling when no matching account or no posts come back.

- Run the first check immediately during setup and send the user the 5 latest posts, so they never wait a full interval for the first news.

- Create a tracked item for the account with `tracking.create`, naming the account, the interval, and that it continues until the user asks to stop.

- Save a watermark in the tracked item workspace under `hidden_files/last_seen.md` with the check time in the user timezone, the newest post link sent, and its created date exactly as returned.

- Create the repeating check with `cron.add` as an interval job owned by that tracked item, delivering to the chat where the user asked.

- Write the cron body so each run reads this skill, checks only that @username, compares against the watermark, updates the watermark after a successful check, and reports in the format below.

- Confirm the setup with the account, the interval, and the next check time returned by `cron.add`, then include the first latest news list in the same reply.

## Check and report

- Read recent posts and reels for the tracked username through the Instagram connector on every run.

- Keep only posts whose returned username exactly matches the tracked account, because collaboration posts from other accounts can appear in the results.

- Report only posts newer than the watermark, newest first, so the user never receives the same news twice.

- Summarize each new post in one line in the language the user writes in, and add the post date and its Instagram link.

- Summarize captions in your own words and never copy a caption verbatim.

- Send one short line saying there is no new news from the account since the last check when nothing new appeared.

- Give a post time only when the source establishes its timezone, and otherwise give the date alone.

- Stop Instagram calls for that run on a rate limit response and tell the user that check could not be completed, without retrying in a loop.

- Update the watermark after every successful check, including a check with no new posts.

## Stop or change tracking

- Stop tracking an account when the user asks, by removing its cron job with `cron.remove` and completing its tracked item with `tracking.set_status`.

- Change the interval or the account by updating the same cron job with `cron.update` instead of creating a second tracker.

- Confirm every stop or change with the account name and the new interval when one applies.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for reading the tracked account profile and its recent posts and reels.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
