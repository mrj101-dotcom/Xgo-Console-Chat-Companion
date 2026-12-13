# Console setup — PS5 / Xbox Series X|S

How to stream from a console to Twitch and use the Xgo Console Chat Companion alongside it.

## What you need

- A PlayStation 5 or Xbox Series X|S, connected to the internet
- A Twitch account (yours, for streaming)
- A phone, tablet or second screen, with a browser — for the companion
- A headset / mic if you want voice on stream

## PS5 — stream to Twitch

1. On your PS5, go to **Settings → Users and Accounts → Link with Other Services → Twitch**, and link your Twitch account.
2. Press the **Create** button on your DualSense controller, then **Broadcast**.
3. Choose **Twitch**, set a title, and start broadcasting.
4. Open `companion.html` on your phone. Read chat there and tap quick replies while you play.
5. To stop, press Create → Broadcast → Stop Broadcasting.

## Xbox Series X|S — stream to Twitch

1. On your Xbox, open the **Twitch** app (install it from the Store if needed) and sign in with your Twitch account.
2. In the Twitch app, choose **Broadcast**, set a title, and start.
3. Or: press the Xbox button → **Capture & share → Live streaming → Twitch**.
4. Open `companion.html` on your phone. Read chat there and tap quick replies while you play.

## Using the companion while you play

- Put your phone / tablet where you can see it — next to the TV, or on a stand.
- Turn on **Console mode** in the companion for large text.
- Tap `!hello` to welcome new chatters, `!gg` after a match, `!shoutout` / `!raid` for other streamers.
- Type a message in the companion to test a reply — in the demo, replies are instant and stay on the page.

## What you cannot do on console

- **You cannot run a bot inside PlayStation Party Chat or Xbox Party Chat.** Both are closed, with no public bot API. No product can do this, and anyone who says they can is not telling the truth.
- You cannot install this HTML file on a PS5 or Xbox. It runs in a browser on a second screen.
- You cannot read real Twitch chat in this demo file. For a real Twitch connection, use the Xgo Stream Chatbot (`twitch_setup.py`) on a computer, with your own Twitch OAuth token — see its `TWITCH_SETUP.md`.
- Console streaming quality depends on your internet upload speed. Wired ethernet is usually steadier than Wi-Fi.

## Troubleshooting

| Problem | Try |
|---|---|
| Twitch won't link on PS5 | Sign out and back in on Twitch, check your password / 2FA |
| Stream drops on Xbox | Lower the broadcast quality in the Twitch app, use ethernet |
| Companion won't open on phone | Make sure the file is on the phone, or open it from a shared folder / USB |
| Chat replies feel slow | The demo is instant — if it feels slow, close other tabs and reload the page |

## Safety

- Never share your Twitch password or OAuth token, and never put a token in code.
- Use a separate bot account for a chatbot, and mod it in your channel — don't run a bot from your main account if you can avoid it.
- Follow Twitch's rules and your console's terms. Moderation is your job — the demo only flags, it never bans anyone.
