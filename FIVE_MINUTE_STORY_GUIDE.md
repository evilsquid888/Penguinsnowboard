# Five-Minute Animation Story Guide — Frostpeak Valley

Every Frostpeak story is written so the local video pipeline
([bedtime-video-pipeline](https://github.com/evilsquid888/bedtime-video-pipeline): Qwen-Image-2.1 stills → **LTX-2.5**
for scenery and action, **MiniMax H3** for talking shots, Kokoro narration) can turn it into a **five-minute** animated
bedtime video without abridging it first. This is the same format as the BobaBedtimeStories Japan and Hawaii arcs
(`FIVE_MINUTE_STORY_GUIDE.md` there); every rule comes from a measured result in the pipeline's LESSONS.md.

Check every story with `python3 check_five_minute.py --fix <story.md>`. It must pass (0 FAIL); fix as many warns as
you sensibly can. The format exemplar is BobaBedtimeStories `japan/stories/025-dai-daruma-and-the-wishing-eye.md`.

## The budget (measured, not guessed)

The video runs as long as the narration. 940 words = 7:00 at the production voice (Kokoro `jf_alpha,af_heart` 0.92), i.e. ~2.57 words a second, plus 0.8 s of silence per beat and a 2.5 s tail.

| | |
|---|---|
| **Beats** (paragraphs in the body) | **36–48**, each **≤ 18 words** (one clip of ~6–7 s) |
| **Scenes** (blocks separated by `---`) | **6–12**, at most 8 beats each |
| **Narrated words** (body + blessing) | about **600–680**; the checker computes the runtime |
| **Goodnight Blessing** | 3–4 soft lines, **≤ 40 words** |
| **Runtime** | words ÷ 2.57 + 0.8 × beats + 2.5 s → **4:15–5:00** |

Cut words, not events. A five-minute story has *more* happening than the old 2,000-word one, told in fewer words.

## File format

```
# Story 2: Willa and the Giant Snowball

**Main Character:** Willa Wobble
**Guest Characters:** Grumble, a towering grumpy snow creature; Bjorn Bigpaws; Aurora Frostholm
**Bible Inspiration:** David and Goliath (1 Samuel 17)
**Setting:** Glitter Gully, a sparkling ravine of frozen waterfalls, on a bright morning
**Theme:** Courage isn't measured in inches
**Snow Spotlight:** **powder** — fresh, fluffy, untouched snow
**Cameo:** Snorlax (Pokémon) — tumbles down the gully as a second giant snowball and falls asleep in the way

---

One beat per paragraph. One sentence, sometimes two. ≤ 18 words.

"One speaker per beat," said Willa, "and the tag says who."

---

A `---` line starts a new scene: a new place, or a new time of day in the same place.

---

## Goodnight Blessing
Three or four soft sleepy lines, ≤ 40 words, ending in Goodnight.

## AI Image Prompts
1. Key scene — ...
2. Character portrait — ...
3. Closing scene — ...

## Animation Notes
- **Cast:**
  - `WILLA` — Willa Wobble: (design line from CHARACTER_AND_STORY_GUIDE.md "Animation design lines"); voice: small, steady, brave.
  - `SNORLAX` — Snorlax: (design line from CAMEO_ROSTER.md); voice: a yawning rumble.
- **Scenes:**
  1. Glitter Gully on a bright morning: frozen waterfalls, rainbow prisms, a snowy ravine floor.
  2. ...
- **Cameo shot:** beats 18–22, scene 4; speaks: no
- **Budget:** (written by `check_five_minute.py --fix`)
```

Keep the **file name, story number, title, Bible inspiration and theme** of the existing story (README and
FROSTPEAK_100_BIBLE_BEDTIME_STORIES.md link to them). The old sections (Opening Wink, Snowy Giggle Check-In, Video
Prompts, revision-pass notes) are gone; the three image prompts and the Animation Notes replace them. Headers are not
narrated.

### The Snow Spotlight
The Frostpeak equivalent of the Japanese/Hawaiian spotlight: one snow, ice or snowboarding word per story (assigned in
CAMEO_ROSTER.md so none repeat). Bold with its meaning on first use in the body —
`**powder** — fresh, fluffy, untouched snow` (add a pronunciation in brackets only for an unusual word, e.g.
`**graupel** (GROW-pel)`) — and used once more plainly later.

### The Bible allegory
The Bible story is the skeleton, retold as a Frostpeak winter adventure, the way the original 2,000-word versions did.
**Bible names are not spoken in the narration** (the header carries the reference); its people become Frostpeak
animals. The lesson is shown by an action and said once, warmly, by one character. Never preachy. The Goodnight
Blessing may be gently faith-flavored (as the originals were) — soft, short, never a sermon.

### Frostpeak specifics
- Penguins have **flippers**, bears have **paws**: never "hands" or "fingers" (they draw humans).
- Boards and skis are part of the design: a penguin on a board **carves, slides, hops, ollies, belly-slides**;
  a bear on skis **glides, wobbles, snowplows, tumbles into powder** (a soft *poof*, never a crash).
- Canonical pronouns are in CHARACTER_AND_STORY_GUIDE.md and never change between stories.
- Big feelings show on the body: Piper's crest flares, Finnegan's yellow eyebrow-feathers boing, Bjorn's bent ear
  droops, Willa's four-times-wrapped scarf trails.

## What a beat is

A beat is **one picture with one movement in it**. The pipeline makes one clip per beat from one still, so write
each paragraph as something you could draw and then animate for six seconds:

- **One action** that shows a feeling: a bounce, a wobble, a gasp with both arms up, a slow sad droop, a sneeze of
  snow off a branch, a scarf swoosh, a splash. Physical comedy tied to the animal and its gear (a penguin belly-slides,
  a bear's skis cross into an X, a seal claps, a walrus's mustache freezes stiff, a board shoots out from under someone).
- **One speaker at most.** A talking beat is one character's line, with a tag (`said Willa`). H3 renders the speaker's
  voice and mouth for that beat; a second speaker in the same beat has to be faked. Split exchanges into beats.
  Narrator asides and the narrator's "said X" tag are fine.
- **Scenery beats** (no character) are fine for openings, reveals and the blessing: a lantern lane, a wave, a sky.
- Round characters **rock, bounce, wobble, hop, tip, lean**. Avoid "rolled" and "spun" for a character (the face
  slides off in the animator); a thing can roll.
- **Exits are held poses** ("waved from the gate"), not walks across the room.

## What costs re-renders (avoid in the body)

- **Text to read.** Signs, labels, menus, screens, letters, written wishes: the model letters them in, misspelled.
  Write "a plain wooden plaque", "a little drawing of a fox", "a paper with a doodled star". Never quote what a sign
  says. A written wish becomes a picture-wish; a recipe becomes a remembered song.
- **Humans.** "People", "children", "a hand", "the shopkeeper" get drawn as humans. The stall-keeper is a food
  character or a lantern; a crowd is "a lane full of lanterns and treat-folk"; a "hand" is a paw, an arm, a flipper.
  Use `kids`, `grandma`, `people` only when the story truly needs a person (rare).
- **Off-screen names.** Naming a character who is not in the shot slides an off-model copy in from the edge.
  Keep the cast to the main character + at most three guests, all present in the scene where they're named.
- **Negations in action.** "He did not fall" draws a fall. Say what happens.
- **A story reveal in the setting.** If the sea glows at beat 20, the first 19 beats describe a dark sea.
- **Sleep words by day.** "asleep / sleeping / bedtime / stars / moon / evening / dusk" switch the still to the
  night look. Use them only when it is night. Day naps are "dozing".

## Add more action and more interesting things

The old 2,000-word versions were mostly talk. Each five-minute cut needs, in order:

1. **Fun by beat 3.** A gag, a pratfall, a spectacle, a dare.
2. **A want** stated by beat 6 (the character wants something concrete and visible).
3. **A set-piece in the middle**: a chase, a climb, a race, a rescue, a thing that tips over and has to be caught,
   a contest, a storm, a lost item hunted through three places, a parade that goes wrong. It has **escalation**:
   try, fail funnier, try bigger, fail bigger, then the turn.
4. **Two "oh!" moments** the viewer can see: a reveal (the fog lifts and the whole valley is lanterns), a reversal
   (the shy one saves the bold one), a surprise guest, a trick that tricks the trickster.
5. **The turn** comes from the theme, shown by an action, then said in one line by one character.
6. **A cozy landing** of 3–5 beats that slows down: lights dim, friends lean together, a yawn, the last gag.
7. **A laugh line in every scene.** Silly, never mean.

Keep the heart of the original: its lesson, its best joke, its guest. Everything else can change.

## The cameo beat (every story but 76)

Every story has **one silly cameo set-piece**: a popular cartoon, anime, game or movie character crashes into Frostpeak
for **4–6 consecutive beats** and leaves. Who appears where, their copy-paste design lines and the rules are in
[CAMEO_ROSTER.md](CAMEO_ROSTER.md). The short version:

- The cameo is the surprise-guest "oh!" moment. It makes the hero's problem **bigger and funnier**; it never solves it
  and never says the lesson. It is usually the escalation of the middle set-piece.
- **Enter big, one gag, one line a beat at most, exit as a held pose.** Present in the frame in every beat that names it;
  nobody mentions it before it arrives or after it leaves (one reaction line is fine).
- Header line `**Cameo:** Name (franchise) — what happens` after the Spotlight line. A cast token with the roster's full
  design line and a three-word `voice:`. An Animation Notes line `- **Cameo shot:** beats N–M, scene K; speaks: yes/no`.
- Non-humans first. A human cameo (Mario, Luigi, Peach, Luffy, Naruto, Aang, Megumin, Miku, Kiki) is one declared cast human, in
  the iconic outfit. No readable text and no logos. Costumes stay on bodies. Giants are gentle. Silly, never scary.
- Stories from the Passion week (72–77) get a **quiet, gentle** cameo or none (76 has none; leave out the `**Cameo:**`
  line there).

## Voice and language

- Warm narrator, Roald-Dahl-meets-a-snowy-mountain. Playful, silly, cozy. Never preachy; the lesson is one line.
- **Spotlight term** appears bold with its meaning (pronunciation only if unusual) on first use, and again plainly later:
  `**powder** — fresh, fluffy, untouched snow`. One more snow word is welcome, same format, once.
- Dialogue short and in character (see `CHARACTER_AND_STORY_GUIDE.md`: catchphrase, voice, pronouns). Pronouns are
  canonical.
- The blessing is read by the narrator over a scenery shot. Soft, sleepy, 3–4 lines, ends with "Goodnight."

## Animation Notes

- **Cast:** every character who appears, as an ALL-CAPS token: `TOKEN` — Name: design in one line (shape, colors,
  the two details that identify them), then `voice:` three words for the H3 talking shots. Use the design lines
  from CHARACTER_AND_STORY_GUIDE.md and CAMEO_ROSTER.md word for word.
- **Scenes:** one numbered line per `---` block, in order: place, light, the props worth drawing. Night scenes say
  night. A reveal (glow, snow, lights coming on) belongs only to the scenes after it happens.
- **Budget:** leave the line in place; `check_five_minute.py --fix` fills it.
