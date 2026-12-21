# Instagram Comments Reply

Watch Shadow's own Instagram account for NEW comments he has not replied to, draft a reply for each, and post a draft only when he says OK. Created 21 December 2026 from his 8-hour unreplied-comments watch on @shadow4dev_.

## Trigger

- Activate when Shadow says "instagram comments reply skill" (also accept his typo "nstagram comments reply skill"), with or without the word skill.
- Example: `Hey Blo, use instagram comments reply skill and for all (reels, posts, stories, trail-reels) in my acc (@username)`
- Read the @username from the request. If he names none, ask; do not guess. "trail-reels" means trial reels.
- Default interval is every 8 hours; use a different interval only when he names one. Continue until he asks to stop.

## Scope — read this first

- This skill only works on an account Shadow has linked (his own), because replies post as that account and only on its own posts. Verify with `instagram-cli accounts` that the named @username is a linked account. If it is not linked, say so and send the connect flow from the Instagram connector doc; never draft replies for someone else's account as if Shadow could post them.
- Surfaces covered: feed posts, main Reels, and trial reels. Trial reels may not appear in the posts list, so they are caught through comment notifications (below) — verified 21 Dec 2026: a trial-reel notification media ID resolves in `fetch-post-comments` to the reel and its comments.
- Stories have no public comments; story replies arrive as DMs, and the Instagram Messages connector does not label which DMs are story replies. Do not claim story coverage. If Shadow asks to include story/DM replies, confirm that scope with him first, then handle them as messages with the same draft-and-OK rule.

## The baseline rule (critical)

- On first activation for an account, check the account immediately, set the baseline to that moment (Shadow's timezone), and ignore every comment at or before it — even unreplied ones from last month or 2025. Never dig up old unreplied comments.
- Every later check reports only comments created AFTER the previous successful check, that are not by Shadow himself, were not already reported, and still have no reply from Shadow at check time (a reply from someone else does not count). Include new replies inside existing threads the same way. If Shadow already replied manually, skip silently.
- Keep state in the tracked item workspace under `hidden_files/state.md`: baseline, last successful check, reported comment IDs, and pending drafts (media_id, comment_id, surface, commenter, comment text, post link, exact draft shown). For @shadow4dev_ this already exists at `workspace/goals/instagram-unreplied-comments-shadow4dev/hidden_files/state.md` with baseline 2026-12-21 21:52 Asia/Baghdad — reuse it, never reset it.

## Set up

- Read the Instagram connector doc (`/opt/hatch/connectors/instagram/CONNECTOR.md`) and its `references/read-results.md` before the first Instagram call in a conversation.
- Check `cron.list` and search tracked items for the account first; reuse an existing watch for that account instead of duplicating. For @shadow4dev_ the existing job is `instagram-unreplied-comments-8h` — update it, do not create a second one.
- Verify the account reads correctly (accounts + recent posts) before scheduling.
- Create/reuse a tracked item, save state as above, and create the repeating check with `cron.add` as an interval job owned by that tracked item, delivering to the chat where Shadow asked. The cron body must tell each run to read this skill and the state file.
- Confirm with account, surfaces, interval, baseline, and next check time from `cron.add`.

## Each check

- Resolve Shadow's own `user_fbid` with `accounts` and confirm the username matches.
- Read latest 20 posts/reels (`posts --post-types POST,REEL --limit 20`), then `fetch-post-comments --include-replies` for those with comments, paging until comments are older than the last check. Page replies too when `has_more_replies` is true before deciding Shadow has not replied.
- Also scan `activity-notifications` for comment notifications newer than the last check, so new comments on trial reels and older posts are not missed; verify each on its post with `fetch-post-comments` before reporting, and label its surface (post / reel / trial reel) when the notification or post shows it.
- Comment/post `created_at` values from this CLI are America/Los_Angeles time (verified: reel DhLf5HSpX4- shows 2026-12-20 10:31:51 = 21:31 Baghdad). Convert to Asia/Baghdad before comparing with the watermark; notification timestamps are epoch seconds.
- On `429`, stop all instagram-cli calls for that run, do not advance the watermark, and tell Shadow briefly the check failed. A failed read is not "no new comments".
- If nothing new qualifies: update last successful check in state and send Shadow nothing.
- After a successful check, always update last successful check in state.

## Report and drafts

- One concise message, each comment numbered: surface + post/reel link (short caption), commenter name/@username if available, comment text, and a ready draft reply.
- Draft in the comment's language; Arabic drafts in Iraqi dialect, short and friendly, in Shadow's style. Never invent facts, sources, links, prices, or promises. If a comment asks something only Shadow can answer, say so and draft only a safe holding reply or ask him. Label obvious spam and suggest skipping instead of drafting.
- Save reported IDs and pending drafts to state, numbered to match the message.
- Post a reply only when Shadow explicitly approves that draft ("ok 1", "ok all", or his edited text). Post the exact approved text with `comment-reply --media-id <media_id> --comment-id <comment_id> --text '<exact text>'`, report success only from a returned `reply_comment_id`, then remove that pending draft. Never reword an approved draft, and never repeat a reply whose outcome is uncertain.
- If Shadow says he replied manually or to skip, remove that pending draft without posting.

## Stop or change

- Stop when Shadow asks: remove the cron job and complete the tracked item. Change interval/account/surfaces by updating the same job. Confirm every stop or change.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for reading posts, reels, trial-reel comments via notifications, and posting approved comment replies.
- [Instagram Messages](/opt/hatch/connectors/instagram_messages/CONNECTOR.md) only if Shadow explicitly adds story/DM replies to the scope.
