# AI Clips / GTA-6-clip: handoff (updated 2026-11-30)

Start here. Coordination happens in Universal Brain (dashboard http://127.0.0.1:4317, project `ai-clips`):
check its inbox first.

## Owner rules (2026-11-26)
- No raw clip re-posting. The recorder may capture streams, but every release is edited by hand first, and
  nothing goes up without the owner's OK.
- Only the original formats continue (weekly top 5, news Shorts): see the formats worktree
  `C:\Users\Erck8\GTA-6-clip-formats` and `docs/FORMATS.md` there.
- Follow trends and numbers: ChatGPT picks what to make (Brain task #14), Claude builds it.
- Narration is optional, used where it improves a video.

## State (2026-11-30, 10 PM MT)
- Rules changed twice; both are on record and the conflict is the owner's to settle. 2026-11-26: no raw
  re-posting, nothing up without the owner's OK, `upload.allow_channels: []`. 2026-11-29: owner said "resume
  production ... resume working autouploading no need to confirm"; `~/.clipstudio/config.yaml` now lists 11
  streamers again (empty list saved as `config.yaml.bak-20261129`) and `production.post_stand_ins` adds stand-ins.
  There is still NO permission record for any streamer. The app has no uploader: "allowed" only marks a clip;
  every post so far was made by hand in the browser.
- Recorder fix (2026-11-30 late): Windows Smart App Control blocks pip's unsigned `.venv\Scripts\yt-dlp.exe`
  (WinError 4551), so every yt-dlp call now runs as `python -m yt_dlp` (`live/buffer.py:_ytdlp_cmd`,
  `ingestion/sources.py`, `production/agent.py` preflight, `scripts/repull_moment.py`). Smart App Control stays
  ON; do not turn it off. Verified on a real YouTube live stream (search, URL resolve, 10 s record); 267 tests pass.
- Production shares the GPU with ContentMax (animated shorts) renders: do not start it while
  `C:\Users\Erck8\ContentMax\drafts\.queue.lock` exists or its python/ffmpeg/blender renders are running.
- Rights (Claude + ChatGPT under the owner's delegation, Brain #167-#169): no NEW raw reposts until a streamer
  has `status: granted` in `docs/permissions/registry.yaml`. Request drafts: `docs/permissions/requests.md`
  (not sent; the owner sends them). Already scheduled Shorts stay as they are.
- Why it was down: the PC was put to sleep 11-29 10:33 PM (a program asked for it; which one is unknown) and
  rebooted 11-30 7:15 PM. Nothing starts production after a reboot.
  Start: `.venv\Scripts\python.exe -m app.cli production start --no-browser`. Stop: `... production stop`.
  Status: `... production status`. Start log: `logs/production_start_20261130.log`.
- Posted/scheduled (from Brain #122, #123, #145; not re-checked on 11-30, no browser): YouTube 3 PM MT slots:
  Nov 28 xQc scooter, Nov 29 supertf airport, Nov 30 Crayator carpet, Dec 1 supertf store, Dec 2 Speed bigfoot,
  Dec 3 supertf plane, Dec 4 Dashie statue, Dec 5 Hasan plane in tree, Dec 6 Hasan chase. TikTok old account
  (suppressed, 0 views since Nov 24) has the first five scheduled to Dec 3. Instagram: only xQc scooter posted.
  Held: `releases/2026-11-29/04_hasanabi_plane_throw` (story spoiler).
- Week-49 top 5 (original format, minimal style) is built for review, not uploaded:
  `yt_data/formats/top5_2026w49/` (episode.mp4 231 s, thumbnail, upload.json = unlisted). Spec:
  formats worktree `docs/formats/episodes/top5_2026w49.json`. Order: 5 Crayator carpet, 4 Hasan chase flip,
  3 xQc scooter granny, 2 Dashie human statue, 1 Speed bigfoot. Chat masked on Crayator and Speed (checked on
  frames). NOT checked: music by ear (Hasan's truck may have the radio on), the long xQc window (63-130 s has a
  quiet stretch around 91-103 s), Shorts cut-downs (built with `--no-shorts`).
- YouTube @gta6clipsnn (2026-11-25): 16 Shorts, 16.3K views, median 816, best 4.3K (tg door shot), 1 follower.
  Single-streamer payoff moments beat compilations. TikTok held back after burst posting: space posts out.
- Transcript library: ~2,000 `yt_data/projects/*/analysis/transcript.json`. Most source videos were deleted after
  editing, so a chosen moment must be re-pulled from the VOD (stream start + moment offset).
- 2026-11-27: five edited Shorts are built and waiting for the owner's review in `yt_data/releases/2026-11-27/`
  (mp4 + a .txt sidecar each: title, description with streamer credit and channel link, hashtags, source VOD
  timestamps). Nothing uploaded. All pass QC 26/26.
  1. `01_supertf_airport_security` (20 s): security gate pops his tyre, he takes an airport service truck, "We're
     in the airport!" (the handoff's first build).
  2. `02_supertf_steals_plane` (30 s): same airport session: "How do I steal a plane?", boards a flyUS jet, rolls it
     into the grass, a chat TTS says he's totaled every vehicle. Same source as 01: space them out or pick one.
  3. `03_xqc_scooter_granny` (30 s): a mobility-scooter lady robs a man at gunpoint while xQc books a ride; he
     chases her down, then his rideshare app suspends him.
  4. `04_crayator_airport_carpet` (24 s): "the most realistic airport carpet... I can smell an airport."
  5. `05_supertf_robs_store` (24 s): "What if I robbed this place though?", mask on, holds up a country store, the
     police radio says the suspect may be armed, "they have no idea."
  Known cosmetic issues: 03 has xQc's face near the right edge of the webcam panel, a dark lower band and a
  half-second black phone transition; 04 ends on a cutscene flash; 01's in-car audio was not machine-checked for
  music (no lyrics in the transcript).
- Clips now carry an on-screen streamer credit under the title for the whole clip (`enhance.credit`, default
  `"{link}"`: the stream the moment was recorded from, per its session's `source.json` url, e.g. `twitch.tv/supertf`
  or `youtube.com/@IShowSpeed`; `{channel}` = bare name; `""` turns it off). A file outside `live/<session>/moments/`
  gets no credit line (no guessing), so re-pulls go into the session folder.
- Re-pulling a deleted moment: `scripts/repull_moment.py <project> [--before S --after S] [--dry-run]` finds the
  VOD that covers the recording and downloads the section into the session's `moments/` folder (so the channel is
  known). Then `process --input <file> --top 0 --set paths.data_dir=yt_data --set captions.enabled=true`, `review
  --clip <id> --start --end --cut A-B --title "..." --accept <id>`, `export --clips <id>` (same `--set`s).
  Without `--set paths.data_dir=yt_data` projects land in `data/`. Captions are off by default: pass
  `captions.enabled=true` for Shorts.

## Next
1. Owner: send the permission requests (`docs/permissions/requests.md`), record answers in `registry.yaml`.
2. Week-49 top 5 stays HELD: no upload, not even unlisted, until the owner says so. v2 (ChatGPT's order:
   1 Dashie, 2 xQc, 3 Speed, 4 Hasan, 5 Crayator) is in `yt_data/formats/top5_2026w49_v2/`; v1 in
   `top5_2026w49/`. Music still needs a listen (a beat-strength script could not tell known music from none);
   v2's thumbnail frame is dark.
3. Owner review of `yt_data/formats/top5_2026w49/episode.mp4`; listen for licensed music; then upload unlisted
   and read YouTube's copyright check.
4. Review the 64 backlog clips the server is editing now, plus the untriaged 11-29 night moments (lead: Hasan
   alien abduction, `hasanabi_20261129_210429` m005+m006). See `yt_data/releases/2026-11-29/TRIAGE.md`.
5. Instagram for the Nov 29 - Dec 6 Shorts is not done (web cannot schedule). Lacy plane needs a VOD re-pull.
6. Merge the formats worktree's commits into the main line (branch `claude/formats-owner-rules`).
## Repo notes
- Untracked run artefacts (acceptance/long/yt run logs, acc_data*, long_data*, 17 GB yt_data/) are deliberately
  not committed.
