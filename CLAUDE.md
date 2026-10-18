# CLAUDE.md — Penguinsnowboard

## Project Overview

This is a **content repository** (plus one checker script). It contains **100 original bedtime stories** set in **Frostpeak Valley**, a snowy fictional world where penguins snowboard, polar bears ski, and winter creatures have gentle adventures. Each story is a playful winter allegory inspired by a Bible story, written for young children and formatted for ~5-minute animated videos.

The project also includes image prompts, video prompts, and a Goodnight Blessing for each story.

## Repository Structure

```
├── README.md                              # Full story index table (100 stories)
├── FROSTPEAK_100_BIBLE_BEDTIME_STORIES.md # Linked catalog of all 100 stories
├── CHARACTER_AND_STORY_GUIDE.md           # Character bios, world rules, tone guide
├── BEDTIME_FUN_RESEARCH_STYLE_GUIDE.md    # Style research and quality checklist
├── REPO_COMPARISON_NOTES.md               # Notes from cross-repo style comparison
├── INTERIM_CHECK_REPORT.md                # QA validation report (pre-rewrite)
├── FIVE_MINUTE_STORY_GUIDE.md             # The story format spec (video-ready)
├── CAMEO_ROSTER.md                        # Cameo + Snow Spotlight per story
├── check_five_minute.py                   # Format checker
└── stories/
    ├── story_NN_slug.md                   # Individual story files (100 total)
    ├── story_03_*.html                    # HTML-rendered versions (stories 3 & 4)
    ├── story_04_*.html
    ├── images/story_NN/                   # Generated illustrations (stories 3 & 4)
    └── videos/                            # Highlight video clips (stories 3 & 4)
```

## Key Characters (Core Crew)

Canonical designs, pronouns and voices are in `CHARACTER_AND_STORY_GUIDE.md` → "ANIMATION DESIGN LINES".

- **Piper Paddlefoot** (she) — Emperor Penguin, brave and impulsive, glittery blue board
- **Barnaby Beaksworth** (he) — Chinstrap Penguin, generous snack oracle, orange pizza-board
- **Willa Wobble** (she) — Little Blue Penguin, quiet courage, tiny purple board
- **Finnegan Flipsworth** (he) — Rockhopper Penguin, chaos trumpet, red board
- **Cleo Coldwater** (she) — Macaroni Penguin, artist, teal board
- **Bjorn Bigpaws** (he) — Polar Bear, regal accidental comedian, green skis
- **Nora Snowmane** (she), **Magnus Meltsworth** (he), **Aurora Frostholm** (she), **Teddy & Tilda Powderpuff** — polar bears
- **Herschel the Walrus**, **Captain Prism** (narwhal), **Whistlewick** (arctic fox), **Nibbles & Splash** (seals)

## Story File Format (five-minute animation format)

Every story is written for the local video pipeline (bedtime-video-pipeline) to render as a ~5-minute animated video,
the same format as the BobaBedtimeStories Japan arc. **`FIVE_MINUTE_STORY_GUIDE.md` is the spec.** In short:

1. Header — `# Story N: Title`, Main Character, Guest Characters, Bible Inspiration, Setting, Theme, Snow Spotlight, Cameo
2. Body — 36–48 beats (one paragraph = one animated clip, ≤ 18 words), 6–12 scenes split by `---`
3. Goodnight Blessing (≤ 40 words) · 3 AI Image Prompts · Animation Notes (Cast tokens, Scenes, Cameo shot, Budget)

Cameo and Snow Spotlight assignments: `CAMEO_ROSTER.md`.

## Check

```
python3 check_five_minute.py --fix stories/story_*.md   # must be 0 FAIL, est. 4:15–5:00
```

## Writing Conventions and Tone

- **Cozy first, meaningful second**; **funny always** (gentle, never mean); **high wonder, low fear**
- **Heart-first, never preachy** — the Bible story is the skeleton; Bible names are not spoken; the lesson is one line
- A laugh line in every scene; physical comedy tied to penguins, boards, bears and skis
- No humans, hands, readable text or negated actions in the body (they cost re-renders in the pipeline)
- Stories use the naming convention `story_NN_slug_with_underscores.md`

## Branch Info

The default branch is `claude/bedtime-stories-animals-4gKbx`.
