# Cameo Roster — the silly moment in every Frostpeak story

Every five-minute Frostpeak story carries **one cameo set-piece**: a popular cartoon, anime, game or movie character
crashes into Frostpeak Valley for 4–6 beats, is gloriously silly, and leaves. It is the "oh!" surprise-guest moment the
[FIVE_MINUTE_STORY_GUIDE.md](FIVE_MINUTE_STORY_GUIDE.md) asks for, never the solution and never the lesson. Same system
as the BobaBedtimeStories Japan arc (design lines shared with its roster where the same character appears).

This file also assigns each story's **Snow Spotlight** word, so none repeat. Change an assignment here first, then in
the story.

## Rules (from the pipeline's LESSONS.md)

1. **One cameo set-piece per story, one scene, plus an optional walk-on.** The main cameo takes 4–6 consecutive beats, usually in the middle set-piece or as the escalation
   that goes wrong. Enter big (crash, land, surface, pop out of a portal), one gag, one line at most per beat, exit as
   a **held pose** (waves from the rooftops, sinks back under, sits down and naps). Never a walk across the room.
2. **Present when named.** The cameo is in the shot in every beat that names it. Nobody refers to it before it arrives
   or after it leaves, except the hero's one-line reaction. Named-but-absent characters get drawn in from the frame edge.
3. **Design line in the cast.** Copy the design below into `- **Cast:**` as a token. Names that are also words carry
   their species ("Kirby, a round pink puffball"; "Toad, a small mushroom-capped person"). The still model reads names
   literally, so the design does the work, not the name.
4. **Prefer non-humans.** Mechs, kaiju, spirits, slimes, Pokémon and Mario creatures draw clean. A human cameo
   (Mario, Luigi, Peach, Luffy, Naruto, Aang, Megumin, Miku, Kiki) is allowed as a declared cast human and is drawn anime; keep them to one
   per story, in their iconic outfit, and never add a second unnamed person around them.
5. **No text.** No headbands with symbols described as "a symbol", no item boxes "with a question mark", no logos or lettering. "A plain metal headband plate", "a glowing rainbow cube", "a plain white hatchback with a black hood".
6. **Costumes stay on.** Never animate a hat, cape, helmet or crown leaving a body (the model invents a wearer). Lift,
   tip, hover right above.
7. **Giants are gentle.** Godzilla sneezes, Gundams kneel and apologize, Totoro's roar only makes wind. Nothing is
   stomped, nothing is scared. The cameo may make the hero's problem *funnier and bigger*; the hero still solves it.
8. **Header and notes.** The story header gets `**Cameo:** Name (franchise) — one line of what happens` after the
   Spotlight line. Animation Notes get `- **Cameo shot:** beats N–M, scene K; speaks: yes/no`. `check_five_minute.py`
   checks both.
9. **Both modes.** A cameo line is one speaker in its beat with a tag (`boomed the Gundam`) so MiniMax H3 can voice it in
   animated mode and the narrator reads it in narrated mode. Give the cast token a `voice:` of three words.

10. **The Passion stories (72–77) stay gentle.** Their cameos are quiet (a loafing cat, sitting tree spirits, a soft-landing moth); 76 has no cameo.

## Assignments

| # | Story | Cameo | Gag seed | Snow Spotlight |
|---|---|---|---|---|
| 1 | The Great Slush Flood | Lapras (Pokémon) | surfaces offering rides, takes on too many passengers, and sinks to her chin, giggling | **slush** |
| 2 | Willa and the Giant Snowball | Snorlax (Pokémon) | tumbles down the gully as a second giant snowball and falls asleep in the way | **powder** |
| 3 | The Penguin Left on the Slope | Sonic (Sonic the Hedgehog) | zooms past the stranded penguin twice — too fast to stop — and leaves a snow spiral | **whiteout** |
| 4 | Finnegan Goes the Wrong Way | Wailord (Pokémon) | surfaces like a hill, blows a snow spout that launches Finnegan the wrong way again | **switch** |
| 5 | The First Morning on Frostpeak | Kirby (Kirby) | inhales the first fresh snowflakes, puffs up round as a snowball, and floats off | **first tracks** |
| 6 | Piper and the Parting Snow | Godzilla | rises behind the snow walls and sneezes, raining down a soft flurry | **groomer** |
| 7 | Cleo and the Frozen Lions | Po (Kung Fu Panda) | tries kung fu to calm the ice-lions and ends up in the cuddle pile | **icefall** |
| 8 | One Fish, Five Thousand Mouths | Pac-Man | chomps along the line of fish snacks waka-waka, and the basket is still full | **après** |
| 9 | The Little Lost Boarder | Shaun the Sheep | herds the search party in a confident circle back to where they started | **snowdrift** |
| 10 | The Tower of Snow | the Minions (Despicable Me) | join the builders, babble in banana-language, and stack the tower crooked | **kicker** |
| 11 | The Night the Wind Stopped | Totoro (My Neighbor Totoro) | roars a friendly roar that only makes the gale bigger, then holds up a leaf umbrella | **gale** |
| 12 | The Boarder Who Came Home | Stitch (Lilo & Stitch) | crashes the far-off fun lodge, wrecks the snack table, and shouts about ohana | **lodge** |
| 13 | Barnaby and the Seventy-Times Sled | Mario (Mario Kart) | bumps Barnaby's sled kart-style three times, apologizing every time | **bail** |
| 14 | Piper on the Moonlit Ice | Sailor Moon | twirls onto the ice with a moon pose, slips, and slides away on her back | **glide** |
| 15 | Willa and the Midnight Lamps | Litwick (Pokémon) | a row of little candle Pokémon lights up — and gets sleepy, flickering out | **headlamp** |
| 16 | The Hidden Fish Treasure | Scrat (Ice Age) | chases his acorn, cracks the treasure block loose, and sends it sliding downhill | **blue ice** |
| 17 | The Tiny Seed on Ice | Pikmin (Pikmin) | a trail of tiny plant-people pop up and carry the seed off the wrong way | **snowmelt** |
| 18 | Magnus and the Second Mile | a Pui Pui Molcar | offers a tow, gets stuck in the deep powder, and needs towing too | **tow rope** |
| 19 | Cleo and the Lost Coin Bell | Gudetama (Sanrio) | lies lazily on a glinting spot that turns out to be only an ice crystal | **ice crystal** |
| 20 | The House on the Ice Rock | the Gundam (Mobile Suit Gundam) | helps build on the slush, the hut sinks, and the Gundam kneels to apologize | **bedrock** |
| 21 | The Rainbow Over Rink Ridge | Nyan Cat | zooms across the sky trailing a wrong-way rainbow, then loops away | **sun dog** |
| 22 | Abby and the Star-Count Camp | Lumas (Super Mario Galaxy) | star-creatures keep floating down to be counted twice | **aurora** |
| 23 | The Laughing Tent in Snowfield | Togepi (Pokémon) | a baby in an eggshell wobbles into the tent and starts everyone giggling | **snow angel** |
| 24 | Jacob's Icy Ladder Dream | Shenron (Dragon Ball) | coils up into the sky like a second ladder and offers one wish, very slowly | **summit** |
| 25 | The Scarf Trade on Twin Run | Luigi (Mario) | looks for his brother on the wrong twin run and hugs the wrong twin | **twin-tip** |
| 26 | Joey's Many-Colored Mittens | Yoshi (Mario) | licks up the colored mittens one by one and lays them back as eggs | **goggles** |
| 27 | The Grain-Barn Blizzard Plan | Hamtaro | stuffs the whole stash into his cheeks and has to puff it back out | **drift fence** |
| 28 | The Basket on the River Ice | Ponyo | rides a wave of fish under the ice and bumps the basket faster downstream | **ice floe** |
| 29 | The Burning Berry Bush | Charmander (Pokémon) | hides behind the glowing bush to warm its tail and makes the glow bigger | **alpenglow** |
| 30 | Frogs on the Halfpipe | Keroppi (Sanrio) | a crowd of little frogs hops onto the halfpipe and rides it like a slide | **halfpipe** |
| 31 | Manna Flakes at Dawn | Cinnamoroll (Sanrio) | flies in flapping his ears and blows the flakes into a swirl | **flurry** |
| 32 | Ten Snowy Signposts | Navi (Zelda) | darts around shouting "Hey! Listen!" and points everyone the wrong way | **trailhead** |
| 33 | The Golden Snow-Calf Oops | Ditto (Pokémon) | melts into a wobbly copy of the golden snow-calf and moos wrong | **rime** |
| 34 | Rahab's Scarlet Ski Rope | Luffy (One Piece) | stretches his arms down the wall like a second rope and gets tangled | **belay** |
| 35 | The Trumpets of Jericho Jump | Ultraman | lands for a heroic pose, his chest light blinks, and he hops away too early | **big air** |
| 36 | Gideon's Tiny Team Tumble | the Soot Sprites (Spirited Away) | a crowd of tiny soot sprites joins the tiny team and makes it even tinier | **tuck** |
| 37 | Deborah's Drumline Downhill | Donkey Kong | pounds his chest in time with the drums and makes the slope wobble | **slalom** |
| 38 | Ruth and the Barley Blizzard | a Korok (Zelda) | hides in the barley sheaves and giggles "You found me!" again and again | **sleet** |
| 39 | Hannah's Quiet Rink Prayer | Rilakkuma (San-X) | lies down in the middle of the rink and yawns, very, very quietly | **snowfall** |
| 40 | The Little Lantern King | Toad (Mario) | rushes in sure the king is in another castle and checks every igloo | **beacon** |
| 41 | The Harp on Ice | Jigglypuff (Pokémon) | sings a lullaby that puts everyone but the grumpy bear to sleep, then puffs up | **frost flowers** |
| 42 | Ravens and the Snack Drop | Dragonite (Pokémon) | delivers a whole bag of the wrong snacks and waves happily | **cache** |
| 43 | The Fire on Frost Mountain | Bowser (Mario) | blows a big burst of fire that only toasts one marshmallow | **bonfire** |
| 44 | The Whisper in the Snow Cave | Megumin (KonoSuba) | shouts the loudest explosion spell, makes a puff of glitter, and flops over exhausted | **hoarfrost** |
| 45 | Naaman's Seven Splashes | Magikarp (Pokémon) | splashes uselessly beside the hero, splash after splash | **polar plunge** |
| 46 | The Axe That Floated | Squirtle (Pokémon) | dives for the axe in sunglasses and pops up holding a boot | **auger** |
| 47 | Esther's Brave Banquet | Princess Peach (Mario) | arrives early to the banquet and gives a long royal wave | **toboggan** |
| 48 | Job and the Long Snow Night | No-Face (Spirited Away) | drifts in silently and keeps offering gold nuggets nobody needs | **polar night** |
| 49 | The Psalm-Song Lift | Hatsune Miku | sings on the chairlift so loudly it stops between towers | **gondola** |
| 50 | King Sol's Wisdom Race | Lightning McQueen (Cars) | roars up for the race, spins his snow tires, and goes nowhere | **fall line** |
| 51 | The Snow Queen of Sheba | Hello Kitty (Sanrio) | arrives with a bigger royal parade and waves without saying a word | **parka** |
| 52 | The Writing on the Ice Wall | Smeargle (Pokémon) | paints doodles all over the glowing ice wall, making the mystery messier | **glaze ice** |
| 53 | Shadrach's Snowproof Suits | Calcifer (Howl's Moving Castle) | blazes up grumpily in the giant hearth and complains about the snow | **base layer** |
| 54 | The Valley of Dancing Bones | Jack Skellington (The Nightmare Before Christmas) | dances among the bones and gets his own legs mixed up | **snow devil** |
| 55 | The Census Sled Journey | the Catbus (My Neighbor Totoro) | offers a lift, gets full of passengers, and purrs off to the wrong village | **dogsled** |
| 56 | The Stable by the Ski Lodge | Snoopy (Peanuts) | naps on the stable roof and does a quiet happy dance | **igloo** |
| 57 | Shepherds on the Night Shift | Clefairy (Pokémon) | a circle of Clefairy dance under the stars and the sheep join in | **snowcat** |
| 58 | The Stargazer Snow Kings | Astro Boy | flies up to look at the star close and comes back dazzled and dizzy | **north star** |
| 59 | The Voice by Frozen River | Winnie the Pooh | gets his paw stuck in the river-honey pot and eats the whole snack | **meltwater** |
| 60 | Forty Days on Windy Peak | Team Rocket (Pokémon) | float in by balloon offering a shortcut, then blast off again | **ridge** |
| 61 | The Net Full of Silverfish | SpongeBob and Patrick | go jellyfishing through the ice hole and net a boot | **ice fishing** |
| 62 | The Picnic on Powder Hill | Yogi Bear | sneaks toward the picnic baskets with a big grin | **cocoa** |
| 63 | The Rooftop Sled Rescue | Baymax (Big Hero 6) | offers to help and gets stuck in the doorway, squishing | **snow shovel** |
| 64 | Matty's Tax-Booth Turnaround | Tom Nook (Animal Crossing) | opens his own booth next door and offers everyone a loan | **lift ticket** |
| 65 | Martha, Mia, and the Cocoa Kettle | Remy (Ratatouille) | pops out of the kettle with a tiny chef's hat, adding way too many spices | **fireside** |
| 66 | Treasure Under the Halfpipe | Diglett (Pokémon) | pops up in the wrong hole every time the dig party tries | **snow pit** |
| 67 | The Pearl of Great Powder | Dory (Finding Nemo) | swims under the ice and forgets where the pearl was, cheerfully | **graupel** |
| 68 | The Unforgiving Skate Captain | the Ice King (Adventure Time) | declares himself the real skate captain and freezes his own feet to the rink | **crossover** |
| 69 | Workers at Sunset Slope | WALL-E | stacks snow cubes faster than everyone and lines them up crooked | **last chair** |
| 70 | The Little Donkey Snow Parade | Donkey (Shrek) | prances in asking "Are we there yet?" and tries to lead the parade | **snowshoe** |
| 71 | The Widow's Two Snowflakes | Pompompurin (Sanrio) | waddles up with a giant donation and trips into it | **snowflake** |
| 72 | Last Supper Soup Night | Pusheen | loafs quietly on the bench and purrs through the meal | **thermos** |
| 73 | The Towel and Skate Boots | Popplio (Pokémon) | blows a water balloon that splashes everyone's boots | **edge** |
| 74 | Garden of Snowflakes | kodama (Princess Mononoke) | a row of tiny tree spirits sit quietly and click their heads | **snowfield** |
| 75 | Rooster at the Rink Gate | Heihei (Moana) | crows at completely the wrong times and pecks the gate | **ice skate** |
| 76 | The Cross on Calvary Hill | (no cameo) | — | **evergreen** |
| 77 | Sunrise at the Empty Igloo | Mothra | lands softly at sunrise and fans warm air with her wings | **thaw** |
| 78 | Breakfast by Frozen Shore | Gyarados (Pokémon) | bursts up roaring to help with the fishing and splashes the whole breakfast | **shore ice** |
| 79 | The Great Snowy Send-Off | Buzz Lightyear (Toy Story) | announces he'll fly them all there, and falls with style | **send it** |
| 80 | Wind at the Winter Festival | Aang (Avatar: The Last Airbender) | zooms in on an air ball and blows every festival lantern sideways | **chinook** |
| 81 | Peter's Picnic Blanket Surprise | Shrek | plops onto the picnic blanket and everybody scoots away — then back | **snowbank** |
| 82 | Jailhouse Jingle on Ice | Alvin and the Chipmunks | join the jail song so high and fast the icicles ring | **sleigh bells** |
| 83 | Shipwreck Snowdrift Rescue | Pingu | rows by in a tiny boat honking "Noot noot!" and rows the wrong way | **pack ice** |
| 84 | Armor on Ice | Alphonse Elric (Fullmetal Alchemist) | shows off his armor and a kitten pops out of the chest plate | **helmet** |
| 85 | Fruit of the Snow Spirit | Bulbasaur (Pokémon) | grows the berries too fast with its bulb and buries everyone in fruit | **winter berries** |
| 86 | Love on the Chairlift | Pikachu (Pokémon) | rides the chairlift, gets excited, and sparks the lift to a stop | **chairlift** |
| 87 | Run to Win the Wreath | the Road Runner (Looney Tunes) | blurs past every racer going "Meep meep" and stops to wave | **sprint** |
| 88 | Joy Letter from the Snow Cell | Kiki (Kiki's Delivery Service) | swoops in on her broom with Jiji and delivers the letter to the wrong igloo | **snow globe** |
| 89 | The New Coat Self | Eevee (Pokémon) | tries on new coats one after another, fluffing and changing color | **fresh coat** |
| 90 | Cloud of Snowy Witnesses | All Might (My Hero Academia) | bursts into the grandstand shouting "I AM HERE!" and cheers too loud | **podium** |
| 91 | Taming the Tiny Tongue | Doraemon | pulls the wrong gadget from his pouch and everyone's words come out as bubbles | **snow crust** |
| 92 | Faith and the Ice Bridge | a Shinkalion | zooms up to cross the ice bridge first, unfolds into a robot, and tiptoes | **snow bridge** |
| 93 | Fiery Dart Snowballs | Naruto | makes ten shadow clones for the snowball fight and all of them get hit | **snowball** |
| 94 | The Good Shepherd Ski Whistle | Bluey | bounds in to herd the lost lambs and starts a game of keepy-uppy instead | **ski patrol** |
| 95 | Wedding Feast on White Mountain | Grogu (The Mandalorian) | floats over in his pod and eats the wedding cookies one by one | **ice palace** |
| 96 | Oil for the Snow Lamps | the Genie (Aladdin) | bursts out of a lamp when it is rubbed and turns every lamp into a disco light | **lantern** |
| 97 | Zacchaeus and the Tree Lift | Groot (Guardians of the Galaxy) | grows taller as the hero climbs and lifts him even higher by mistake | **tree line** |
| 98 | Friend at Midnight Cocoa | Puss in Boots | turns on the huge pleading eyes at the cocoa door too, and nobody can resist | **hearth** |
| 99 | The New Sky Snow Carnival | Mew (Pokémon) | floats in a pink bubble and blows bubble rides for everyone | **diamond dust** |
| 100 | River of Life Ice Rink | Olaf (Frozen) | skates in shouting about warm hugs and falls into three pieces, still smiling | **glacier** |

Spotlight meanings (copy into the header as `**Snow Spotlight:** **term** — meaning`):

- 1: **slush** — half-melted, splashy snow
- 2: **powder** — fresh, fluffy, untouched snow
- 3: **whiteout** — snow so thick everything turns white
- 4: **switch** — riding with your other foot forward
- 5: **first tracks** — the first marks in new snow
- 6: **groomer** — a smooth, freshly flattened run
- 7: **icefall** — a frozen waterfall of ice blocks
- 8: **après** (ah-PRAY) — cozy snacks after a day on the snow
- 9: **snowdrift** — a pile of snow heaped up by the wind
- 10: **kicker** — a snow ramp for jumping
- 11: **gale** — a very strong wind
- 12: **lodge** — a warm wooden house on the mountain
- 13: **bail** — a fall on the snow
- 14: **glide** — moving smoothly over ice
- 15: **headlamp** — a light you wear on your head
- 16: **blue ice** — old, hard ice that glows blue
- 17: **snowmelt** — water from melting snow
- 18: **tow rope** — a rope that pulls you up the hill
- 19: **ice crystal** — a tiny sparkling piece of frozen water
- 20: **bedrock** — the solid rock deep under everything
- 21: **sun dog** — a little rainbow glow beside the sun
- 22: **aurora** — glowing ribbons of light in the night sky
- 23: **snow angel** — the shape you make flapping in the snow
- 24: **summit** — the very top of a mountain
- 25: **twin-tip** — a board or ski curved up at both ends
- 26: **goggles** — snow glasses that keep out the glare
- 27: **drift fence** — a fence that catches blowing snow
- 28: **ice floe** — a flat floating piece of ice
- 29: **alpenglow** — the pink glow on snowy peaks at sunrise
- 30: **halfpipe** — a U-shaped snow ramp
- 31: **flurry** — a light, swirly snowfall
- 32: **trailhead** — the place where a trail begins
- 33: **rime** — feathery frost that grows on cold things
- 34: **belay** — holding a rope safe for a climber
- 35: **big air** — a high jump off a ramp
- 36: **tuck** — crouching small to go faster
- 37: **slalom** — weaving between flags
- 38: **sleet** — icy rain mixed with snow
- 39: **snowfall** — snow coming down from the sky
- 40: **beacon** — a light that helps others find the way
- 41: **frost flowers** — tiny ice crystals shaped like flowers
- 42: **cache** — a hidden stash of supplies
- 43: **bonfire** — a big outdoor fire
- 44: **hoarfrost** — fuzzy white frost on everything
- 45: **polar plunge** — a quick jump into icy water
- 46: **auger** — a corkscrew drill for making ice holes
- 47: **toboggan** — a long flat sled
- 48: **polar night** — when the sun stays away for a long time
- 49: **gondola** — a little cable car up the mountain
- 50: **fall line** — the straightest way down a slope
- 51: **parka** — a warm puffy coat with a hood
- 52: **glaze ice** — a smooth shiny coat of clear ice
- 53: **base layer** — the cozy clothes you wear underneath
- 54: **snow devil** — a little whirl of spinning snow
- 55: **dogsled** — a sled pulled by a team
- 56: **igloo** — a round house made of snow blocks
- 57: **snowcat** — a big snow tractor with tracks
- 58: **north star** — the star that shows which way is north
- 59: **meltwater** — water from melting ice and snow
- 60: **ridge** — the long top edge of a mountain
- 61: **ice fishing** — fishing through a hole in the ice
- 62: **cocoa** — a hot chocolate drink
- 63: **snow shovel** — a wide shovel for moving snow
- 64: **lift ticket** — the pass that lets you ride the lift
- 65: **fireside** — the warm spot by the fire
- 66: **snow pit** — a hole dug to look at snow layers
- 67: **graupel** (GROW-pel) — little soft snow pellets
- 68: **crossover** — a skating step where one foot crosses the other
- 69: **last chair** — the last chairlift ride of the day
- 70: **snowshoe** — a wide shoe for walking on snow
- 71: **snowflake** — a single six-sided crystal of snow
- 72: **thermos** — a bottle that keeps soup hot
- 73: **edge** — the sharp metal side of a skate or ski
- 74: **snowfield** — a wide flat stretch of snow
- 75: **ice skate** — a boot with a blade for gliding
- 76: **evergreen** — a tree that stays green all winter
- 77: **thaw** — when ice and snow begin to melt
- 78: **shore ice** — ice that forms along the beach
- 79: **send it** — go for it, all the way
- 80: **chinook** (shih-NOOK) — a warm winter wind
- 81: **snowbank** — a big bank of piled snow
- 82: **sleigh bells** — little jingling bells on a sled
- 83: **pack ice** — floating ice pushed together into a field
- 84: **helmet** — a hard hat that keeps your head safe
- 85: **winter berries** — bright berries that last through the cold
- 86: **chairlift** — a moving seat that carries you up the hill
- 87: **sprint** — running as fast as you can
- 88: **snow globe** — a glass ball with snow swirling inside
- 89: **fresh coat** — a new layer of snow over everything
- 90: **podium** — the steps where winners stand
- 91: **snow crust** — a hard shell on top of soft snow
- 92: **snow bridge** — a bridge of snow over a gap
- 93: **snowball** — a ball of packed snow
- 94: **ski patrol** — the helpers who keep the mountain safe
- 95: **ice palace** — a castle built of ice blocks
- 96: **lantern** — a light inside a little glass house
- 97: **tree line** — the highest place trees can grow
- 98: **hearth** — the stone floor of a fireplace
- 99: **diamond dust** — sparkly tiny ice crystals floating in the air
- 100: **glacier** — a giant river of ice that moves very slowly

## Design lines (copy into the story's Cast as the token line)

- `LAPRAS` (story 1) — Lapras: a large gentle blue sea creature with a long neck, a grey shell with knobs, and kind eyes, giving rides; voice: a low musical call.
- `SNORLAX` (story 2) — Snorlax: a huge round sleeping teal-and-cream bear-like creature with closed eyes and a big belly, lying flat across the road; voice: a snore.
- `SONIC` (story 3) — Sonic: a cobalt-blue hedgehog with green eyes, red sneakers, white gloves, standing tapping his foot; voice: cocky, fast, friendly.
- `WAILORD` (story 4) — Wailord: a gigantic round blue-and-cream whale Pokémon as big as a hill, tiny eyes, a blowhole that spouts snow; voice: a deep happy whoom.
- `KIRBY` (story 5) — Kirby: a round pink puffball with stubby arms, red feet, big oval eyes and pink cheeks, inhaling with a huge open mouth; voice: "Poyo!".
- `GODZILLA` (story 6) — Godzilla: a mountain-sized dark charcoal lizard with jagged dorsal fins that glow soft blue, small kind eyes, a long tail; rises from the sea slowly; voice: a rumbling roar, no words.
- `PO` (story 7) — Po (Kung Fu Panda): a big round giant panda in loose brown kung-fu shorts and black sash-wrapped shoes, belly first; voice: excited, goofy, "Skadoosh!".
- `PACMAN` (story 8) — Pac-Man: a flat round yellow chomper with a wedge mouth and one eye, chomping "waka waka" along a line of glowing pellets; voice: "waka waka".
- `SHAUN` (story 9) — Shaun the Sheep: a small fluffy white sheep with a black face, black legs and a tuft of wool on his head, standing on his hind legs; voice: a cheeky "baa".
- `MINIONS` (story 10) — Minions: a crowd of small yellow capsule-shaped creatures with one or two round goggles and blue overalls, no logos; voice: high gibberish, giggling ("Bello! Banana!").
- `TOTORO` (story 11) — Totoro: a huge round grey forest spirit, fluffy, with a wide toothy grin, pointed ears, chevron marks on a cream belly, often holding a leaf on his head; voice: a yawning rumble, no words.
- `STITCH` (story 12) — Stitch (Lilo & Stitch): a small blue koala-like alien with big ears, dark eyes, four arms and a wide toothy grin; voice: gravelly giggles ("Ohana!").
- `MARIO` (story 13) — Mario: a short plump man in a red cap, red shirt, blue overalls and a big moustache in a red go-kart with snow chains; voice: "Wahoo!", warm, bouncy.
- `SAILORMOON` (story 14) — Sailor Moon: an anime girl with very long blond twin-tails in two buns, a white-and-blue sailor uniform with a red bow and red boots, a crescent tiara; voice: dramatic, then whiny, food-loving.
- `LITWICK` (story 15) — Litwick: a small white candle Pokémon with one eye showing and a purple flame; voice: a tiny crackle.
- `SCRAT` (story 16) — Scrat (Ice Age): a scrawny sabre-toothed squirrel with huge bulging eyes, long fangs, a ratty tail and messy brown fur, clutching one acorn; voice: squeaks and panicked gasps, no words.
- `PIKMIN` (story 17) — Pikmin: tiny plant-people in red, yellow and blue with a leaf or flower on a stalk from their heads, carrying things in a line; voice: tiny chirps.
- `MOLCAR` (story 18) — a Pui Pui Molcar: a fluffy guinea-pig the size of a small car with wheels for feet, big dark eyes and round windows on its sides; voice: "pui pui" squeaks.
- `GUDETAMA` (story 19) — Gudetama: a lazy raw egg yolk lying on its own egg white with a drooping face and a bacon blanket; voice: a slow "meh".
- `GUNDAM` (story 20) — the Gundam (Mobile Suit Gundam): a towering white robot with blue chest, red skirt plates, yellow V-fin antenna on a knight-like head, two glowing camera eyes, a round shield; moves slowly and carefully; voice: booming, polite, sheepish.
- `NYANCAT` (story 21) — Nyan Cat: a small grey pixel-style cat with a pink frosted toaster-pastry body sprinkled with dots, flying with a rainbow trailing behind; voice: a looping "nyan nyan" tune.
- `LUMA` (story 22) — Lumas (Super Mario Galaxy): a handful of small round star-shaped creatures in yellow, pink and blue with dot eyes, glowing softly, twinkling as they float; voice: tiny chimes.
- `TOGEPI` (story 23) — Togepi: a tiny Pokémon still in a spotted eggshell, waving stubby arms; voice: "Toge!"
- `SHENRON` (story 24) — Shenron: an enormous green serpent dragon with a long body coiling into the sky, red eyes, flowing whiskers and antlers, under a dark sky; voice: deep, slow, patient.
- `LUIGI` (story 25) — Luigi: a tall thin man with a big moustache in a green cap, green shirt and blue overalls, knees knocking; voice: nervous, kind, "Mamma mia!".
- `YOSHI` (story 26) — Yoshi: a round green dinosaur with a white belly, red saddle-shell, big nose, red boots and a very long tongue; voice: "Yoshi!".
- `HAMTARO` (story 27) — Hamtaro: a small orange-and-white hamster with round cheeks, stuffing seeds into his cheeks until they bulge; voice: chirpy, "Hamha!".
- `PONYO` (story 28) — Ponyo: a small round red-haired fish-girl in a red dress with a pale face, riding on waves made of big-eyed fish; voice: squeaky, delighted ("Ponyo loves ham!").
- `CHARMANDER` (story 29) — Charmander: a small orange lizard with a cream belly and a flame on its tail tip, hugging the tail flame anxiously; voice: "Char!".
- `KEROPPI` (story 30) — Keroppi: a small round green frog with huge white eyes, pink cheeks and a little open smile, hopping among a whole hop of identical frog cousins; voice: a happy "kero kero".
- `CINNAMOROLL` (story 31) — Cinnamoroll: a small white puppy with very long floppy ears he flies with, blue eyes, pink cheeks and a curled tail like a cinnamon roll; voice: a soft happy yip.
- `NAVI` (story 32) — Navi (Zelda): a small glowing blue fairy orb with four clear wings, darting and bonking into things; voice: "Hey! Listen!".
- `DITTO` (story 33) — Ditto: a purple blob Pokémon with dot eyes and a flat smile, melting into a bad copy of whoever is nearest; voice: none.
- `LUFFY` (story 34) — Luffy: an anime teen in a straw hat, red vest and blue shorts with a scar under one eye, arms that stretch like rubber across the whole scene; voice: loud, laughing, hungry.
- `ULTRAMAN` (story 35) — Ultraman: a giant silver-and-red hero with a smooth helmet-like head, big oval glowing eyes and a round blue chest light that blinks when his time runs low; strikes poses; voice: a single "Shuwatch!".
- `SOOT` (story 36) — Soot Sprites: a crowd of fist-sized fuzzy black fluffballs with big white eyes and stick-thin arms, carrying one small thing each; voice: squeaky chittering, no words.
- `DONKEYKONG` (story 37) — Donkey Kong: a big friendly brown gorilla in a red necktie, pounding his chest; voice: a happy grunt.
- `KOROK` (story 38) — a Korok (Zelda): a small walking wooden creature with a leaf for a face, two round eye-holes, a twig body, holding a tiny leaf fan; voice: giggly ("Yahaha! You found me!").
- `RILAKKUMA` (story 39) — Rilakkuma: a soft round brown bear with a zipper on his back, a yellow belly patch and sleepy eyes, lying down anywhere; voice: a yawn.
- `TOAD` (story 40) — Toad: a small mushroom-capped person with a white cap with red spots, a blue vest; voice: squeaky, excited.
- `JIGGLYPUFF` (story 41) — Jigglypuff: a round pink balloon creature with big blue eyes, a curl on its forehead, holding a marker like a microphone; voice: a sleepy lullaby, then a puffed-up huff.
- `DRAGONITE` (story 42) — Dragonite: a round-bellied orange dragon Pokémon with tiny wings and a delivery bag; voice: a happy hum.
- `BOWSER` (story 43) — Bowser: a huge turtle-dragon with a spiked green shell, red mane, horns, spiked cuffs, in a big kart; voice: a growling laugh, secretly delighted.
- `MEGUMIN` (story 44) — Megumin (KonoSuba): a small anime girl in a black witch robe and huge pointed black hat with a red ribbon, an eyepatch, a crooked staff; voice: dramatic, chanting ("EXPLOSION!"), then exhausted.
- `MAGIKARP` (story 45) — Magikarp: a big orange fish with huge round eyes, yellow whiskers and crown-fins, flopping and splashing uselessly; voice: "Karp!".
- `SQUIRTLE` (story 46) — Squirtle: a small blue turtle with a brown shell and curly tail, pulling into its shell shyly, sometimes in round black sunglasses; voice: "Squirtle!".
- `PEACH` (story 47) — Princess Peach: a tall princess in a pink gown with long blond hair and a gold crown with jewels, a white fur stole for the snow; voice: sweet, kind, regal.
- `NOFACE` (story 48) — No-Face: a tall slim shadow-black spirit with a pale calm mask face, drifting silently, offering a heap of gold nuggets; voice: a soft "ah... ah".
- `MIKU` (story 49) — Hatsune Miku: an anime idol with very long teal twin-tails, a grey sleeveless top and teal tie, headphones, glowing sleeves; sings; voice: clear, bright, synthetic.
- `MCQUEEN` (story 50) — Lightning McQueen (Cars): a shiny red race car with big windshield eyes and a wide grin, lightning-bolt stripes without numbers or logos, with snow tires; voice: cocky, fast, "Ka-chow!".
- `HELLOKITTY` (story 51) — Hello Kitty: a small white cat with a red bow over one ear, yellow nose, no mouth, red overalls; voice: none (she waves).
- `SMEARGLE` (story 52) — Smeargle: a cream-colored dog-like Pokémon with a beret-shaped head and a long tail that ends in a dripping green paintbrush tip; voice: a proud "Smeargle!".
- `CALCIFER` (story 53) — Calcifer: a small living flame with a grumpy face, two blue-white eye slits and a toothy mouth, sitting in a hearth or lantern; voice: crackly, grumpy, dramatic ("May all your bacon burn!").
- `JACK` (story 54) — Jack Skellington: a tall skinny skeleton with a round white skull, black eye holes, a wide stitched grin and a black pinstripe suit with a bat bow tie; voice: theatrical, delighted, singing.
- `CATBUS` (story 55) — the Catbus: a long grinning orange tabby cat shaped like a bus with headlight eyes, twelve furry legs, window openings along its sides and a fluffy tail; voice: a purring engine, no words.
- `SNOOPY` (story 56) — Snoopy: a small white beagle with long black ears and a black nose, lying on the roof of a little red doghouse, sometimes with a yellow bird (`WOODSTOCK`) on his tummy; voice: none (a happy dance).
- `CLEFAIRY` (story 57) — Clefairy: a pink round Pokémon with a curl on its head and small wings, dancing under the moon; voice: a sing-song.
- `ASTRO` (story 58) — Astro Boy: a small anime robot boy with glossy black hair in two spikes, big eyes, red boots, jet flames from his feet; voice: bright, kind, old-fashioned.
- `POOH` (story 59) — Winnie the Pooh: a round honey-gold teddy bear in a short red shirt, holding a honey pot with his paw stuck in it; voice: slow, soft, "Oh, bother."
- `JESSIE` (story 60) — Team Rocket: `JESSIE` — an anime woman with long curved magenta hair in a white uniform with a plain red badge; `JAMES` — an anime man with short lavender hair in the same uniform; `MEOWTH` — a cream cat Pokémon with a gold coin charm on its forehead, standing between them; all three in a hot-air balloon shaped like a cat's face; voice: theatrical, rhyming, "blasting off again!"
- `SPONGEBOB` (story 61) — SpongeBob: a square yellow sea sponge with big blue eyes, buck teeth, a white shirt, red tie and brown square shorts, waving a jellyfishing net; voice: high, giggling, "I'm ready!". `PATRICK` — Patrick: a chubby pink starfish in green flowered shorts; voice: slow, happy, confused.
- `YOGI` (story 62) — Yogi Bear: a brown bear in a small green pork-pie hat, a white collar and a green tie, eyeing a picnic basket; voice: jolly, sly, "Hey hey hey!".
- `BAYMAX` (story 63) — Baymax (Big Hero 6): a huge soft white inflatable robot, round and pillowy, with a tiny face of two black dots joined by a line; waddles; voice: calm, gentle, "Hello. I am Baymax."
- `TOMNOOK` (story 64) — Tom Nook (Animal Crossing): a plump round tanuki in a green apron and leaf-print shirt, standing on his hind legs; voice: chummy, business-like ("yes, yes!"). `ISABELLE` — Isabelle: a small cheerful yellow shih tzu with a bell-topped bun and a green plaid vest holding a clipboard; voice: bright, bubbly, official.
- `REMY` (story 65) — Remy (Ratatouille): a small blue-grey rat with a pink nose and big ears, wearing a tiny white chef's hat, sniffing a ladle; voice: quick, earnest, foodie.
- `DIGLETT` (story 66) — Diglett: a small brown mole Pokémon with a big pink nose and beady eyes, popping its head up out of the ground (only the head and top of the body show); voice: "Dig dig!".
- `DORY` (story 67) — Dory (Finding Nemo): a royal-blue tang fish with yellow fins and a black pattern, big friendly eyes, swimming under clear ice; voice: chatty, sunny, forgetful.
- `ICEKING` (story 68) — the Ice King (Adventure Time): a tall thin blue-skinned old wizard with a long white beard, a big hooked nose and a gold crown with red gems, in a blue robe; `GUNTER` — Gunter: a small plain penguin who goes "wenk"; voice: whiny, pompous, lonely.
- `WALLE` (story 69) — WALL-E: a small boxy rusty-yellow trash-compactor robot on tank treads with binocular eyes on a neck, stacking cubes of snow; voice: "Waaa-lee", beeps.
- `DONKEY` (story 70) — Donkey (Shrek): a small grey donkey with a cream muzzle, big teeth and huge ears, prancing; voice: fast, chatty, "Are we there yet?".
- `POMPOMPURIN` (story 71) — Pompompurin: a plump golden retriever puppy shaped like a pudding with a brown beret and a caramel patch; voice: a slow happy "purin".
- `PUSHEEN` (story 72) — Pusheen: a chubby grey tabby cat with darker stripes, tiny ears and a small smile, loafing on a cushion; voice: a soft purr.
- `POPPLIO` (story 73) — Popplio: a blue sea-lion Pokémon with a round pink nose, blowing water balloons; voice: a bark.
- `KODAMA` (story 74) — kodama: small pale tree spirits with rattling tilting heads and tiny blank faces, standing in a row; voice: a rattling click. (Japan 75 already has one; use the roster line.)
- `HEIHEI` (story 75) — Heihei (Moana): a scrawny grey-and-teal rooster with a red wattle, blank wide eyes, pecking at rocks; voice: a flat "bawk".
- `MOTHRA` (story 77) — Mothra: a giant gentle moth with cream fur and huge orange, yellow and blue patterned wings, feathery antennae, glowing blue eyes; lands softly; voice: a chirping sing-song, no words.
- `GYARADOS` (story 78) — Gyarados: a long blue sea-serpent Pokémon with a fierce face and a gentle heart; voice: a roar that ends in a grin.
- `BUZZ` (story 79) — Buzz Lightyear: a toy space ranger in a white-and-green spacesuit with purple trim, a clear dome helmet that stays on, and pop-out wings; voice: heroic, booming, "To infinity and beyond!".
- `AANG` (story 80) — Aang (Avatar: The Last Airbender): a bald anime monk boy with a blue arrow marking on his head, orange-and-yellow robes, riding a swirling ball of air; voice: cheerful, bouncy, kind.
- `SHREK` (story 81) — Shrek: a big friendly green ogre with tube-shaped ears, a cream shirt, a brown vest and a belt; voice: gruff, Scottish, grumpy-kind.
- `CHIPMUNKS` (story 82) — Alvin and the Chipmunks: three small chipmunks in long sweaters (red, blue, green) and no lettering, one in a red cap, one in round glasses, one round and smiling, singing in a row; voice: high-pitched, harmonizing.
- `PINGU` (story 83) — Pingu: a small black-and-white claymation-style penguin with a round body and a big red beak that stretches into a trumpet when he honks; voice: "Noot noot!".
- `ALPHONSE` (story 84) — Alphonse Elric: a tall hollow suit of grey plate armor with a horned helmet, glowing white eye slits and a soft voice, a kitten peeking out of the chest plate; voice: gentle, boyish, polite.
- `BULBASAUR` (story 85) — Bulbasaur: a teal frog-like Pokémon with a green bulb on its back; voice: "Bulba!"
- `PIKACHU` (story 86) — Pikachu: a small chubby yellow mouse with red cheeks, black-tipped ears and a lightning-bolt tail, crackling with sparks; voice: "Pika!".
- `ROADRUNNER` (story 87) — the Road Runner: a tall skinny blue-purple cartoon bird with a long neck, a crest and orange legs that blur into a wheel; voice: "Meep meep!".
- `KIKI` (story 88) — Kiki: an anime girl in a plain dark dress with a big red hair bow, riding a wooden broom with a bag on it; voice: breathless, polite, hurried. `JIJI` — Jiji: a sleek small black cat with big round eyes riding behind her; voice: dry, sarcastic, worried.
- `EEVEE` (story 89) — Eevee: a small brown fox-like Pokémon with a fluffy cream collar and big ears; voice: a chirp.
- `ALLMIGHT` (story 90) — All Might: a towering muscular hero with two tall blond hair spikes, a huge white grin, a blue-red-gold suit; voice: booming, laughing ("I AM HERE!").
- `DORAEMON` (story 91) — Doraemon: a round blue robot cat with a white belly pouch, red collar and bell, no ears, big round eyes and a red nose; pulls gadgets from his pouch; voice: nasal, friendly, flustered.
- `SHINKALION` (story 92) — a Shinkalion (Shinkalion): a sleek white-and-blue bullet-train nose that unfolds into a tall boxy robot with train-car limbs and headlight eyes; voice: a conductor's chime, formal, proud.
- `NARUTO` (story 93) — Naruto Uzumaki: an anime teen with spiky blond hair, blue eyes, whisker marks on his cheeks, an orange and blue jumpsuit and a plain metal headband plate; voice: loud, eager, grinning ("Believe it!"). His shadow clones are "ten more Narutos" drawn identical.
- `BLUEY` (story 94) — Bluey: a blue heeler puppy with blue-grey fur, a cream muzzle and tummy, tan paws and big ears, bouncing; voice: excited, Australian, "For real life!".
- `GROGU` (story 95) — Grogu: a tiny green big-eared baby alien with huge dark eyes in a brown cloth robe, sitting in a floating round silver pod; voice: coos and giggles.
- `GENIE` (story 96) — the Genie (Aladdin): a huge blue genie with a black goatee, a gold earring and gold wrist cuffs, his lower body a swirling blue smoke-tail rising from a small gold lamp; voice: fast, loud, showbiz.
- `GROOT` (story 97) — Groot: a tall slender tree-creature of bark and branches with a gentle wooden face and big dark eyes, little leaves sprouting from his shoulders; voice: "I am Groot."
- `PUSS` (story 98) — Puss in Boots: a small orange tabby cat in a big feathered cavalier hat, a belt and tall leather boots, with enormous pleading eyes; voice: suave, Spanish, purring.
- `MEW` (story 99) — Mew: a small pink cat-like Pokémon with big blue eyes and a long thin tail, floating inside a soft pink bubble; voice: a giggling "Mew!".
- `OLAF` (story 100) — Olaf (Frozen): a cheerful small snowman of three snowballs with a carrot nose, twig arms, three coal buttons and a single tuft of twig hair; voice: sunny, giddy, "I like warm hugs!".
