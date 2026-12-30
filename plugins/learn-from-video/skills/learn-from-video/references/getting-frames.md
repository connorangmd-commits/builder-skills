# Getting pictures and words

Check which tools are installed before suggesting one, and ask before installing. Work in a new empty folder outside the project, so
that nothing is committed by accident. Delete the video afterwards unless the person wants it.

## With a file and FFmpeg
[FFmpeg](https://ffmpeg.org/) reads nearly every format. Replace `in.mp4`, and make the `frames` folder first.

One still every two seconds. Still number n is about 2 x (n - 1) seconds in:
```
ffmpeg -i in.mp4 -vf "fps=1/2" -q:v 3 frames/%04d.jpg
```

One still at each change of scene. Lower 0.3 to catch more:
```
ffmpeg -i in.mp4 -vf "select='gt(scene,0.3)'" -fps_mode vfr -q:v 3 frames/scene-%04d.jpg
```
Versions before 5.1 need `-vsync vfr` in place of `-fps_mode vfr`.

Sixteen stills on one sheet, which is quicker to look through:
```
ffmpeg -i in.mp4 -vf "fps=1/2,scale=480:-2,tile=4x4" frames/sheet-%02d.jpg
```

One sharp still at an exact moment:
```
ffmpeg -ss 00:00:19.5 -i in.mp4 -frames:v 1 -q:v 2 frames/list.jpg
```

Sound only, ready for a transcript:
```
ffmpeg -i in.mp4 -vn -ac 1 -ar 16000 audio.wav
```

## Words from the sound
[Whisper](https://github.com/openai/whisper) runs on your own computer, so nothing is sent away. `small` suits an ordinary computer and `turbo` is
more accurate if there is room for it.
```
whisper audio.wav --model small --output_format srt
```
Give it the names it will meet to improve the spelling: `--initial_prompt "Playwright, Vercel, row-level security"`.

It can make up words during silence or music. Drop lines that match nothing on the screen.

## A ready-made skill, for large batches only
The steps above are enough for a few videos. Consider this only when there are too many to do that way, and ask before installing.

[claude-video](https://github.com/bradautomates/claude-video) (MIT) does the fetching, stills and transcript for Claude Code. Read its
current instructions first. Choose captions only or its local transcript: its other choices send sound or video to outside companies. Never
give it browser cookies.

## Without any tools
- Play it in a browser the agent can see. Pause, take a picture, move on two seconds, repeat. Slow, but enough for a one-minute reel.
- Take close pictures of small text, not the whole page.
- If the page asks for a sign-in, stop and ask the person for the file, screenshots or a pasted caption.
- A browser gives no sound to an agent. Without captions, say in the notes that the speech was not heard.

## Many videos at once
Take a contact sheet and the caption for each first, sort them by subject, drop duplicates, and only then look closely at those that add something.
Looking at pictures uses a lot of an agent's allowance: tell the person if a large batch will.
