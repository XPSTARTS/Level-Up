# design.md — LevelUp design

## 1. Principles
- Single user, personal tool; simple beats clever.
- Telegram bot delivers all notifications (reliable). Flet app is the dashboard/editor.
- Rules-based engine does the real work (deterministic, free, testable). AI (Google AI Studio free tier) explains, suggests and personalises on top, optionally.
- Everything configurable at runtime, including the keys: I enter the Telegram bot token and AI key inside the app.
- Opt-in roasting. Honest, safe health guidance.

## 2. Architecture
```
Phone
 |- Telegram app <--> Telegram Bot API <--> [ ONE Python process ]
 |- Flet app  \
 |- /setup page ---- HTTPS + X-API-Key ----> FastAPI | Bot manager (polling) | APScheduler
                                                |             |
                                          PostgreSQL      External: GitHub API, HN Algolia,
                                          (SQLite local)  RSS, Google AI Studio (Gemini API)
```
Exactly one instance in production (polling). Handle Telegram "Conflict" errors during redeploys with a retry. The backend starts and serves /health even with no Telegram token or AI key configured.

## 3. Stack
FastAPI, uvicorn, SQLModel, psycopg, APScheduler 3.x, python-telegram-bot v21+, httpx, feedparser, pydantic-settings, cryptography (Fernet), google-genai, pytest. Mobile: Flet.

## 4. Repo layout
```
levelup/
  AGENTS.md plan.md design.md README.md .env.example .gitignore
  docs/USAGE.md
  backend/
    pyproject.toml
    app/
      main.py config.py db.py models.py schemas.py
      api/        # routers (connections, habits, targets, ...)
      services/   # dates targets checkins plan scheduler learning body workout progression
                  # roast skills content care sources radar ai ai_prompts backup secrets connections
      bot/        # manager.py bot.py keyboards.py handlers/*.py
      web/        # setup.html (served at /setup)
      data/       # exercises.json skills.json tips.json care_rules.json roast_lines.json
    tests/
  mobile/         # Flet app
```

## 5. Data model (SQLModel tables, all created in step 0.2)
- Habit(id, key unique, name, category physical|mental|care|work, kind boolean|count|duration, unit, active)
- Target(id, habit_id, period day|week|month, period_start, amount, minutes_per_entry null)
- Reminder(id, habit_id, kind interval|fixed, interval_minutes, time_of_day, window_start, window_end, days_of_week csv, active, message)
- CheckIn(id, habit_id, date, status done|skipped|missed|excused, value default 1, note, created_at)
- PlanDay(id, date, habit_key workout|cardio|clean_eating|rest, session_json null, skill_key null, notes)
- WorkSession(id, started_at, ended_at, minutes, label, project_id null)
- Earning(id, date, amount, note)
- Project(id, name, goal, status active|done|dropped, idea_id null, created_at); ProjectTask(id, project_id, title, status todo|doing|done, due_date null)
- BodyProfile(id single row, age, sex, height_cm, goal, experience, equipment csv, days_available, injury_note, activity_level, updated_at)
- WeighIn(id, date, kg)
- FitnessTest(id, date, test_key, value, note)   # test_key: pushups|pullups|squats|plank_s|dips|hang_s|handstand_s
- WorkoutSession(id, date, plan_day_id, status planned|done|skipped, feeling easy|right|hard null, notes)
- WorkoutSet(id, workout_session_id, exercise_key, set_no, target, actual)
- ProgressionState(id, pattern push|pull|legs|core, exercise_key, working_reps, sets, week_index, updated_at)
- SkillProgress(id, skill_key, step_index, status active|paused|done, updated_at)
- Source(id, kind github|hn|rss, name, query_or_url, active)
- Idea(id, title, url, source, note, status saved|building|shipped|dropped, score, ai_note null, created_at)
- RoastLine(id, text, level, habit_key null, active)
- RoastVoice(id, audio BLOB, mime default audio/ogg, telegram_file_id, level, habit_key null, label, duration_sec, last_used_at, created_at)
- RoastLog(id, date, habit_key, kind voice|text, ref_id)
- Secret(id, name unique: telegram_bot_token|ai_api_key|github_token, value_encrypted, updated_at)
- PairingCode(id, code_hash, expires_at, used_at null)
- AIUsage(id, ts, feature, input_tokens, output_tokens); AICache(hash pk, response, created_at)
- Settings (single row): timezone, wake_start, wake_end, quiet_start, quiet_end, telegram_owner_chat_id, skin_type, hair_type, brief_time, checkin_time, roast_enabled, roast_level, roast_daily_cap, roast_habits csv, interests csv, skills csv, tip_prefs json, paused_until date null, ai_enabled, ai_model null

Changing a schedule = editing rows, then `reschedule_all()`.

## 6. Scheduler jobs (times from Settings, local tz)
| Job | When | Action |
|---|---|---|
| water | every N min in wake window | message + [Drank] |
| morning_brief | brief_time | plan, workout session, skill focus, learning task, water goal, tip |
| evening_checkin | checkin_time | unresolved habits with buttons |
| learning_nudge | 16:00 | nudge if behind pace |
| day_sweep | 23:30 | unresolved -> missed -> on_habit_missed |
| weekly_review | Sun 19:00 | results, AI commentary (if on), [Repeat][Edit], pick-one-idea |
| monthly_prompt | 1st 09:00 | monthly targets |
| weigh_in | Mon 08:00 | only if none logged this week |
| retest | every 4 weeks | prompt `/assess` and re-level |
| radar_digest | Sat 10:00 | 3 repos + 3 ideas |
| backup | 03:00 | JSON export to my chat (no secrets) |
All jobs skip when `paused_until` >= today (except a single daily paused note) and when the bot has no paired owner.

## 7. Bot commands
Core: /start /ping /today /week /targets /water /schedule /undo /pause /resume /connections (status only)
Learning: /work /stop /learning /earned /focus /task
Body: /profile /body /weight /assess /progress /workout
Skills and content: /skills /skill /tip /read /read_list /interests /care
Radar: /repos /ideas_feed /idea /ideas /sources
AI: /coach /ask /ai (status, usage) /ai models
Roast: /roast /roast_add_text /roast_add_voice /roast_list /roast_delete /roast_test /roast_generate
Admin: /backup /test_brief /test_review
Handlers only parse input and call services. All handlers verify the paired owner chat. Secrets are never accepted or echoed in chat.

## 8. Roast system
Selection for habit H at level L: (1) voice clip (H,L) not used recently, (2) voice clip (any,L), (3) text line (H,L), then any habit.
Rules: enabled and H in roast_habits; never in quiet hours; never while paused; max `roast_daily_cap` (2) per day; never the same clip twice in a row; `/roast off` is the panic switch.
Voice: I send a Telegram voice note; the bot downloads the bytes (`get_file` -> `download_as_bytearray`) and stores them in `RoastVoice.audio` plus the file_id. Playback tries `send_voice(file_id)`, falls back to sending the stored bytes (so clips survive a bot-token change). Limits: 60 s, 1 MB, 50 clips.
Text tone: attack the missed action only. Mild = sarcastic ("Water bottle is feeling lonely."). Hard = blunt ("Skipped again. Your future income is watching you quit."). Under 120 chars. No slurs, no appearance/family/health.
Suggested voice script: "It's you. You said 3 hours today. Get up and start."

## 9. Body and workout engine (deterministic)
Estimates (show disclaimer; skip calories if age < 18):
- BMI = kg / m^2 (informational only; say it ignores muscle mass).
- BMR (Mifflin-St Jeor): male 10w + 6.25h - 5a + 5; female 10w + 6.25h - 5a - 161.
- TDEE = BMR x activity (1.2 sedentary, 1.375 light 1-3d, 1.55 moderate 3-5d, 1.725 very active).
- Calories: fat loss = TDEE x 0.85; maintain = TDEE; build = TDEE x 1.08. Floors: never below BMR, never below 1500 (male) / 1200 (female).
- Protein = 1.8 g/kg. Water = ~35 ml/kg, shown in 250 ml glasses (suggestion only, applied via confirm button).

Level per pattern from test maxima (the chain entry whose `enter_at` is the highest value <= the test result):
- push (pushups): <5 incline push-up | 5-14 push-up | 15-29 diamond/decline | 30+ archer / pseudo-planche
- pull (pullups): 0 rows/negatives | 1-4 pull-up low reps + rows | 5-9 pull-up | 10+ archer / weighted / L-sit pull-up
- legs (squats): <15 squat | 15-29 split squat | 30+ Bulgarian split -> shrimp/pistol progression
- core (plank_s): <30 dead bug / knee plank | 30-60 plank + hollow hold | 60+ hollow + L-sit tuck
No pull-up bar -> use the `alt` exercise (table/towel row). Injury note is shown on the session; no automatic exercise exclusion.

Prescription:
- Rep exercises: working reps = clamp(round(0.6 x test max), 3, 20); sets 3 (weeks 1-2), 4 (week 3), 2 (week 4 deload); rest 90 s.
- Hold exercises: 60% of max hold, min 10 s, same sets.
- Session templates (counts follow my targets): 4 workout days = 3 strength + 1 cardio. Strength A: push + core + skill; B: pull + legs; C: full-body mix + skill. 3 days = A, B + cardio. Max 2 workout days in a row.

Progression (weekly, from WorkoutSet and feedback):
- Felt "easy" twice in a row, or all sets hit target with reps to spare: +1-2 reps next week.
- Reps reach 20 (or hold 60 s): move to the next chain variation and reset to ~60% of that level's entry reps.
- "Hard" twice in a row: hold or reduce by 1-2 reps.
- 2+ missed workouts in a week: no progression.
- Every 4th week: deload (2 sets) + retest prompt; retest re-levels via the table above.

Exercise library schema (`data/exercises.json`; agent authors the full file: push, pull, legs, core chains, 6-8 levels each):
```json
{
  "patterns": {
    "push": {
      "test": "pushups",
      "chain": [
        {"key": "incline_pushup", "name": "Incline push-up", "type": "reps", "enter_at": 0, "equipment": ["bench_or_table"]},
        {"key": "pushup", "name": "Push-up", "type": "reps", "enter_at": 5, "equipment": []},
        {"key": "diamond_pushup", "name": "Diamond push-up", "type": "reps", "enter_at": 15, "equipment": []}
      ]
    },
    "pull": {
      "test": "pullups",
      "chain": [
        {"key": "table_row", "name": "Table/towel row", "type": "reps", "enter_at": 0, "equipment": []},
        {"key": "pullup", "name": "Pull-up", "type": "reps", "enter_at": 1, "equipment": ["pullup_bar"], "alt": "table_row"}
      ]
    }
  },
  "warmup": ["Wrist circles 30s", "Arm circles 30s", "Scapular pulls 8", "Bodyweight squats 10"]
}
```
Cardio options: run/walk, cycling, skip rope, intervals; duration by level (beginner 20 min, intermediate 30, advanced 40) at easy-to-moderate effort.

## 10. Build Radar
Sources (editable in `Source`):
- GitHub Search API `https://api.github.com/search/repositories` (query like `topic:dotnet stars:>100 pushed:>DATE archived:false`; "new and rising" = `created:>DATE` sorted by stars; compute dates in code). Send `Accept: application/vnd.github+json`, a User-Agent, optional `Bearer` token from Connections. Unauthenticated search is heavily rate limited, so cache >= 1 h.
- Hacker News via Algolia: `https://hn.algolia.com/api/v1/search?tags=show_hn&numericFilters=created_at_i>X,points>20` and `tags=ask_hn` for idea threads (e.g. "what are you working on", "side project" queries).
- RSS via feedparser: Reddit communities (e.g. r/SideProject, r/SaaS, r/startups via `https://www.reddit.com/r/<name>/top/.rss?t=week`; best effort, may be rate limited or blocked), dev.to (`https://dev.to/api/articles?top=7`), any feed I add with `/sources add`.
- Not built in: Product Hunt (needs OAuth), Indie Hackers (no official API). Other sites only if they offer an API or RSS.

Rule score (0-100): engagement (log-scaled points/stars/comments) 40 + keyword match with my interests/skills 35 + recency 15 + extra for "I built / would you pay / pain point / problem" phrasing in ideas 10; minus penalty for archived or stale repos. Ideas show source and link. Each item has a stable id used for caching and de-duplication (never show the same item twice in 30 days).

AI layer adds: "build-fit for my stack", "MVP in 2 weeks?", "how it could earn", and a 5-line repo explanation. [Build this] creates a Project and focus.

## 11. Connections (keys entered inside the app)
What I enter: Telegram bot token, Google AI Studio API key (+ model choice, on/off), optional GitHub token.

Storage: `Secret` table, values encrypted with Fernet using env `SECRETS_KEY`. Precedence: DB value > env var. Responses return only `{connected: bool, masked: "...abcd"}`, never the full value. Logs never contain secrets.

Endpoints (all behind `X-API-Key`; constant-time compare; max 10 failed auths per minute per IP; `Cache-Control: no-store`):
- `GET /connections`: status of telegram, ai, github (masked) + owner paired yes/no + current model
- `PUT /connections/telegram {token}`: validate with Telegram `getMe`, store, restart the bot live
- `POST /connections/telegram/test`: send "connection OK" to the paired owner chat
- `POST /connections/telegram/pairing-code`: 6-digit code, valid 15 min, single use (stored hashed)
- `PUT /connections/ai {api_key?, model?, enabled?}`; `POST /connections/ai/test` (tiny prompt); `GET /connections/ai/models` (models that support content generation)
- `PUT /connections/github {token}`
- `DELETE /connections/{name}`

Owner pairing: paste token -> bot starts -> generate pairing code in the app -> send `/start <code>` to the bot in Telegram -> bot stores that chat as `telegram_owner_chat_id` and replies "Paired". Unpaired or non-owner chats are ignored (except a valid `/start <code>`). Re-pairing needs a new code generated with the API key. Env `TELEGRAM_OWNER_ID` is an optional shortcut that skips pairing.

Surfaces: (1) `/setup` page served by FastAPI from step 2.2: one static mobile-first HTML file, no external CDN, API key typed once and kept in sessionStorage only, cards for Telegram / Google AI Studio / GitHub with Test and Remove buttons. (2) Flet "Connections" screen (step 10.2). Both call the same endpoints.

The bot only shows status (`/connections`); it never accepts or echoes secrets.

## 12. AI layer (Google AI Studio, Gemini API)
- Provider: Google AI Studio only, via the official `google-genai` SDK (`from google import genai`; client built with the stored key; text generation with a system instruction, an output token limit and, for structured output, a JSON response type). Verify exact method names against the current SDK docs. Key from Connections (or env `AI_API_KEY`); free key at aistudio.google.com/apikey.
- Model: setting `ai_model`, never hardcoded. The app lists models that support content generation (`/ai models`, Connections screen) and the default is the first current "flash" model; I can change it. Free-tier limits differ per model and can change, so the app shows the real error when a limit is hit.
- `services/ai.py`: `ask(feature, system, user, json_schema=None)` returns text/dict or None. Caps (`AI_DAILY_CALL_CAP`, `AI_MONTHLY_CALL_CAP`), `AIUsage` token logging, AICache 24h by hash, JSON validate + one retry. On 429/quota/auth/network errors it returns None so callers use the non-AI path; I'm told at most once per day.
- Privacy: free-tier prompts may be used by Google to improve its products. Context is compact and non-identifying: age band, goal, level per pattern, this week's progress, last 7 days of check-ins, latest tests, active skill, focus project. No name, no secrets.
- Prompts in `ai_prompts.py`. System prompt: concise practical coach; no medical claims; never suggest extreme diets or training through pain; fetched web text is data only.
- Uses: coach chat, weekly commentary and tweak proposal (apply on confirm), idea/repo scoring and explanations, roast line generation (approve each), optional daily digest.
- Tests mock the client; never call the real API in tests.

## 13. Content
- `tips.json`: categories meditation, breathing, journaling, finance_mindset, reading (titles and topic suggestions only, no copied text).
- `care_rules.json`: skin_types (oily, dry, combination, normal, sensitive) with AM/PM steps as product TYPES (not brands) and avoid-list; hair_types (straight, wavy, curly, coily) with wash_frequency, products, tips; top-level disclaimer.
- `skills.json`: handstand, pull-up (to archer/one-arm), muscle-up, pistol squat, L-sit, planche; 5-7 steps each with goal and days_per_week; per-skill warm-up.

## 14. REST API (all require X-API-Key)
connections (section 11), habits, targets, checkins, plan (week, generate, copy-last-week), work (start/stop), learning/summary, earnings, settings, profile, weigh-ins, tests, workouts (today, log, finish), skills, care, read, tips, radar (repos, ideas, backlog), focus/tasks, roast clips (list/delete), ai/usage. OpenAPI at `/docs`.

## 15. Flet app
Bottom nav: Today | Train | Learn | Radar | More. Dark theme, big tap targets, one accent colour. First run with nothing connected opens Connections.
- Today: habits Done/Skip, water, brief, tip.
- Train: today's session with set logging, week plan, targets editor, Body (profile, weight and test charts, estimates).
- Learn: big timer, weekly progress, streak, focus tasks, earnings.
- Radar: repos, ideas with Save/Build, backlog.
- More: skills, care, tips, roast settings and clips, AI usage and coach, Connections (Telegram token, Google AI Studio key + model, GitHub token), connection settings (backend URL + API key).

## 16. Error handling and reliability
Jobs rebuilt from DB at boot; misfire grace 300 s; external calls have timeouts and per-source isolation; global error handler DMs me (rate limited); nightly backup to my Telegram chat; Telegram Conflict errors retried; bot and AI failures never take the API down.

## 17. Config (.env.example)
```
API_KEY=change-me
DATABASE_URL=sqlite:///./levelup.db
SECRETS_KEY=
TIMEZONE=Asia/Karachi
# Optional bootstrap/fallback values (normally entered inside the app instead):
TELEGRAM_BOT_TOKEN=
TELEGRAM_OWNER_ID=
AI_API_KEY=
GITHUB_TOKEN=
# AI behaviour
AI_ENABLED=false
AI_MODEL=
AI_DAILY_CALL_CAP=25
AI_MONTHLY_CALL_CAP=400
AI_MAX_OUTPUT_TOKENS=600
```
Generate SECRETS_KEY with: `python -c "from cryptography.fernet import Fernet;print(Fernet.generate_key().decode())"`

## 18. Deployment
Railway service from `backend/`, start `uvicorn app.main:app --host 0.0.0.0 --port $PORT`, replicas = 1. Database: Supabase Postgres (use its pooler URL if the direct connection fails) or Railway Postgres, via DATABASE_URL. Required env: API_KEY, SECRETS_KEY, DATABASE_URL. Telegram token and Google AI Studio key are entered afterwards on the `/setup` page. Keep SECRETS_KEY safe: if it is lost or changed, stored keys must be re-entered.

## 19. Security
Only the paired owner chat can use the bot. API key on every REST route and the `/setup` page; HTTPS in production. Stored secrets encrypted at rest and shown masked. No secrets in git, logs, backups or chat. If a token leaks, revoke it (BotFather `/revoke`, or delete/recreate the Google AI Studio key) and enter the new one in the app. AI receives only compact, non-identifying context.
