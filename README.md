# supox

Subtitle timing repair tool: supox fixes SRT and WebVTT files that drift, overlap or flash past too quickly to read.

## Kinds of drift

If every line is late by the same amount, someone trimmed the opening of the video. If the error grows steadily, the subtitles were timed for a different frame rate. These need different corrections, and shifting a file that needs stretching only moves the problem to the other end.

## Usage

```sh
supox sync film.srt --anchor 00:02:10=00:02:12 --anchor 01:31:00=01:31:06
```

Give the true time for one line near the start and one near the end. supox solves for both offset and speed and applies them to every cue.

```
offset   +1.906 s
scale    1.00075
cues     1,204 adjusted
```

## Readability checks

```sh
supox lint film.srt
```

```
cue 88    31 characters per second, too fast
cue 140   overlaps cue 141 by 0.4 s
cue 502   three lines
cue 777   shown for 0.3 s
```

Limits default to 20 characters per second, two lines of 42 characters and a minimum of five sixths of a second. `--fix` extends short cues into free space and trims overlaps without moving any start time, since starts are what viewers notice against speech.

## Encodings

Old files often use a regional code page, which turns accented letters into question marks. supox guesses from byte patterns, reports the guess and writes UTF-8. Force it with `--from cp1250` when the guess is wrong.

## Install

```sh
luarocks make
```

## Options

| Option | Purpose |
|---|---|
| `--shift -2.5` | plain offset in seconds |
| `--fps 25:23.976` | convert between frame rates |
| `--to vtt` | change format |
| `--renumber` | repair cue numbering |

Styling tags are preserved where the target format supports them and dropped with a warning where it does not.

## Exit codes

0 clean, 1 lint findings, 2 the file could not be parsed.

## Limits

Anchors assume a constant speed difference. A video with scenes inserted or removed in the middle needs splitting at each cut, using `--from-time` and `--to-time` to correct sections separately. Translation quality, speaker labels and line breaks that respect grammar are matters for a person. The automatic line wrapping prefers to break after punctuation but cannot understand a sentence.

## Frame rate conversion

A film mastered at 24 frames and broadcast at 25 plays about four percent faster, so two hours of subtitles drift by nearly five minutes. The `--fps` switch applies the exact ratio, using the fractional rates that video files really have. Check a line near the end afterwards; if it is still off, the source was probably edited as well.

## Batch work

Point supox at a folder to lint a whole season at once. The summary ranks episodes by problem count, which helps decide where a human pass is most needed. Originals are kept with a `.bak` suffix whenever a file is rewritten.

Watch the first few minutes after any repair before sharing the file, ideally with the sound on and somebody else watching.
 Ten minutes spent looking beats publishing a second correction.
