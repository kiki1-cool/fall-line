# Fall Line

**Fall Line** is a mobile-first, portrait-screen endless skiing game. Begin in a cozy Alpine lodge, then drop into an endless snowy mountain to carve, jump, chain tricks, dodge hazards, and race rivals.

This README is a structured game-design reference for people and AI collaborators. It describes the intended experience and mechanics; it is not a claim that every feature is already implemented.

## Core game

- **Camera:** tilted top-down view looking downhill. The camera leads the skier, scrolls sideways through wide terrain, and zooms out at high speed.
- **Distance and speed:** score is actual distance in meters, using a world scale of **20 px = 1 m**. The speedometer reports km/h consistently with distance traveled.
- **Runs:** endless Free Run with a ghost of the player's best run; Daily runs share the day's mountain.
- **Failure:** collisions with pines, valley walls, or unsafe thin ice end the run. Crashes break the current trick combo.

## Art direction

Low-poly cartoon realism with flat-shaded facets and distinct light and dark faces on trees, rocks, and mountains. Snow sits in dusky blue tones beneath blue haze, accented by red roofs and scarves. Keep the snow clean and fine-grained: wind-swept drift streaks, crescent ripple rows, subtle sparkle, and tiny twinkles—not large round blobs. A day/night cycle changes the mood. The interface uses an elegant, light Josefin font and white buttons.

## Lodge: lobby and title screen

The opening scene is a warm wooden Alpine cabin with cedar walls, slate, a crackling fire, a large rug and table, and a chair.

- A large window looks onto a live snowy view. Snow gathers on the glass; wildlife can pass outside: a fox walking steadily, a small side-on eagle gliding in a banking S-curve with its shadow on the snow, and occasionally a grazing goat. About 4% of the time, the goat throws its head back and screams.
- Tapping the window or skis dives through the window into a run with a smooth camera transition. Ski tracks lead from the cabin onto the slope.
- Trophies open **RIVALS**; the board opens **LEADERBOARDS** with **ALL-TIME** and **DAILY** tabs; the calendar opens **DAILY** and displays the day and month.
- The radio plays four tracks with crossfades: **First Chair**, **Blue Hour**, **Table Nine**, and **Snowbound**. A compact radio widget remains visible during runs.
- A realistic ginger tabby cat sleeps, wakes, breathes, blinks slowly, flicks its ears and tail, strolls, sniffs, and meows or purrs when tapped.
- On the first visit, an old-cartoon white glove points left toward the **SKI SCHOOL** tag.

## Controls

### Phone

- Hold the left or right third of the screen to carve.
- Swipe up to jump and perform a short front flip.
- Swipe down to backflip.
- In big air, swipe sideways for a 360. Hold the middle of the screen for a Method grab and release before touchdown.

### Desktop

- **Left/Right arrows** or **A/D:** steer.
- **Space**, **W**, or **Up:** jump; hold jump to grab.
- Steer in the air to spin.
- **Escape:** pause.

Pausing offers **Resume** or **Back to Lodge**.

## Mountain and obstacles

The route alternates narrow gorges with wide bowls that can be traversed side-to-side. Rocky valley walls are lethal, preventing score farming at the edges.

- **Pines:** primary obstacle. Hitting a pine ends the run, including while airborne; pines cannot be jumped over. Near misses shake trees and award bonus points.
- **Rocks:** jump for a **+25 Rock hop** bonus.
- **Crevasses:** leap across them.
- **Ice:** wide, flat sheets. Thin ice cracks and only supports the skier within a speed window (about **18–40 m/s** early in a run, increasing with depth). Too slow or too fast breaks through into dark water and ends the run. The gauge shows the safe band.
- **Ramps and boosts:** kickers marked with orange wands launch bigger flips; boost lanes add speed.
- **Moguls and cornices:** moguls bump the skier; cornice drops vary in height and launch the skier into the air.
- **Rails:** thick steel rails run down the fall line; landing on one lets the skier slide sideways with sparks. Rooftops can also be ground.
- **Slalom:** passing gates builds a growing speed streak.
- **Cable rides:** a yellow kicker launches the skier onto a downhill cable; jump to let go.
- **Villages and background life:** houses, a mill, chalets, streetlights, red gondolas, chairlifts, blinking radio-mast lights, ponds with skaters, snowmen, signs, a sauna hut, helicopter, bird flocks, and cloud shadows.

## Tricks and scoring

Tricks include front flips, backflips, 360 spins, Method grabs, corks, rail slides, and big air. Each trick chains at a **×1.5** multiplier, up to **×4**. The combo window lasts **2.6 seconds** and pauses while airborne. Crashing loses the combo.

## Wind and weather

Every round opens with a wind gust, and gusts recur during a run. Wind audio stays synchronized with sideways snow, wind lines, lens flakes, and the skier's fluttering scarf.

Weather shifts with depth through **clear**, **flurries**, **heavy snow**, and **blizzard**, with a card announcing each change. Blizzards create a whiteout while preserving a clear pocket around the skier, reduce top speed by **22%**, push the skier sideways, and add howling wind.

## Avalanche

At most once per kilometre, there is a **30%** chance of an avalanche; the first check is at **1 km**. A churning powder wall carrying rock and pine debris, with large rolling snowballs, advances at a fixed speed. As it closes in, camera rumble intensifies, the phone vibrates, trees snap, and powder veils the top of the screen. Tucking helps the skier outrun it; surviving the pass ends the event quietly.

## The mines

The valley narrows into a timber portal and the skier passes through an old mine. The rider clicks on a beanie headlamp, casting a warm cone and a swaying pool of light with dust visible in the beam. Mine details include two cart tracks with rolling carts, falling coal, drips, and rumbles. Loose wall rocks break off onto red target spots.

Each mine has **1–2 open shafts** (rarely 3), at least **75 m** apart. Riding into a shaft drops the skier down it; jumping clears it. On exit, the rider clicks the lamp off and a soft full-screen flash plays—bright and warm by day, faint and cool at night.

## Modes

- **Free Run:** endless skiing with a ghost of the player's best run.
- **Daily:** today's shared mountain. Every solo run posts to a top-10 daily leaderboard that resets at midnight Romania time.
- **Ski School:** a step-by-step tutorial that freezes time to teach each gesture, guided by a white glove. Missing three ramps pauses the game and points to the next ramp. The **LET GO!** hint appears only in Ski School.
- **RIVALS:** full-screen selection of 1–3 AI rivals, shown as skiers; only the player is labeled **YOU**. Choose **RACE** or **LAST ONE STANDING**. In races, crashed riders are lifted back onto their skis by swirling wind; riders who fall down a shaft are blown back out by a whirlwind. After the first rider finishes, a **LINE CLOSES** ring counts down 10 seconds for remaining places. Riders raise their arms in a V near the finish. Wins are saved.

## Leaderboards and player names

Leaderboards include all-time and daily standings. Preserve names deliberately chosen by signed-in players, including scores saved before the latest update. Only guest-style or automatically generated names (for example, **Player 123**) should display as short guest handles. Guests keep the handles they already have.

## Run UI and moments

The in-run HUD shows meters, a km/h gauge at top right, combo counter, and score popups. The **WIPEOUT** screen counts meters upward, shows **NEW BEST** or the current best, and offers **Ride Again**. Run photos capture big moments.
