# verify-shorts-first-frame-readability

**Version:** v0.1.0 · **Last updated:** 2026-12-03

A small skill for anyone who reviews rendered vertical short videos: **verify the first frame reads cleanly and the hook lands inside the first three seconds — before you accept the render.**

## Use when

- Before you accept a rendered Shorts, Reel, or TikTok-style vertical video.
- When a general review reports zero problems and the opening was never named as a check.
- When the opening card was rebuilt, resized, or re-timed and needs a fresh check.

## The problem

A general review can report zero hits while the opening is broken: the first frame text is cut off at an edge, the contrast is too low to read at phone size, or the first three seconds contain no hook at all. In real cases this happened twice in the same way — reviews reported zero Shorts hits, yet a separate check found the first frame unreadable. Astra v05 exposed the same blind spot in the review method itself: two review rounds never mentioned Shorts at all, so a render with no hook in its first three seconds was only caught when the opening was checked afterwards. A review that never names Shorts has not checked the first frame.

## The fix

Four habits, in order:

1. **Name Shorts as an explicit check.** Add it to the review checklist before the review starts, with the expected first frame text and hook written beside it.
2. **Extract and inspect the opening frames.** Pull the first frame and one frame per second through the first three seconds from the render, and read them at the size a viewer sees them — on a real device when one is available.
3. **Compare the opening against the script.** Check every word of the first frame against the script opening, and record the hook's exact wording and time.
4. **Accept or reject on the first frame.** A missing hook or an unreadable word is a failure even when the rest of the video passes; record the device, the reading, and the hook check with the decision.

## Example

A rendered Shorts video passes its general review, but the review checklist never named Shorts. A separate first-frame check extracts the frame at 0 seconds and finds the opening text cut off at the right edge, and the hook does not appear until after the third second. The render is rejected, the opening card is rebuilt to fit, and the new first frame reads cleanly with the hook inside the first three seconds.

## Install

Run the commands below from the root of the cloned repository.

**Claude Code** (personal skills, available in every project on this machine):

```sh
mkdir -p ~/.claude/skills/
cp -r verify-shorts-first-frame-readability ~/.claude/skills/
```

Claude Code watches this directory, so the skill is available without a restart. If this is the first time you created the top-level skills directory, run `/reload-skills` once.

**Codex** (where Codex's own installer puts skills):

```sh
mkdir -p ~/.codex/skills/
cp -r verify-shorts-first-frame-readability ~/.codex/skills/
```

OpenAI's docs also list `~/.agents/skills/` as the user skills folder for Codex; Codex reads the installer folder above too. Check that it loaded with `/skills` in a Codex session.

**Other tools:** copy the `verify-shorts-first-frame-readability` folder into your tool's skills directory — confirm the exact path in your tool's own documentation first. No skills directory path could be verified for Muse, so no path is given here.

## Contents

- `verify-shorts-first-frame-readability/SKILL.md` — the skill itself.

## Scope

- For: accepting rendered vertical short videos (Shorts, Reels, TikTok-style), especially when a general review did not name the opening as a check.
- Not for: reviewing the full video, the audio track, or the script itself — use a dedicated audio or script check for those.

## Origin

Distilled from repeated real misses: two renders passed general review with zero Shorts hits while a separate check found the first frame unreadable, and Astra v05 showed the same blind spot in the review method itself — two rounds ran without ever mentioning Shorts, leaving a hookless opening undiscovered until it was checked on its own. The method — name Shorts as a dimension, extract the opening frames, read them at viewer size, and accept only on the first frame — is the fix that caught those misses.

## Feedback

Issues and suggestions are welcome — open an issue on this repository.

## License

MIT — see the `LICENSE` file.
