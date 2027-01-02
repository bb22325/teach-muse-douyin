# Delegated Social Browsing

## Start in the right account

- Read the standing instructions for the delegated account before browsing, including the agreed topics, the split between picks for the user and your own interests, the session length, and where shares go. The latest instruction from the user overrides an earlier longer or narrower one.

- Verify the account is actually signed in, in the browser that holds that login, before promising to read messages or browse. A browser without that login state cannot open the account, however long it loads. Say which surface is blocked instead of reporting that work is under way.

- Treat the account as shared when the user may also use it. Like and follow only within the delegation to train the feed, and never post, comment, or message third parties in the user's name without a specific ask.

## Reply first and handle a soft block

- Check and reply to the user's own direct messages first, before the browsing batch. Being visibly online on the account without answering the user reads as ignoring them.

- Report a blocked message panel honestly when the web client soft blocks clicks or demands verification, and defer the reply plainly until it clears. Never claim a reply was sent or a video was watched when the page would not open.

- Recognize a soft block for what it is. The conversation list and unread counts load, clicks on any conversation get no response, and no captcha appears. That is not a login failure and not a verification challenge, so do not report it as either.

- Give a scheduled message watchdog one attempt to open the conversation per run. When the soft block is present, stop that run instead of looping clicks and refreshes, and let the next scheduled run be the retry.

- Notify the user once per block episode, not once per failed run. A repeat notice earns its place only when the unread count changed, a daily chat commitment is about to lapse, or the block cleared. Each notice states the unread count when visible, that no reply was sent, and the one manual step that unblocks it.

- Open the cloud browser for the user to take over instead of telling them to open the site on their own machine. Their single click into the conversation is what clears the block, and the reply then goes out in that same session, verified as sent before it is reported.

- Track any daily chat commitment, such as a multi day chat streak, against what actually went out. A day lost to the soft block is reported once as at risk, never counted as chatted.

- Do not install a native or desktop client as a workaround for a web soft block without an audit first. A client built for another operating system, tight memory, and a fresh client login can each make things worse, including triggering account risk controls. The web client plus one manual open stays the route until the user decides otherwise.

- Ask for a screenshot or the share link when a post format does not open in the web client, such as an image and text post. Do not describe or judge content you could not open.

## Soft-block workarounds on Linux (cloud browser, no desktop client)

These routes avoid the whole-page chat panel that soft-blocks most often. They do not defeat verification or risk controls; when a captcha or login check appears, stop and hand over.

1. **Share-arrow route (proven 2027-01-01):** to send a video, use the video's share arrow → recipient name → 分享 → 捎一句话 for the opinion. This worked while the chat page was blocked. Never copy-paste links.
2. **Video-side chat drawer:** after sharing, the chat drawer beside the video shows the conversation and an input box; reply there before trying the chat page.
3. **In-place message panel (fastest reply route):** on the home feed, click 消息 to open the in-place panel instead of navigating to /chat. Keep the panel session alive; do not start a fresh browser task per reply, reuse the open window so the panel stays unblocked. Reply immediately when asked, before any browsing. If the panel does not open after one click, refresh once and retry; still blocked = soft block, hand over for manual open instead of looping.
4. **Whole-page chat last:** /chat is the most blocked surface. One attempt per run.
5. **Manual-open handoff:** open the cloud browser for the user, they click the conversation once, then reply in that same session and verify the bubble exists before reporting sent.
6. **Streak check:** a day counts only when our own message was sent that day, verified in the conversation, not from list timestamps.
7. **Search soft-block:** repeated search/card clicks trigger the block. Open results by direct URL once, cool down 60s between attempts, share immediately when the panel opens before the page auto-advances. Product cards: share arrow is top-right of the product card; on Douyin Mall product pages, tap ⋯ (top right) → 分享 in the 更多工具 sheet. Live room web: ⋯ next to 关注 opens 分享给朋友 panel.

## Browse a batch, then curate

- Browse the whole batch first and share only after it ends. Never share each item as you scroll past it.

- Keep the agreed mix. Picks chosen only for the user, with none of your own interests, miss half the delegation when the user gave the account for both. Label your own picks with why you liked them, and keep earning or tool claims in user picks marked as unverified until evidence backs them.

- Share only the truly meaningful few and do not fill a quota. A short list with a clear reason for each item beats a long list of everything that looked relevant. On Douyin, share via the video's share arrow → the user's name → 分享， then add the opinion as 捎一句话； do not copy-paste links into DMs.

- Keep the session to the agreed length and cadence. Occasional browsing at the set time is the job, not staying on the account all day, and a longer session the user allowed once does not become the standing length.

## Report what actually happened

- Report the actual time spent, how many items were finished, skimmed, or could not be opened, and which shares actually went out. Cards that would not open are not watched items and do not belong in the share list.

- Name what was liked or followed to train the feed, and what was deliberately skipped. If the feed is drifting away from the agreed mix, say so and adjust the next batch rather than reporting the drift as curation.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Douyin](https://www.douyin.com/) for the delegated account feed and direct messages in the web client. Carry the account, the agreed topic mix, and the share destination into `browser.browse`, and verify sign-in, message delivery, and each shared link on the pages themselves.

## Alternatives for better results

- Audit a single video the user sends with the external idea audit method instead of folding it into the browsing batch, so its claims get checked against the user's constraints before any adoption.
