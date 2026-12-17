---
name: animation
description: Make an animated scene (hand-drawn 2D anime, cartoon, illustration, stylised 3D, claymation…) from one idea with Kling 4.5 on Clipoox — a start frame first, then a 3–45 s shot whose prompt is written like an animator would write it (timing, squash and stretch, smears, impact frames, camera). Also remakes the same scene in several styles or moods. Use when the user runs /clipoox-video:animation, or asks for an anime / cartoon / 2D / 3D-style animation, an "AI animation", a fight or sports scene in anime style, "Kling 4.5", "hoạt hình", "anime", "làm hoạt hình bằng AI", or "same scene in three styles". Needs the Clipoox connector (clipoox.com/mcp).
---

# One idea → an animated shot (Clipoox skill)

The user gives an idea ("an epic anime table-football fight", "a cat chef in claymation"). You do what a director and
a lead animator would do: pick the style, design the characters, plan the beats and the camera, make the opening
frame, get it approved, then render the shot with **Kling 4.5** on the user's Clipoox account and check it. The quality
comes from the prompt: write it in the words animators use, not in adjectives. Reply in the user's language
(Vietnamese or English); prompts sent to the models are always in English.

## Rules

1. **Every credit needs the user's yes.** Quote first (`dry_run`), show the price in credits, run only after the user
   agrees, with `max_credits` = the quoted price. If the call answers `needs_confirmation`, give the user the
   `confirm_url` (clipoox.com/xac-nhan/…), wait until they say they confirmed it there, then call `confirm_spend` with
   the `spend_request_id`. Never confirm for them and never raise `max_credits` on your own.
2. **Cheap before expensive.** Start frame (about 0.25 credit) → approved → a short draft video (480p) → only then
   the full length at 1080p. Do not render 45 s at 1080p as the first try.
3. **Original characters and worlds only.** No characters, logos or scenes from existing films, games, anime or
   brands, and no "in the style of <studio / artist>". Describe the look in craft words instead (line, colour, light,
   timing) — the vocabulary in [references/animation-vocabulary.md](references/animation-vocabulary.md).
4. **No text in the picture.** End every prompt with `no text, no subtitles, no logos, no watermark`. Titles and
   captions are added later on the Timeline, where they stay sharp and editable.
5. **Show the work, don't narrate it.** Put the start frame and the finished video in front of the user (link or
   canvas node); keep chat short.

## 0. Check the connection (free)

- Call `get_video_options` (optionally with `canvas_id`). Find the model `kling-4.5`: note its modes, durations
  (3–45 s), resolutions (480p / 1080p) and aspect ratios. If the Clipoox tools are missing, tell the user to add the
  connector `https://clipoox.com/mcp` (or install this plug-in) and sign in on clipoox.com.
- `get_account_summary` shows the balance; say it if a plan would not fit.
- The work lands on the user's canvas (canvas.clipoox.com). Use the `canvas_id` the user names, else the one edited
  last.

Price guide (the quote is the truth): Kling 4.5 ≈ **0.49 credit/s at 480p**, **1.83 credit/s at 1080p** (10 s ≈ 4.9 /
18.3 credits; 45 s ≈ 22 / 82 credits). A start frame costs about 0.25 credit.

## 1. Brief (ask only what is missing, in one message)

| Decide | Default if the user doesn't care |
|---|---|
| Idea, place, who is in it | from their sentence |
| Style | hand-drawn 2D anime |
| Mood / time of day | one strong light source, dramatic |
| Length | 8–10 s for a first shot (Kling 4.5 can do 3–45 s in one go) |
| Aspect ratio | 9:16 for Reels / TikTok, 16:9 for YouTube |
| Ending | a clear payoff beat (the goal, the hit, the reveal) |

## 2. Design the shot (free — write it, show it, let the user change it)

Write a short **shot plan** before any prompt:

- **Style block** — medium, line, fills, shading, texture, palette (3–6 named colours). See the vocabulary file.
- **Characters** — 1–3 at most, each with a fixed *descriptor* you reuse word-for-word in every prompt: age, build,
  hair, outfit colour, one signature detail ("a girl in a blue hoodie with a white star patch"). Fewer characters =
  steadier faces.
- **Setting and light** — one place, one key light ("night arcade, a single lamp over the table").
- **Camera** — lens and height ("fisheye from pitch level"), and one or two moves (push in, whip pan, orbit).
- **Beats with timecodes** — 3–6 beats for 10 s, about one per 6–8 s on long shots:
  `0–2 s anticipation: … · 2–4 s action: … · 4–5 s impact: … · 5–8 s follow-through: … · 8–10 s payoff: …`
- **Animation principles you want to see** — pick the ones that fit: anticipation, squash and stretch, smear frames,
  impact frames, speed lines, overshoot and settle, holds, animating on twos for snap.

Show the plan as a compact list. Change it until the user is happy.

## 3. The start frame (paid, tiny)

The opening frame fixes style, characters and layout, so Kling copies it instead of guessing.

- Prompt = style block + characters (descriptors) + setting/light + the composition of beat 1 + `no text, no logos`.
  Ask for a frame at the chosen aspect ratio.
- Call `generate_image_node` with `prompt`, `name` (e.g. "Start – foosball"), `aspect_ratio`, `canvas_id`,
  `dry_run: true` → show the price (a frame is about 0.25 credit) → after the user's yes, the same call with
  `max_credits`. Model: the default, or `nano-banana-3` for the cleanest line work. It returns `node_id` and `job_id`;
  poll `get_generation` until the image is done.
- Show the image. Fix what is wrong with an edit instead of starting over: `generate_image_node` with
  `references: [{ "canvas_node_id": "<the frame>" }]` and a short change prompt that names it (`@Start – foosball,
  make the lamp warmer`). **Do not render video until the user approves this frame.**

## 4. The video prompt

Order matters; keep it under ~1,500 characters:

```
STYLE: <style block — medium, line, fills, shading, texture>. Limited palette: <colours>.
SCENE: <setting and the one light>. CHARACTERS: <descriptor 1> vs <descriptor 2>.
CAMERA: <lens / height>, <moves>.
ACTION (timecoded): 0–2 s <anticipation>; 2–4 s <action>; 4–5 s <impact>; 5–8 s <follow-through>; 8–10 s <payoff>.
ANIMATION: <principles — e.g. the ball squashes and stretches, the rods spin into smear frames, a black-and-white
impact frame on every hit, speed lines, hold one beat on the impact, animated on twos>.
Keep the characters, outfits and palette exactly as in the opening frame. No text, no subtitles, no logos, no watermark.
```

Worked example (an original scene):

> STYLE: hand-drawn 2D anime, thin wobbly uneven ink outlines, flat colour fills, no gradients, no 3D, hatching for
> shadows, paper grain. Limited palette: bottle-green felt, cream-white pitch lines, chrome-grey rods, worn dark wood.
> SCENE: a night arcade, one lamp over a table-football table. CHARACTERS: a girl in a blue hoodie with a white star
> patch vs a boy in a red jacket. CAMERA: fisheye shots from pitch level, a fast push-in on each shot at goal.
> ACTION: 0–2 s both grip the handles, hold; 2–5 s a rally, the ball zig-zags; 5–6 s the girl winds up (anticipation)
> and fires; 6–7 s impact; 7–10 s the ball slams into the goal, the boy freezes. ANIMATION: the ball squashes and
> stretches, the rods spin into smear frames, a black-and-white impact frame on every hit, speed lines, overshoot and
> settle on the goal. Keep characters and palette as in the opening frame. No text, no subtitles, no logos.

## 5. Render (paid — quote, yes, run)

1. **Draft:** `generate_video_node` with `mode: "image_to_video"`, `model: "kling-4.5"`,
   `references: [{ "canvas_node_id": "<the start frame node>" }]`, `prompt`, `duration` (the planned length),
   `resolution: "480p"`, `aspect_ratio`, `canvas_id`, `dry_run: true` → tell the user the credits → on their yes, the
   same call with `max_credits` (handle `needs_confirmation` as in rule 1).
   - First and last frame both designed? Use `mode: "first_last"` with the two image nodes in that order.
2. Renders take a few minutes; poll `get_generation` with the `jobId` about every 30–60 s (the node also fills in by
   itself on the open canvas).
3. **Check it before you say it's done.** Download the result and look at frames across the whole shot (1–2 per
   second), not just the first:
   ```bash
   mkdir -p anim/checks && curl -sL "<video url>" -o anim/draft.mp4
   ffmpeg -v error -y -i anim/draft.mp4 -vf "fps=2,scale=320:-2,tile=6x4" -frames:v 1 anim/checks/sheet.jpg
   ```
   Read the sheet. Look for: style drifting to 3D or gradients, faces or hands melting, extra limbs, characters
   swapping outfits, text-like scribbles, the beat order wrong, a dead stretch with no motion.
4. Tell the user what works and what doesn't. Fix by changing **one thing** at a time (see "When it goes wrong").
5. **Final:** when the draft is right, the same call at `resolution: "1080p"` (quote again — it costs about 4× more).

## 6. Same scene, several styles or moods

When the user asks for variations ("three different moods and styles"):

1. Propose the set first, e.g. *hand-drawn 2D · storybook illustration · stylised 3D* or *night · golden hour ·
   rain*. Keep the characters, beats and camera; change only the style block (and light / palette for moods).
2. For each style, a new start frame: `generate_image_node` with `references: [{ "canvas_node_id": "<the approved
   frame>" }]` and a prompt that keeps its layout and swaps the style block (`@Start – foosball, same layout and
   characters, redrawn as <new style block>`) — or a fresh frame from the new style block.
3. Quote **all** renders, show the total, and run each only with the user's yes (one confirmation can cover at most
   1,000 credits; split bigger batches).
4. Same check as step 5 for every result. Present them side by side (names: "Style 1 – 2D", "Style 2 – illustration"…).

## 7. Finish on the Timeline (free)

If the user wants a finished video (several shots, titles, sound):
- `create_timeline` (or `list_timelines` → `get_timeline`), then `add_media` with each video URL.
- Trim the start/end of each shot, order the beats, add titles with `search_motion` → `addMotion`.
- Sound: the free SFX library first — `search_motion` with `kind: "sfx"` (whoosh, hit, crowd, riser) → `addSfx`;
  pair a riser into each big hit, then a beat of silence. Paid AI music only if the user asks.
- `preview_timeline` with `real: true` to see frames as exported (free); `export_video` when the user is happy.
  (Exporting follows the user's plan limits; say so if it may cost.)

## When it goes wrong

| Problem | Fix (one at a time) |
|---|---|
| Looks 3D / glossy / gradients | Strengthen the style block: `flat colour fills, no gradients, no 3D, no CGI shading`; check the start frame is flat |
| Faces or hands melt in fast action | Fewer characters; slower beat; move the camera less; more frames on the anticipation |
| Characters change clothes / colours | Repeat the descriptors word for word; `keep characters and outfits exactly as in the opening frame` |
| Scribbles that look like text | `no text, no letters, no signs` and remove posters/screens from the start frame |
| Motion is floaty, no punch | Add anticipation and a hold before the hit, `impact frame`, `smear frames`, `animated on twos` |
| Beats happen in the wrong order or too early | Timecodes on every beat; one action per beat; lengthen the shot |
| Long shot (20–45 s) loses the plot | Fewer, longer beats; or render 2–3 shorter shots from the same start frame and cut them on the Timeline |

## Hand-off checklist
- [ ] Shot plan approved; start frame approved before any video
- [ ] Every paid call quoted and confirmed by the user (credits said in chat)
- [ ] Draft at 480p checked frame by frame before the 1080p final
- [ ] Original characters, no text or logos in the picture
- [ ] Results shown on the canvas / as links; what was spent in total
