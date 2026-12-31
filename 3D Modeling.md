
## Video watching skill (installed 2026-12-23)
- Skill: `Desktop\Swords And Magic\.claude\skills\watch` (claude-video 0.3.2, MIT, commit 03ceb42f). Needs a Claude restart to show in running sessions.
- Tools (winget, user scope): FFmpeg, yt-dlp, Deno, Python 3.12. Restart needed so they are on PATH.
- Tested: one short YouTube Short (captions and frames, OK); one short TikTok (frames OK, no captions).
- Off on purpose: Gemini/Google mode, Groq/OpenAI keys, WhisperX.
- Remove: delete the `watch` skill folder; uninstall with `winget uninstall` for yt-dlp, Gyan.FFmpeg, DenoLand.Deno.
