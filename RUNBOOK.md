> **3D SWITCH (owner 2026-12-02) — overrides EVERYTHING below:** Sanoqboz reels are now made and published by the Oracle server pipeline
> `/opt/sanoq3d` (porcelain 3D style, money + shock topics, 1 reel/day at 20:00 Tashkent + Trial Reel, YouTube via upload relay).
> Cloud/scheduled runs of this repo must NOT write, voice, render, upload or schedule any Sanoqboz reel any more (it would double-post and spend
> ElevenLabs credits twice). If you are such a run: check nothing, change nothing, report "3D switch: skipped" and stop.

# SANOQBOZ — daily production runbook

> - **YOUTUBE VIA UPLOAD RELAY (owner 2026-11-29) — overrides every "schedule the YouTube post in Metricool" step below:** every YouTube video of this channel (long and Shorts) is published with `python3 upload_client.py request <RUN> --creds /tmp/drive_creds.json --meta meta.json --video <full-quality master> --thumb <thumb> [--captions uz.srt]` then `... wait <RUN>` (meta.json `"channel": "sanoqboz"`, `"defaultLanguage": "uz"`, `"defaultAudioLanguage": "uz"`, `"captions_lang": "uz"`, title, description, tags, publishAt UTC, type long|short, optional playlist/comment — full spec in the docstring of `cinema/upload_client.py` in the ituraev97/ytdash-briefs repo (copy that file next to the episode if it is not here); the Metricool post for the reel keeps only instagram + tiktok, no youtube provider/youtubeData). Do NOT create YouTube posts in Metricool any more (double publication). Metricool stays for TikTok / Instagram / other networks only. Put the returned videoId and step results in the run report.

> - **VOICE RULES (owner 2026-11-28): work HARD on intonation, pace and pronunciation; this channel has its OWN voice — ElevenLabs mirzaev, Uzbek (reserved for Sanoqboz; YUZ must not use it). Uzbek pronunciation: Latin script with correct oʻ/gʻ, numbers in words, foreign names respelled the Uzbek way. Never use another channel's voice.**
>   Intonation: give every line a tone/energy (≈25% energetic on reveals, numbers, verdicts; ≈15% calm for context; rest normal); short sentences of varied length, the key word at the end, commas where a speaker breathes; never one flat tone for a whole video. After voicing measure the take: pitch variation ≥ 4 semitones, loudness range ≥ 6 LU — re-voice a flat take.
>   Pace: long narration 150–165 wpm (sleep content excepted: keep its slow pace), Shorts 160–180 wpm; never speed long narration up to fit a duration — cut words; no silence > 0.6 s except one deliberate beat (sleep pipeline: its verse pauses stay).
>   Pronunciation: numbers, dates, money, units written out in words in the TTS text; every unclear name/place/foreign word gets a phonetic respelling for the voice only (real spelling in captions/titles); keep them in `voice_lexicon.md` and reuse them; acronyms as letters with hyphens (F-B-I) unless said as a word. Speech-recognition check: any misread name → re-voice before rendering.


One run = **1 vertical reel (35–45 s + YUZ promo, Uzbek Latin)** for ONE Tashkent day, published at **20:00 Asia/Tashkent** (+ Trial Reel 21:00) to Instagram (Reel), YouTube (Short) and TikTok. No Facebook.

> **Owner rule 2026-11-11 — ONE reel per day (ElevenLabs credits are running low).** Only the 20:00 slot (+ its Instagram Trial Reel at 21:00). Wherever below this runbook still mentions 3 reels, 08:00/13:00 slots, s08/s13/c08/c13 or EP08/EP13 — ignore those parts: make one episode, upload only s20.mp4 + c20.jpg, schedule only the 20:00 post and the 21:00 trial. A day is "taken" if its 20:00 daily post exists. **Rubric rotation:** take the rubric (Nega / Qanday — qiziq · Agar… · Internetda pul) whose most recent `done` date in backlog.md is the oldest (tie → Internetda pul, then Nega / Qanday, then Agar…), and its first `todo` row. Exactly ONE ElevenLabs generation per run (generations_count 1, never retry a generation that started).
> **Owner rule 2026-11-17 — NEW METHOD, overrides sections 1, 3, 4, 5, 6 below.** (1) Topics: rubric **«Vau / Che?»** in backlog.md — new, hype things that make the viewer say "what?!" or "wow": hidden tricks of real objects, explained in 3D. Take its first `todo` row (other rubrics only if it is empty). (2) Style: `remotion/STYLE3D.md` — a real 3D model downloaded from Sketchfab (token in the task prompt, never commit/print it) in the light studio; copy `episodes/044-maybax-sakrash/rv/*`. (3) Voice: **ElevenLabs only** (owner rule 2026-11-17 08:26 — Edge TTS is NOT used): `creative_generate_speech`, model eleven_v4, voice mirzaev `RaNVfTYq3HYeFPLng6XN`, generations_count 1, never retry a started generation; download content_url → EP/raw.mp3; meta.json speed 1.12; `python3 pipeline/prep.py EP` → nar_f.wav + words.json. Script 90–110 words, numbers as words, hook in the first sentence, last line «… do‘stingizga yuboring!». (4) Captions: `python3 pipeline/caps3d.py EP`. (5) Render with `GL=swangle`. Facts, sources, safe zone, YUZ promo, upload and Metricool steps stay as below. Credit CC-BY model authors in the caption.

## IDEAS FROM DASHBOARD — owner decision 2026-11-28 (applies to every topic choice)
Before choosing a topic, read `ideas/next.md`. It is rewritten every morning by the owner's analytics dashboard from this channel's
YouTube/Metricool numbers, competitor videos that are breaking out right now, and fresh news. Take the highest-priority idea that fits
this channel's rules, sourcing/fact standards and available footage (P1 first). If none fits, choose as usual and say in the run report
which idea was skipped and why. The idea is the TOPIC only — research, script and visuals stay our own; never copy a competitor's video.
ALWAYS follow `ideas/growth.md` (growth rules: packaging, thumbnails, length, voice — owner 2026-11-28; it overrides older thumbnail/length lines of this file where they conflict).
Also follow `ideas/playbook.md` (weekly HOW-TO: length, hooks, title formulas, thumbnails) where it does not conflict with this runbook.
After publishing, append one line to `ideas/used.md`: `<idea id> | <date> | <published title>`.

## Shorts: cadence + hook rules — owner decision 2026-11-23
Full text: yt-pilot HOOK_RULES (30 days of Metricool data, 10 channels: Shorts opening with a hard NUMBER, a FAMOUS NAME/BRAND or a "why…?" PARADOX won 5–50x;
channels posting 3–6 look-alike Shorts a day decayed). Applies to the YouTube Short; Instagram/TikTok and everything else in this runbook unchanged.
- CADENCE: max 2 YouTube Shorts per Tashkent day, ≥ 6 h apart. Sanoqboz already posts 1 a day (20:00) — keep exactly that, do not add more.
- SCORECARD before scheduling (target ≥ 7/10): Hook 0–4 (first sentence + cover/first frame has a hard number in so‘m/%, a famous name/brand
  (Payme, Click, MrBeast, Cobalt, Maybach…) or a paradox question — on screen AND spoken); Payoff 0–3 (the hook's promise is paid in the last 2–3 s
  before ShareEnd); Freshness 0–2 (new topic/angle, not yesterday's hero object/look); Clarity 0–1 (understandable with sound off). If < 7, fix the
  free parts first (YouTube title, cover words, first-frame headline — never re-run the voice generation); if still < 7, schedule the post without the
  `youtube` provider (Instagram + TikTok as usual) and tell the owner why.
- WHAT WINS HERE: everyday money topics with a number — "Payme, Click o‘tkazma qanday ishlaydi? 4 qadam" 685, "MrBeast bitta videoga qancha sarflaydi
  va qancha topadi" 270, "Metan yoki benzin: Cobalt 1 yilda qancha yeydi?" 248, "Internet bir hafta o‘chsa nima bo‘ladi?" 247, "Elektr hisoblagich
  qanday hisoblaydi? 650 va 900 so‘m" 239. Lowest: abstract physics/tech "Nega…?" without money or a name (samolyot oynalari 17, Formula 1 30, poyezd 45).
  Keep the rubric rotation/«Vau / Che?» topic choice above, but give every topic a money/number or famous-brand angle in the hook and title where the
  facts allow (e.g. "… qancha turadi?", "… so‘m").
- TITLE (youtubeData.title): [number] + [stakes], [famous name/brand] + [unexpected fact], or "Nega/Qanday…?" + paradox; key query first, ≤ 60 characters.
  Banned: "Bilasizmi…?" (did you know), "Mana nima bo‘ldi…" (here's what happened), quizzes "3 soniyada top", plain recaps without a number or name.
- HOOK: frame 0 = the most surprising sentence, no logo/title card, no slow start; on-screen hook ≤ 7 words, large, upper part of the safe zone.
  End on the payoff. Reel length, ShareEnd and the YUZ promo stay as in the owner rules below (the hook-rules 20–40 s / 1 s-outro limits do not override them).
- VARIETY: one 3D style, so vary the hero object type and the shot language (x-ray / callouts / big counter) — never the same kind of hero object two days running.
- Dead-hook check: a Short with average view duration < 5 s after 48 h (Metricool) = that hook style is dead, don't repeat it.
- WEEKLY (Monday run): read the last 7 days of YouTube Shorts (views + avg view duration), list top 3 / bottom 3 and add one line "what won" under this
  section — repeat the winners' hook pattern, drop the losers'.

Owner talks Russian. Channel: @sanoqboz, slogan «Raqamlar gapiradi». Animated infographic explainers in the sanoqboz brand (Remotion, style in remotion/STYLE.md).

## 0. Setup (fresh container)
```bash
# needs: add_repo owner=ituraev97 repo=sanoqboz_media access=push
git clone --depth 1 https://github.com/ituraev97/sanoqboz_media /home/claude/sanoqboz_media
R=/home/claude/sanoqboz_media/remotion; P=/home/claude/sanoqboz_media/pipeline
bash $R/tools/setup.sh          # Remotion deps, Oswald/Inter/JBM fonts, brand mark+lockup, Kenney SFX
```
Chromium headless shell + ffmpeg are preinstalled. Network allowlist (owner set it): storage.googleapis.com, elevenlabsusercontent.com (ElevenLabs audio content_url), api.elevenlabs.io, videos.pexels.com, www.pexels.com.
**Style = `remotion/STYLE.md` (owner's playbook + sanoqboz brand). Read it fully before writing scenes.** Reference episode: `episodes/014-shtraf-kamera/` (script, meta.json, rv/ep.ts, rv/scenes.tsx, rv/sfx.json).

## 1. What to make
- Target date = tomorrow (Asia/Tashkent), or today if the run starts before 05:00 Tashkent and today's daily slots are empty. Metricool `getScheduledPosts` blogId **7755543** (brand "Sanoqboz", tz Asia/Tashkent) for that date: count ONLY daily posts in the 08:00 / 13:00 / 20:00 slots (instagram+youtube+tiktok). Instagram-only trial posts of old videos at other times (10:30, 15:30, 22:15…) do NOT count. All 3 slots taken → stop and report; some taken → make only the missing ones. A slot less than 30 min away → use the nearest time 30+ min ahead.
- Owner rule 2026-11-07 (goal of the channel = bring clients to yuzeconomy.uz; data: curiosity/fun topics get 5 000–160 000 views and 30–60 s watch time, dry money/tariff/fraud topics 50–260 views and 9–24 s): take the first `todo` row of each rubric in `backlog.md`: 08:00 **Nega / Qanday — qiziq** (curiosity, regions, everyday science/tech), 13:00 **Agar…** (fun fantasy on real numbers), 20:00 **Internetda pul** (YUZ-adjacent: YouTube/Shorts income, faceless channels, AI tools, freelance — after it the YUZ promo is a natural next step). The «Zaxira» rubric (dry money / fraud topics) is used only if a main rubric runs out, and only with a surprising angle. Episode folder `episodes/NNN-slug/` (NNN = next number).

## 2. Facts (decide everything)
- Every number in the script must come from a page you opened (stat.uz, gov.uz, kun.uz, gazeta.uz, spot.uz, official reports; Wikipedia only as a map). Write `sources.md` (claim → URL).
- Prefer current Uzbek data (prices in so‘m, Tashkent context). If a figure is an estimate or your own calculation, say “taxminan” and show the calculation on screen in a chip.
- No politics, no criticism of officials, no religion debates, no real private people. Named public people: only facts they stated themselves or reliable press reported. “Agar…” episodes are clearly fantasy built on real numbers.
- Safety/scam episodes: explain how to protect yourself, never a step-by-step of the scam.

## 3. Script → `script.txt` (plain, for alignment) + `prompt.txt` (same text with ElevenLabs v4 tags)
- **90–110 words → 35–45 s** after speed 1.06–1.12 (owner rule 2026-11-07: shorter reels so more viewers reach the YUZ promo). Hook in the first 1.5 s, twist by ~50 %, 5–7 chapters. Uzbek Latin with correct o‘ g‘ (U+2018) and ’.
- Numbers written as words (ElevenLabs reads them right). Short sentences. Hook question in the first sentence (no intro). One light, kind joke about everyday life (ona, xotin, qaynona, Damas, to‘y, osh…). Pause «...» before the twist. Structure: hook → mechanism step by step → twist around 55 % («Endi qiziq joyi...») → payoff → last line «Buni … do‘stingizga yuboring.» (the ending scene is the share sheet). Abbreviations spelled for TTS in prompt.txt only (BHM → be-ha-em, SMS → es-em-es).
- Tags allowed: [curious] [serious] [warm] [intrigued] [dramatic] [softly] [whispers].

## 4. Voice (ElevenLabs connector, owner plan Creator)
- `creative_generate_speech`: model `eleven_v4`, voice **mirzaev `RaNVfTYq3HYeFPLng6XN`**, **generations_count 1** (owner rule), flow_id `xzPQiLWcQ1A1HZLw9uNR` (or create one). Poll `creative_get_flow_run_status`; download `content_url` → `EP/raw.mp3` with curl. Never re-run a generation to “retry” (costs credits) unless it failed.
- ≈1 000 credits per reel.

## 5. Timing → captions
```bash
EP=/home/claude/sanoqboz_media/episodes/NNN-slug
# meta.json: {"title":..,"speed":1.08,"pause_at":null,"num_words":[],"caps":{"merge":[[["bir","ming","sakkiz","yuz"],"1 800"]],"kw":["kamera","jarima"]}}
python3 $P/prep.py $EP              # raw.mp3 -> nar_f.wav (silence trim + speed), words.json; prints DURATION
python3 $R/tools/mkcaps.py $EP      # -> EP/rv/caps.ts (≤4 words/line, numbers shown as digits via "merge", keywords boxed via "kw"); prints word times
```
- Pick `speed` 1.06–1.12 so the reel is 35–45 s. `merge` turns spelled-out numbers into digits on screen; every number on screen = what the voice says.

## 6. Scenes (Remotion, new style — NO stock clips, NO old canvas pipeline)
- `EP/rv/ep.ts`: `TOPIC` (lowercase Uzbek topic line for the HUD), `TINT` ([start,end] red background pulse around the twist, or null), `END` (= last word end + ~2 s), `CH` (7–9 chapters `[start, 'name']`, first at 0, short lowercase Uzbek names), `T` (word start times you need).
- `EP/rv/scenes.tsx`: one component per chapter + `HITS` (screen shakes) + `export const Video = () => <Reel scenes={[...]} hits={HITS} />` + `export const Cover`. Copy the structure of `episodes/014-shtraf-kamera/rv/scenes.tsx`. Primitives are in `remotion/src/kit.tsx` (Layer, Head, Pill, Glow, Stamp, Num, Card, Src, flight, fmt, flashAt, Road, SmsScreen, Avatar, **ShareEnd** for the standard ending); art in `remotion/src/Art.tsx` (Phone, Car, CarFront, Plate, CamPole, Gauge, Packet, Donut, Piyola, Logo, Lockup). Add new art for the topic in scenes.tsx (generic objects, no real logos/brands).
- One big hero object per frame; headline at y 490; everything inside x 70–930, y 470–1410; first frame already shows the hook headline (scene/headline start at t0 = -1). Source line (`Src`) under every statistic.
- The ending is always `ShareEnd` (share sheet → "Yuborildi ✓" → sanoqboz lockup).

## 7. Check, audio, render
**YUZ promo (owner rule 2026-11-04):** `render.sh` automatically appends `pipeline/assets/yuz_promo.mp4` (7 s, YUZ course ad with voice, -14 LUFS; v4 2026-11-07: money hook "$180 000 / oy" — vidIQ estimate, not views) after the ShareEnd ending of every reel. Do not remove or re-voice it; `NO_PROMO=1` only if the owner asks. Final length = reel + 7 s.
```bash
bash $R/tools/use.sh $EP                              # copies rv/* into the template, typechecks, bundles
bash $R/tools/stills.sh $EP/prev 0.3 2 4 ... (every ~2 s, 30+ stills)   # -> $EP/prev/sheet1.jpg, sheet2.jpg
```
Look at every sheet yourself (Read the jpg). Fix overlaps, cut-off text, empty frames, anything in the red zones, wrong numbers; re-run use.sh + stills. **At least 2 rounds.**
- Cover: `Cover` still — lockup on top (y≈300), grey mono kicker, huge yellow 2–4-word question (Oswald), hero art, green/red payoff line; all text within y 280–1640. Check `$EP/cover.jpg` after render.
- `EP/rv/sfx.json`: `{"twist":[t0,t1] (music drops out), "cues":[[time,"whoosh|boom|boomS|shutter|ping|tick|riser|ticks:N:step|ui:<kenney file>|casino:<file>|digital:<file>",gain,pan?]...]}` — whoosh on every chapter change, ticks under counters, ui:confirmation_* for "yes/ok", boom on the twist and big numbers (see episode 014).
```bash
python3 $R/tools/audio.py $EP && bash $R/tools/mix.sh $EP      # music.wav + sfx.wav -> mix.wav (-14 LUFS)
nohup bash $R/tools/render.sh $EP > $EP/render.log 2>&1 &      # ~25 min per reel on 2 cores -> EP/final.mp4, cover.jpg, final_sheet.jpg
```
Wait for "RENDER DONE" in render.log (Monitor / background until-loop; never sleep in the foreground). Renders one at a time — use the waiting time to write the next episode. QA: 41–52 s (reel 35–45 s + ~6.4 s YUZ promo after the 0.6 s cross-fade), ≈ −14 LUFS, Read final_sheet.jpg.

## 8. Upload (public raw URLs for Metricool)
Branch = weekday of the Tashkent publish date: drop-mon … drop-sun. Orphan commit with only that day’s 3 files, force-push. **Commit/stash main changes (backlog, pipeline) first** — `git rm -rqf .` wipes uncommitted edits of tracked files:
```bash
cd /home/claude/sanoqboz_media && git checkout --orphan up && git rm -rqf . && cp $EP08/final.mp4 s08.mp4 && cp $EP13/final.mp4 s13.mp4 && cp $EP20/final.mp4 s20.mp4 && \
cp $EP08/cover.jpg c08.jpg && cp $EP13/cover.jpg c13.jpg && cp $EP20/cover.jpg c20.jpg && git add -f s08.mp4 s13.mp4 s20.mp4 c08.jpg c13.jpg c20.jpg && git -c user.name="sanoqboz bot" -c user.email="ituraev97@users.noreply.github.com" commit -qm "drop DATE" && \
git push -f origin up:drop-XXX && git checkout -q main && git branch -D up
```
URLs `https://raw.githubusercontent.com/ituraev97/sanoqboz_media/drop-XXX/s08.mp4` and `.../c08.jpg` → `curl -sI` must be 200.

## 9. Schedule in Metricool (blogId 7755543, timezone Asia/Tashkent)
One `createScheduledPost` per reel with providers instagram + youtube + tiktok (NOT facebook):
- `text`: Uzbek caption — line 1 = hook question; 2–3 short sentences; «Manbalar: …» (short site names); 4–5 hashtags (#sanoqboz + topic tags, Uzbek).
- `firstCommentText`: the comment question.
- `instagramData`: {"type":"REEL"} — the normal Reel on the main post.
- PLUS, owner rule (2026-11-02): every reel ALSO goes to Instagram as a Trial Reel (shown to non-followers). Second `createScheduledPost` per reel: providers [instagram] only, same media/text/firstCommentText, `instagramData` {"type":"TRIAL_REEL"}, time = slot + 1 h (09:00 / 14:00 / 21:00). So each day = 3 posts (IG Reel + YT Short + TikTok) + 3 IG Trial Reels.
- `youtubeData`: {"title": ≤60 chars Uzbek with the key query first, "type":"short","privacy":"public","category":"EDUCATION","madeForKids":false,"tags":[...]} 
- `tiktokData`: {"privacyOption":"PUBLIC_TO_EVERYONE","title": short}
- `media`: [raw mp4 URL]; `autoPublish`: true; `videoThumbnailUrl`: raw URL of cNN.jpg (the branded cover). If Metricool rejects the thumbnail, retry once with `videoCoverMilliseconds`: 1500 instead.
- Verify with getScheduledPosts.

## 10. Close the run
- Commit to main: episodes/NNN-*/ (script.txt, prompt.txt, meta.json, sources.md, words.json, rv/* — NOT mp3/mp4/wav/png/jpg, not prev/), backlog.md rows → `done YYYY-MM-DD`.
- Message the owner in Russian: 3 titles with times, one line each, anything that needs attention.

## Promise rule (owner decision 2026-11-24)
- The title/hook promise is delivered fast and fully: long videos show the promised thing within the first 60 s and spend >= 25% of the runtime on it; Shorts pay the hook in the last 3 s. Never a title that sells one moment the video barely shows.
- Against the "AI slop" impression: real material first (real photos, pages, footage), clear opinions, no filler or repeated recaps.
