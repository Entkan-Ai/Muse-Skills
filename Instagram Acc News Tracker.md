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

- Send one short line saying there is no new news from the account since the last check when nothing new appeared, unless the user asked for silence on no-new checks (Shadow's tech-news setup is silent when nothing is new).

- Give a post time only when the source establishes its timezone, and otherwise give the date alone.

- Stop Instagram calls for that run on a rate limit response and tell the user that check could not be completed, without retrying in a loop.

- Update the watermark after every successful check, including a check with no new posts.

## Dashboard (News System ــ By Blo)

Shadow's live setup (23 Dec 2026): every check also updates his dashboard **"News System ــ By Blo"** (artifact slug `news-system-by-blo`) in the same run that sends news in chat. No second schedule — the one news cron does chat + dashboard together.

### What the dashboard is

- Neo-brutalist poster style from Shadow's own references: orange `#FF4F00` grid/halftone background, white/cream cards, blue `#0E4C92` pill banners/badges, strokes and shadows only `#222222` (orange/blue are fills, never strokes), `#C0C0C0` barely used.
- Layout from his sketch: Featured swipe carousel (3 items, "1 of 3 Featured") top-left, **Best For Content Creation** below it (exactly 3 picks with hashtags), Category filters + search + "— News —" card grid on the right. News cards use the story picture as full background with a dark scrim for contrast. Text and layout are fluid/responsive at every screen size; everything is compact (~20–25% smaller scale).
- Category filters: ALL / Cyber Attacks / AI News / Important Only / Programming.
- Sources in his setup: Instagram `@aljazeeratechnology`, X (AI/cybersecurity/programming/tech only, via search — no X connector, only items with a real x.com link or clear attribution), and TechCrunch AI (`https://techcrunch.com/category/artificial-intelligence/`). Interval: every 1.5 hours, silent in chat when nothing is new.
- Public link: https://muse.ai/s/news-system-by-blo-xixg7duxzvoexcm/r2suSgstiM8C3fWvab314mUvOWeiHg3LBAEKlMwmujw — it is a copy frozen at publish time; updates go to the private dashboard only, syncing updates code not data. Keep the dashboard free of personal identifiers (name/handle/photo) or public sharing gets blocked.

### Updating the dashboard each run

- Invoke the artifact action `addNewsItems` on slug `news-system-by-blo` after every successful check (load the artifact namespace; check `artifact.list_actions` for the exact schema if unsure).
- Pass `items` newest first, one per NEW story sent in chat (after deduplication), with all fields:
  - `title`: short headline (max ~80 chars)
  - `brief`: one-line English brief
  - `postDate`: `YYYY-MM-DD`; `publishedAt` (UTC ISO ending in `Z`) only when the source gives a real publish time
  - `url`: the link sent in chat
  - `source`: `"Al Jazeera"` | `"X"` | `"TechCrunch"`
  - `category`: `"cyber"` (attack/breach/hack/leak) | `"ai"` | `"programming"` | `"tech"`
  - `important`: true only for genuinely big stories
  - `hashtags`: 3 relevant hashtags for Shadow's content
  - `contentScore`: 0–100, how good the story is for his AI/tech Instagram content
  - `imageUrl`: a REAL photo — never AI-generated (Shadow's rule). Use the article picture when stable (TechCrunch yes); for Instagram/X or missing pictures, search the web for a real photo of the story subject (official press, Wikimedia Commons, reputable news) and pass that public HTTPS URL. Never expiring Instagram CDN links. Omit only if no real photo exists (dashboard shows a flat color block).
  - `isCyber`: true when category is cyber
- Pass `checkedAt` as check time in UTC ISO ending in `Z`.
- No new news: still invoke `addNewsItems` with empty `items`, `checkedAt`, and `status: "No new posts"` so last-checked moves; do not message Shadow.
- If the dashboard update fails, still send the news in chat and mention the dashboard update failed.
- The action deduplicates by URL and is owner-only for writes; public visitors can only read.

### Cross-source deduplication (Shadow's rule)

- The same story often appears on Instagram, X, and TechCrunch: send each story only once, ever, even if wording/language/angle differs. When in doubt and the core fact is the same, skip it.
- Registry: `workspace/goals/al-jazeera-technology-instagram-news/hidden_files/seen_stories.md`, with per-source watermarks beside it (`last_seen.md`, `techcrunch_last_seen.md`, `x_last_seen.md`). Read it before sending; append sent stories and skipped-duplicate URLs after.
- Same story on multiple sources in one run: send once with the clearest link (prefer TechCrunch, then Instagram, then X). Only genuinely new developments (new numbers/decision/phase) count as new.

## Stop or change tracking

- Stop tracking an account when the user asks, by removing its cron job with `cron.remove` and completing its tracked item with `tracking.set_status`.

- Change the interval or the account by updating the same cron job with `cron.update` instead of creating a second tracker.

- Confirm every stop or change with the account name and the new interval when one applies.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for reading the tracked account profile and its recent posts and reels.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
