# START HERE: LevelUp project pack

This folder is the plan for building your personal improvement app with Antigravity, in small steps you can resume whenever your credits come back.

## What is inside
- `AGENTS.md`   rules the AI agent follows (resume protocol, safety, secrets)
- `plan.md`     the checklist of build steps (the agent ticks them off)
- `design.md`   architecture, data model, workout engine, radar, AI and connections design
- `prompts/01-kickoff.txt`   paste once to start
- `prompts/02-resume.txt`    paste every time you continue
- `.gitignore`  keeps secrets out of git

## Start in 6 steps
1. Unzip this into a folder called `levelup`.
2. Open a terminal in that folder and run: `git init`, then `git add -A`, then `git commit -m "plan"`.
3. Open the `levelup` folder in Antigravity and open the agent chat.
4. Paste the text of `prompts/01-kickoff.txt`. The agent does step 0.1 and stops.
5. For every next session, paste only `prompts/02-resume.txt`.
6. Check what it built, run it, then continue. Progress is saved in `plan.md` and git, so running out of credits mid-way is fine.

## Where your keys go (never in the agent chat)
- Telegram bot token: message @BotFather, send `/newbot`, copy the token. Enter it in the app (the `/setup` web page, available from step 2.2, later the Connections screen in the Flet app). For local testing before that, put TELEGRAM_BOT_TOKEN in `backend/.env`.
- Google AI Studio key: create a free key at aistudio.google.com/apikey and enter it in the same Connections place. Turn AI on there. Until Phase 8 the app does not use it.
- GitHub token (optional): raises the rate limit for the Radar.
- `API_KEY` and `SECRETS_KEY` are set as environment variables (local `.env` and Railway). Generate SECRETS_KEY once with:
  `python -c "from cryptography.fernet import Fernet;print(Fernet.generate_key().decode())"`
- Pairing: after the bot token is saved, generate a pairing code in the app, then send `/start <code>` to your bot in Telegram. Only your chat is then allowed.

## Good to know
- Google's free tier has rate limits and can change. The app works without AI; the workout engine, targets and radar are rule-based.
- Free-tier prompts may be used by Google to improve its products, so the app sends only compact, non-identifying context.
- Phase 2 deploys the backend to Railway so reminders run when your PC is off. Use one replica only.
- Fitness and calorie numbers are estimates, not medical advice.

## Build order
Phases 0-2: bot works, runs 24/7, keys entered in the app. Phase 3: learning tracker. Phase 4: workouts. Then roast mode, content, Build Radar, AI coach. The Flet phone app is last (Phase 10); Telegram already covers daily use.
