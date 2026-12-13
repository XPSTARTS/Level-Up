# plan.md — LevelUp build plan

Goal: a polished, personal, mobile-first improvement system.
- Telegram bot = reliable push notifications, buttons, voice roasts, AI coach chat.
- Flet app = dashboard and editor on the phone, including a Connections screen for my Telegram bot token and Google AI Studio key.
- FastAPI backend = brain, data, scheduler. Everything is editable data, nothing hardcoded.

## Feature list
1. Physical health: water reminders, weekly/monthly targets (default 4 clean-eating days, 4 workout days incl. 1 cardio), daily check-ins, "repeat last week or change" prompt, pause/sick mode, undo.
2. Body profile and workout engine: age/sex/height/weight/goal/equipment, weigh-ins, baseline tests (pushups, pull-ups, squats, plank...), generated calisthenics plan, set logging, auto-progression, deload, 4-weekly retests, calorie/protein/water estimates.
3. Mental health and finance: daily tip (meditation, breathing, journaling), reading suggestions (money, finance, mindset).
4. Skin, hair, personal care routine from the types I enter once.
5. Learning/building target (most important): hours/day x days/week, timer, pace nudges, streak, earnings log, focus project with daily tasks.
6. Calisthenics skill tree (handstand, muscle-up...) scheduled onto workout days.
7. Build Radar: GitHub repos to learn from, trending reads, startup/side-project ideas from public sources, idea backlog with "build this" -> focus project.
8. AI coach on the Google AI Studio (Gemini) free tier: chat, weekly review commentary, plan adjustments, idea scoring, fresh roast lines. Capped and optional.
9. Roast mode (opt-in): per-habit toggle, level, quiet hours, daily cap, text lines AND my own voice recordings.
10. Connections: I enter the Telegram bot token, Google AI Studio API key and optional GitHub token inside the app (web `/setup` page first, Flet screen later). Stored encrypted, shown masked.
11. Flet mobile app + deployed 24/7 backend, backups, error alerts.

## Phases
0 Foundation | 1 Core bot | 2 Deploy + Connections page | 3 Learning tracker | 4 Body and workouts | 5 Roast | 6 Content | 7 Build Radar | 8 AI coach | 9 REST API | 10 Flet app | 11 Polish

Usable milestones: after Phase 2 = live reminders/targets and keys entered in the app; after Phase 4 = full training coach; after Phase 7 = learning radar; after Phase 8 = AI.

## Manual steps for the human
- Telegram: message @BotFather, `/newbot`, copy the token. Enter it in the app (`/setup` page after step 2.2). For local testing before that, put it in `backend/.env` as TELEGRAM_BOT_TOKEN.
- Google AI Studio: create a free API key at aistudio.google.com/apikey. Enter it in the app (Connections). Never paste it into the agent chat.
- Optional: GitHub token (raises the Radar rate limit), entered in Connections.
- Generate `SECRETS_KEY` once: `python -c "from cryptography.fernet import Fernet;print(Fernet.generate_key().decode())"` and set it with `API_KEY` and `DATABASE_URL` as env vars on Railway (and in local `.env`).
- Deploy (step 2.1): Railway service, replicas = 1, DB = Supabase Postgres or Railway Postgres.
- Pair the bot: in Connections generate a pairing code, then send `/start <code>` to my bot in Telegram.
- Do the baseline fitness tests honestly (step 4.4). Record roast voice notes (step 5.3).

## Steps (in order; one per session)

### Phase 0: Foundation
- [ ] 0.1 Repo skeleton: ensure `.gitignore`, `.env.example` (design.md section 17), short README, `backend/pyproject.toml` with pinned deps, `backend/app/main.py` FastAPI + `GET /health`. Done when: `uvicorn app.main:app` runs and /health returns ok.
- [ ] 0.2 `config.py` (pydantic-settings), `db.py` (engine from DATABASE_URL with URL normalisation, session helper), `models.py` with ALL tables from design.md section 5 (including Secret), created on startup. Done when: startup creates every table in SQLite.
- [ ] 0.3 Idempotent seed: habits (water, clean_eating, workout, cardio, learning, meditation), Settings row (tz Asia/Karachi, wake 07:00-23:00, quiet 23:30-07:00, roast off, ai_enabled false, interests "dotnet,csharp,react,typescript,backend,ai,freelancing,saas"), current-week targets (clean_eating 4, workout 4, cardio 1, learning 5 sessions x 180 min, water 8/day), default Source rows (design.md section 10). Done when: running startup twice duplicates nothing.
- [ ] 0.4 `services/secrets.py` + `services/connections.py`: Fernet encrypt/decrypt with SECRETS_KEY (dev auto-key file), set/get/clear/mask for telegram_bot_token, ai_api_key, github_token; DB value beats env var. Test: round trip, masking shows only last 4, DB-over-env precedence, plaintext never stored.

### Phase 1: Core bot
- [ ] 1.1 Bot manager (`bot/manager.py`): start/stop/restart the Telegram bot at runtime from the stored (or env) token; backend runs fine with no token. Owner pairing: `/start <code>` with a valid pairing code binds the chat as owner; unpaired bot ignores everything else. Owner-only filter, `/ping`, `/connections` (status only, masked). Handle Telegram "Conflict" errors with a logged retry. Done when: with a token in env, pairing works and strangers are ignored; with no token /health still returns ok.
- [ ] 1.2 `services/dates.py`: local_today, week_start (Mon), month_bounds, to_local/to_utc. Test week/month edges.
- [ ] 1.3 `services/targets.py`: set_target, get_targets(period, date), progress(habit, period), copy_last_week(). Test progress math and copy.
- [ ] 1.4 `/targets`: this week + month with text progress bars; edit via inline buttons (habit -> period -> number). Done when: I change workout 4 -> 5 from Telegram and it shows.
- [ ] 1.5 Check-ins: service + `/today` with [Done][Skipped] buttons that update the message. Statuses: done, skipped, missed, excused.
- [ ] 1.6 `services/scheduler.py` with `reschedule_all()` (jobs rebuilt from Reminder rows at boot; misfire_grace_time 300, coalesce). Water reminder every N min inside wake window with [Drank] button. `/water` shows count, sets interval and daily goal.
- [ ] 1.7 Morning brief (default 08:00) and evening check-in (21:00), editable via `/schedule`. `/test_brief` for instant testing.
- [ ] 1.8 `services/plan.py` weekly plan generator from targets: spread workout days (max 2 in a row), exact cardio count, spread clean-eating days, rest days. `/week` shows it. Test the spread.
- [ ] 1.9 Sunday 19:00 weekly review: results + [Repeat last week][Edit targets]; on the 1st of the month prompt for monthly targets. `/test_review`.
- [ ] 1.10 Day sweep 23:30: unresolved planned habits -> `missed`; call `on_habit_missed(habit_key)` hook (log only for now). Skipped when paused.
- [ ] 1.11 Pause/sick mode and undo: `/pause 3d` (planned habits become `excused`, no reminders except a daily "paused" note, no roasts), `/resume`, `/undo` reverts the last check-in. Test excused handling.
- [ ] 1.12 UX polish: `set_my_commands`, persistent reply keyboard (Today, Week, Work, More), global error handler that DMs me a short message when a job or handler crashes (rate limit 1 per 10 min).

### Phase 2: Deploy early + Connections page (so reminders work with my PC off)
- [ ] 2.1 Dockerfile (or Procfile), start command, README deploy section. Works with Supabase or Railway Postgres via DATABASE_URL (use the pooler URL if the direct one fails). Env: API_KEY, SECRETS_KEY, DATABASE_URL. Replicas = 1. Done when: deployed backend answers /health.
- [ ] 2.2 Connections API + `/setup` page (design.md section 11): `require_api_key` dependency; endpoints for Telegram token (validated with getMe, bot restarts live), pairing code, Google AI Studio key (+ model list + test), GitHub token, status, delete. One static mobile-friendly HTML page at `/setup` (no external CDN, API key kept in sessionStorage only, secrets shown masked). Test: masking, pairing-code expiry/single use, failed-auth rate limit. Done when: from my phone browser I paste the bot token, generate a code, send `/start <code>` in Telegram and get "paired".
- [ ] 2.3 Production smoke test: water reminder arrives, a check-in persists across a redeploy, keys entered in `/setup` survive a redeploy.

### Phase 3: Learning tracker
- [ ] 3.1 `/work [label]` start, `/stop` logs minutes, `/work status`. Done when: a 1-minute session logs.
- [ ] 3.2 Learning progress: hours vs (sessions x minutes) target, sessions done, streak; 16:00 "behind pace" nudge (remaining sessions >= remaining days); `/earned 5000 note`; `/learning` shows week/month hours and earnings. Test pace logic.
- [ ] 3.3 Focus project: `/focus set <name> | <goal>`, `/task add|done|list`; `/work` shows the next task; morning brief shows "Today's learning task". Done when: tasks persist and show.

### Phase 4: Body profile and workout engine
- [ ] 4.1 `/profile` guided flow with buttons/inputs: age, sex, height cm, weight kg, goal (lose fat | build muscle | recomp | master skills), experience, equipment (none | pull-up bar | rings | dumbbells | bench/table), days available, optional injury note, activity level. Validate ranges. Done when: profile persists and `/profile` shows it.
- [ ] 4.2 `services/body.py` (design.md section 9): BMI, BMR (Mifflin-St Jeor), TDEE, calorie target with safety floors, protein target, water goal suggestion. `/body` shows estimates + disclaimer; water goal change only via confirm button. Test the formulas and floors.
- [ ] 4.3 `/weight 72.5`, history, 7-day average, weekly weigh-in reminder only if none logged this week.
- [ ] 4.4 `/assess` guided baseline tests: max push-ups, max pull-ups (or 0), max squats, plank seconds, optional dips, dead hang seconds, wall-handstand seconds. Stores `FitnessTest` rows. `/progress` compares to the previous test.
- [ ] 4.5 Author `data/exercises.json` per design.md section 9 (push, pull, legs, core chains with 6-8 levels each, equipment alternatives, warmups).
- [ ] 4.6 `services/workout.py` planner: derive level per pattern from tests, build the session template per workout day (strength days + cardio day), prescribe sets/reps/holds from test maxima. Integrates with PlanDay so `/week` and the morning brief show the session. Test level derivation and prescription.
- [ ] 4.7 `/workout`: today's session, per-exercise logging (sets x reps via buttons or typed "8 8 7"), finish -> ask [Easy][Right][Hard]. Stores WorkoutSession/WorkoutSet and marks the workout habit done.
- [ ] 4.8 Progression engine (design.md section 9): weekly auto-adjust from logs and feedback, variation up/down, deload every 4th week, no progression after 2+ missed workouts. Test each rule.
- [ ] 4.9 Cardio day options + logging (run/walk/cycle/rope/intervals, duration by level), 4-weekly retest reminder that re-levels the plan.

### Phase 5: Roast mode
- [ ] 5.1 Settings + engine skeleton: `/roast on|off|level|habit|quiet`, `pick_roast()` returns voice or text. Default OFF.
- [ ] 5.2 Text lines: `data/roast_lines.json` (10 per habit per level, tone rules), `/roast_add_text`, `/roast_test <habit>`.
- [ ] 5.3 Voice lines: `/roast_add_voice` (habit buttons -> level buttons -> I send a voice note); download and STORE THE AUDIO BYTES plus file_id (max 60s, 1 MB, 50 clips). `/roast_list`, `/roast_delete <id>`, `/roast_test` plays it back.
- [ ] 5.4 Wire to events: on [Skipped] or end-of-day missed, if enabled for that habit, not quiet hours, not paused, under the daily cap (2): send voice else text; never repeat the last clip. Log in `RoastLog`. Test the selection fallback order.

### Phase 6: Content and suggestions
- [ ] 6.1 `data/skills.json` (pull-up to archer/one-arm, muscle-up, handstand, pistol squat, L-sit, planche; 5-7 steps each + warm-up), `/skills`, pick active skill, `/skill done` advances.
- [ ] 6.2 Attach the active skill block to workout days (rotate), shown in `/workout`, `/week`, brief. Cardio day gets none.
- [ ] 6.3 `data/tips.json` (meditation, breathing, journaling, finance_mindset, reading), daily tip in the brief, `/tip`, `/read_list` (money, finance, mindset), `/tipprefs` weights.
- [ ] 6.4 `/care`: set skin and hair type; `data/care_rules.json`; show AM/PM routine and hair care with disclaimer.
- [ ] 6.5 Trending reads: Hacker News, dev.to, RSS; 30-min cache; keyword filter from `/interests`; `/read` shows 5 links. Test the filter.

### Phase 7: Build Radar (repos and ideas)
- [ ] 7.1 `services/sources.py`: clients for GitHub Search API (optional token from Connections), HN Algolia (Show HN / Ask HN), RSS (Reddit and others, with User-Agent), cache + failure isolation. `/sources` list/add/remove/toggle. Test failure isolation with a mocked 429.
- [ ] 7.2 `/repos <topic>`: GitHub repos filtered (not archived, pushed within 12 months, min stars), shows name, stars, language, last push, one-line description, link. `/repos new <topic>` = recently created and fast-growing (search with a computed date window).
- [ ] 7.3 `/ideas_feed`: idea candidates from HN/Reddit/GitHub, rule-scored by engagement x match with my interests/skills x recency, show 5 with [Save][Skip][Build this]. Test scoring.
- [ ] 7.4 Idea backlog: `/idea <text>` quick capture, `/ideas` (saved/building/shipped/dropped), [Build this] creates a focus project, weekly review adds "pick ONE idea to build".
- [ ] 7.5 Radar digest: Saturday 10:00 sends 3 repos to read + 3 ideas. Today's learning task in the brief may link a repo to study.

### Phase 8: AI coach (Google AI Studio / Gemini)
- [ ] 8.1 `services/ai.py`: wrapper over `google-genai` using the key from Connections (or env), model from settings (default chosen from the live model list), daily/monthly caps, AIUsage logging, 24h cache, JSON-validate helper, graceful fallback to None. `/ai` shows status, model and usage vs caps; `/ai models` lists usable models. Test caps and fallback with a mocked client.
- [ ] 8.2 `/coach <question>` and `/ask`: answers using a compact context snapshot (profile, targets, last 7 days, latest tests, focus project).
- [ ] 8.3 Weekly review commentary (3 bullet insights) and a proposed workout/target tweak shown with [Apply][Ignore].
- [ ] 8.4 Idea/repo scoring and "explain this repo in 5 lines + how to use it for my stack"; cached per item. Adds "AI score" and "MVP in 2 weeks?" to ideas.
- [ ] 8.5 `/roast_generate <habit> <level>`: 5 candidate lines, I approve each with buttons before saving as RoastLines.
- [ ] 8.6 Optional AI-personalised daily digest replacing the plain trending list when enabled.

### Phase 9: REST API
- [ ] 9.1 Routers (all behind `require_api_key`): habits, targets, checkins, plan, work, learning, settings, profile, weigh-ins, tests, workouts. 401 without key.
- [ ] 9.2 Routers: skills, care, content/read, tips, radar (repos, ideas), focus/tasks, roast clips, AI usage, earnings. `/docs` lists everything (connections endpoints already exist from 2.2); 1-2 API tests.

### Phase 10: Flet mobile app (`mobile/`)
- [ ] 10.1 Skeleton: bottom nav Today | Train | Learn | Radar | More, httpx API client, backend URL + API key stored locally, connection check. First run with nothing connected opens the Connections screen.
- [ ] 10.2 Connections screen: Telegram bot token (paste, Test, status), pairing code generator with instructions, Google AI Studio key (paste, model picker, Test, on/off), GitHub token, masked display, remove buttons. Uses the endpoints from 2.2.
- [ ] 10.3 Today: habits with Done/Skip, water counter, brief, tip.
- [ ] 10.4 Train: today's session with set logging, week plan, targets editor with progress bars, "Repeat last week".
- [ ] 10.5 Body: profile, weigh-in chart, test history chart, estimates.
- [ ] 10.6 Learn: start/stop timer, weekly progress, streak, focus project tasks, earnings.
- [ ] 10.7 Radar: repos, ideas with Save/Build, backlog.
- [ ] 10.8 More: skills, care, tips, roast settings and clips, AI usage and coach chat, link to Connections. Optional in-app voice recording (check current Flet docs); fallback is recording in Telegram.
- [ ] 10.9 Phone build: try `flet build apk`; if the Android toolchain is painful, fallback = `flet publish` web app hosted on Railway added to the home screen.

### Phase 11: Polish
- [ ] 11.1 Nightly backup: JSON export (including roast audio, EXCLUDING the Secret table) sent to my Telegram chat at 03:00 and on `/backup`; document manual restore (re-enter keys afterwards).
- [ ] 11.2 Final README + `docs/USAGE.md` (every command, with examples) + full production smoke test.

## Progress Log
(agent appends one line per completed step here)
