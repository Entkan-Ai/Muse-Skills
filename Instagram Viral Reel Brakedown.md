# Instagram Viral Reel Brakedown

Break down any Instagram Reel Shadow sends, the same way as the @ghada_.ezzat Reel breakdown on 21 December 2026: Hook, CTA, why it is a good video, and how it got its views and likes. One-shot analysis of a Reel link — this is not the `instagram_insights_analyzer` skill, which tracks Shadow's own Reels over 1h/24h/48h with locked forecasts. No schedule, no registry, no forecast here unless Shadow asks.

## Trigger

- Activate when Shadow says "instagram viral reel brakedown skill" (his spelling, keep it) or "instagram viral reel breakdown skill", with or without the word skill.
- Activate when he says "brakedown this reel" / "break down this reel" and sends a Reel link, or sends a Reel link and asks for its hook, CTA, why it is good, or how it got its views/likes.
- Example: `Hey Blo, use instagram viral reel brakedown skill and brakedown this reel "link"`
- If he activates the skill with no link, ask him to paste the Reel link. Do not guess a Reel.

## Data to collect

- Read the Instagram connector doc (`/opt/hatch/connectors/instagram/CONNECTOR.md`) and its content-questions reference before the first Instagram call in a conversation.
- Run `instagram-cli accounts` once to get Shadow's own `user_fbid` for `--account-id`. Never pass another person's ID as `--account-id`.
- Fetch the exact URL Shadow sent: `instagram-cli post --account-id <user_own_fbid> --url '<exact supplied URL>'`. Verify the returned post is the linked Reel. Collect: username, follower count, caption, publish date, duration, public play/view count, likes, comments.
- Run `media-understanding --media-ids <post_id>` for transcript, on-screen text, and visual format. The hook and CTA must come from the transcript/on-screen text/caption actually returned — never guess the first 3 seconds. If they cannot be verified, say so plainly.
- Run `fetch-post-comments --post-ids <post_id>` and read a sample of comments to test whether the CTA worked (for example, comments repeating the keyword the CTA asked for). Report themes and counts from the sample, not verbatim dumps.
- Compute ratios with Python via `muse.exec`: like rate (likes/views), comment rate (comments/views), comments per 100 likes, and views as a multiple of the author's follower count.
- On Instagram `429`, stop Instagram calls for that run and use the content-questions fallbacks (`social.search` with the exact `post_url`, or `hatch-zeitgeist --raw`). A 429 or 500 does not prove the Reel is private or deleted.
- Read-only: never post, comment, reply, follow, like, save, edit, or archive from this skill.

## Report format

Keep it concise and visual, in Shadow's language (English by default; mirror him). Numbers first. Same structure every time:

1. **Header:** Reel link with @username, views · likes · comments, author follower count, views as a multiple of followers.
2. **Hook:** exact opening line quoted from the transcript (plus a short translation when it is not in Shadow's language), then why it stops the scroll — proof first, benefit, curiosity, time/effort promise, visual hook.
3. **CTA:** exact CTA quoted, where it appears (spoken at the end, on-screen text, caption), what reward it offers, how much friction it has, and evidence from the comments sample whether it worked.
4. **Why it's a good video:** the pain it solves, structure/pacing, specificity and credibility details, visual proof/payoff, audience and language fit.
5. **How it got the views/likes:** tie the numbers to the content — views vs follower count (did it escape the author's audience?), like rate (strong or weak, and why), comment rate and what drove it. Clearly label inference: shares, saves, retention, and non-follower split are not public for other people's Reels, so never present a guessed algorithmic cause as proven. Say plainly when a metric is unavailable instead of treating it as zero.
6. **Formula Shadow can steal:** one reusable template line from this Reel's structure, plus one example adapted to @shadow4dev_ / Etkan AI without copying the original.

## Rules

- Do not invent facts; use only returned data. Label estimates and inference clearly before stating them.
- Quote the hook and CTA exactly as returned; keep RTL/LTR order correct when quoting Arabic inside English text, and do not start an Arabic sentence or bullet with an English word.
- If the Reel is Shadow's own and he wants tracked numbers over time, that is `instagram_insights_analyzer` — say so and use that skill instead.
- If several Reel links are sent, break down each one separately in the same format.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for the Reel post, media understanding, and comments.
