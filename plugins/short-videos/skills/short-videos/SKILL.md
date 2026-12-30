---
name: short-videos
description: Plan and make a short video from a project, a topic or drawings - product demonstration, launch clip, explainer, social reel or simple cartoon - with a storyboard agreed first, captions, clear sound and a check of the finished file. Use it whenever someone says "make a video", "make a reel", "show off my app", "demo video", "launch video", "animate this", "make a cartoon" or "add captions", or asks for a script or storyboard.
license: MIT
---

# Short videos

Most weak videos were rendered before anyone agreed what they should say. Settle one message and a storyboard while changes are still free, then render.

## Limits

- **Voices and faces only with the person's consent.** No cloned voice, look-alike or invented quote of a real person.
- **Other people's videos teach pace, not content.** Note how long shots last and where the sound changes. Do not reuse their footage, music, script or characters.
- **Show the real product.** Record screens that exist. Use made-up names and figures, never a customer's, and check every frame for emails, keys, addresses and other tabs.
- **Music and pictures** need a licence that covers where the video will go. Keep a list of sources.
- **Label realistic AI footage** where the site asks for it, as [YouTube does](https://support.google.com/youtube/answer/14328491?hl=en).
- **Costs:** before using a paid or online tool, say what it costs and what would be uploaded, and ask.

## Step 1: Settle five things

Who it is for, the one thing they should remember, where it will be shown, how long, and what they should do next. Suggest answers and let the
person correct them. Where it is shown decides the shape: upright 1080 x 1920 for phone feeds, wide 1920 x 1080 for websites and talks.

## Step 2: Storyboard, then stop

| Time | On screen | Words on screen | Voice or sound |
|---|---|---|---|
| 0-2 s | The problem, already happening | "Counting stock by hand?" | Typing |
| 2-9 s | One real task, start to finish | One short label a step | Voice |
| 9-12 s | The result, held still | Name and address | Music ends |

- Open on the problem or the result. A logo first loses people.
- One idea a shot. Read each label aloud twice: if the shot ends first, it is too short or says too much.
- It should make sense with the sound off, as many people watch that way.

**Get a yes to the storyboard before rendering.** For a cartoon, agree one still of each character and place as well, and use them as the reference for every shot.

## Step 3: Make it

Use what the project already has. A browser test tool that records the screen, with FFmpeg for the cuts and Whisper for the captions, is enough for most videos.

| Need | Tool | Know first |
|---|---|---|
| Cut, join, resize, mix sound | [FFmpeg](https://ffmpeg.org/) | Runs on your own computer |
| Captions from speech | [Whisper](https://github.com/openai/whisper) | Runs on your own computer. Correct names and numbers by hand |

Only when those cannot make a shot the storyboard needs, choose **one** of these. Say why it is needed and ask first:

| Need | Tool | Limits |
|---|---|---|
| Moving text and graphics | [HyperFrames](https://github.com/heygen-com/hyperframes) | Usage reports are on: set `HYPERFRAMES_NO_TELEMETRY=1`. Render on your own computer, not in its cloud. Do not let it read the Claude sign-in (`--allow`) |
| Launch clip from a project | [brag](https://github.com/latent-spaces/brag) | Uses HyperFrames, so the same limits. Made-up data on screen. Check that what it shows is true |
| Hand-painted cartoon, shot by shot | [ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase) | **Code not reviewed for this skill.** Draw your own characters |
| One drawing that blinks and talks | [Mesh Avatar Studio](https://github.com/shinshin86/mesh-avatar-studio) | **Code not reviewed for this skill.** Only drawings you may use |
| Drawing split into layers | [See-through](https://github.com/shitagaki-lab/see-through) | **Code not reviewed for this skill.** Made for anime characters. Needs a strong graphics card |

These are other people's projects: read the current instructions and licence, and ask before installing. "Code not reviewed" is not a warning about the project: it means nobody has read its code for this skill, so read it before installing.

**One rough version first**, small and quick, to judge timing. Fix the storyboard, not the render. Then one shot at a time, so that a change does not mean starting again.

## Step 4: Check the finished file

Take a still every second and look at them, then:

- Every label is readable at phone size, and clear of the edges where apps put their buttons.
- Captions match the words, and names and figures are right.
- Nothing private appears in any still.
- Nothing flashes more than three times a second, which can cause seizures.
- Speech is louder than music, and loudness is even (FFmpeg's `loudnorm` filter).
- Length, shape and file size suit where it is going.
- Every claim is true of the product today.

An agent cannot judge by ear. Say so, and ask the person to listen once before it goes out.

## Report

The file, its length and shape, sources and licences, what was not checked, and one change worth making next. Do not publish it: that is the person's step.
