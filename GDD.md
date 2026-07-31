# LoopTroupe — Project Haiku

## Status

This document describes the current exploratory direction for LoopTroupe. The
original 2D path-drawing prototype remains preserved in Git history and in the
private code repository. Names, theme, and production scope remain provisional
until the first 3D playable validates the central interaction.

## Vision

LoopTroupe is a serene 3D marble game about cooperating with recordings of your
own movement.

The player guides a glass marble across compact floating terrain. At the end of
a short cycle, the world returns to its starting state and the player's prior
run reappears as a translucent echo. The player rolls again beside it. Echoes
can hold mechanisms, strike objects, carry timing information, and help create
a route that no single marble can complete.

The desired feeling combines:

- the immediate physical pleasure and readable terrain of a classic marble
  game;
- the satisfaction of turning a previous attempt into a plan;
- the calm, restraint, and natural imagery of a small garden; and
- the pleasure of watching several simple movements become a composition.

The game is not intended to be a passive relaxation app. “Zen” describes focus,
clarity, and presentation—not the absence of challenge.

## Design Pillars

### Flow

The marble must be enjoyable to control on an empty track. Acceleration,
momentum, traction, banking, near-falls, and recovery are the foundation of the
game. Puzzles amplify that foundation rather than replace it.

### Echoes

A completed run becomes part of the next run. Echoes should make the player
feel accompanied by their own past rather than punished by it. A mistake may
produce an imperfect performance, but ideally still creates an opportunity to
adapt.

### Harmonic Causality

When an action “clicks,” its physical, visual, musical, and puzzle responses
should arrive together. Echoes are voices in an ensemble: simultaneous actions
form harmony, and the final synchronized action resolves the level's phrase.

### Graceful Correction

The challenge is composing a solution, not executing an analog recording with
machine precision. Difficulty should have the elasticity of a welcoming
pinball table: an imperfect shot often reaches a different feature or bonus,
and a threatened ball creates a chance for a skillful save. A serious mistake
can cost progress, but it should rarely erase detailed work that the player has
already proven they can do.

The target is deliberately between two failures:

- **too tight** — tiny control errors invalidate a carefully prepared run and
  demand tedious repetition; and
- **too loose** — careless movement always succeeds, so attention and growing
  mastery do not matter.

The “just right” game redirects small mistakes, makes larger setbacks
recoverable through skill and persistence, and reserves a full loss for
repeatedly sloppy play or a genuinely consequential error.

### Compact Composition

Each level is a short, legible arrangement of terrain and mechanisms. A small
number of meaningful elements is preferable to a large obstacle course. The
“haiku” idea should be expressed through constraint and rhythm, not merely
through visual decoration.

### Calm Readability

Soft presentation must not obscure physical state. Slopes, edges, landing
areas, moving objects, active mechanisms, echo timing, and the current marble
must remain easy to read on a phone screen.

### Inclusive Control

Tilting a phone is the signature mobile interaction, but it is not mandatory.
Every level must remain completable with touch, keyboard, and gamepad input.
Control choice must not alter objectives, scoring eligibility, or access to
content.

## Core Play Cycle

1. Survey a compact garden and its goal.
2. Guide the current marble through one short performance.
3. Reach the loop boundary, finish the route, or manually commit the run.
4. Reset transient world state and replay the recorded marble as an echo.
5. Roll again while using the echo's position, timing, and interactions.
6. Add another echo when the level calls for it.
7. Reach the goal condition and watch the completed composition replay.

The target loop duration for the first experiment is 8–12 seconds. This is long
enough for a meaningful route but short enough that iteration does not become
tedious.

## Echo Ball System

The first run establishes a live performance. Switches, panels, crystals,
impacts, currents, and other meaningful interactions are recorded with the
marble's path. Committing the run creates an Echo Ball that repeats it while
the player controls a new live sphere.

Complexity grows through cooperation rather than opposition:

- one echo holds a switch while the live sphere passes;
- two or three echoes sustain several conditions at once;
- repeated or simultaneous impacts break a fragile wall;
- several spheres strengthen a wind or water current; and
- later compositions may contain four to eight distinct echo parts.

More echoes must not mean recording many nearly identical trips. Each pass
should add a meaningful voice, and an echo that has reached a sustained role
may settle there rather than replay irrelevant motion forever.

Four to eight echoes is a readability target for a player's immediate,
hand-authored composition—not a global limit. The larger game should preserve
the original LoopTroupe ambition of hundreds or thousands of echoes acting
together.

The emotional premise is:

> Every journey leaves an echo. Every echo remembers. Together, they open
> paths no traveler could walk alone.

The game may suggest parallel lives or refracted dimensions through light,
reflection, and overlapping spaces, but it does not need to explain a literal
multiverse. The player's imperfect moments are not enemies to defeat; they are
parts of a larger self learning to move together.

## From Troupe to World Chorus

LoopTroupe should work as a complete single-player game while occasionally
opening into asynchronous communal challenges. In these spaces, every player
can contribute one or more useful voices to a shared composition that unfolds
over hours or days.

A working name for their large objectives is **Chorus Gates**. A gate may be a
literal sealed path, a dry river, a sleeping garden, a clouded mountain, or
another world-scale condition. Individual contributions accumulate until the
community opens, restores, awakens, or transforms it.

Possible communal objectives include:

- sustaining hundreds of pressure points across a vast mechanism;
- carrying light, water, wind, or song along a route too long for one troupe;
- striking a structure repeatedly or in discovered harmonic patterns;
- filling different musical, spatial, or timing roles;
- maintaining a continuous relay across time zones; and
- discovering an unintended but delightful collective solution that the
  designers choose to honor.

The memorable result should resemble a community overcoming something that
initially appeared impossible. Clever “cheese” is welcome when it expresses
coordination or discovery rather than exploiting another player.

### Fair Community Gates

The term “gate” must not become an excuse for coercive mobile-game structure.

- The personal campaign remains substantial and playable without a live
  population.
- A gate reveals shared world evolution, communal spaces, optional branches,
  or celebratory content rather than withholding basic controls or paid goods.
- Old or low-population gates receive scaling, accumulated world assistance,
  or eventual alternate solutions.
- Contributions remain useful when made asynchronously.
- Players can see how their voice helped without being forced into daily
  attendance, spending, or social recruitment.
- Completed events leave a replay, monument, soundscape, or accessible archive
  so later players can experience the community's accomplishment.
- Griefing, meaningless spam, and a few accounts monopolizing progress must be
  limited without making sincere participation feel bureaucratic.

### Showing Thousands of Echoes

The simulation, networking, and presentation do not need to treat every
historical echo as a fully physical marble in every frame.

- Nearby or currently relevant echoes appear as distinct balls.
- Mid-distance echoes simplify into trails, particles, notes, or grouped
  movement.
- Large populations become streams of light, layered harmony, ripples, weather,
  and visible changes to the world.
- Server-authoritative event summaries can drive shared mechanisms while
  selected representative runs preserve individual personality.
- A player should be able to find or highlight their own contribution within
  the chorus.

The goal is to make scale emotionally legible: one voice is personal, a small
troupe is compositional, and a world chorus is sublime.

## Marble and World

The world is a small 3D terrain suspended in a quiet environment. Early levels
should use broad surfaces, generous recovery zones, and strongly readable
slopes before introducing narrow paths or demanding speed.

Candidate terrain and interaction vocabulary:

- slopes, bowls, banks, rails, gaps, and moving platforms;
- pressure stones, gates, bridges, bells, bumpers, and turntables;
- water currents, wind, sand, moss, ice, and other legible surface behaviors;
- objects that require a timed impact or sustained presence; and
- safe resting places where the player can observe the current cycle.

The camera should favor comprehension over spectacle. It may follow or reframe
the marble, but it must preserve a stable sense of slope and direction.

## Echo Rules

Echo behavior is the largest unresolved design risk. The game needs both the
predictability of a recording and the credibility of a physical world.

The first prototype should use the following provisional rules:

- The current marble is fully simulated.
- An echo retraces the recorded run deterministically.
- The world resets to a known state at the start of each cycle.
- Echoes activate authored mechanisms at their recorded time and position.
- Echoes are visually distinct and cannot obscure the current marble.
- Direct marble-to-marble collision is disabled initially.

This hybrid model prioritizes understandable puzzles. Later experiments may
compare position replay, input replay, and physically simulated echoes, but
technical purity is less important than player trust. An echo should do what
the player reasonably expects it to do.

The player must be able to:

- preview when an echo will reach an important interaction;
- erase or rerecord a run without restarting the whole level;
- rewind to a useful point and rewrite only the troublesome part of a run;
- nudge timing without having to reproduce an otherwise successful route;
- distinguish current, selected, muted, and remote echoes; and
- understand which state resets and which state persists.

### Commit, Complete, and Restart

- **Complete** reaches the goal and preserves the successful composition.
- **Commit** intentionally turns the current useful run into an echo.
- **Restart** abandons or rerecords the current run without automatically
  cluttering the composition.

Preserving every fall is thematically attractive but should not be the default.
The player decides which performances join the troupe.

### Correction Toolkit

Correction begins inside the physical level rather than in an editor. Useful
systems may include:

- broad recovery lanes that turn an overshot corner into a different route;
- bumpers, bowls, rails, currents, and catch surfaces that return a threatened
  ball to play;
- optional rewards and side interactions reached by imperfect shots;
- brief ball-save windows after a fall or dangerous launch;
- earnable safety charges, rest points, or recoveries created by earlier
  echoes;
- magnetic settling near switches, sockets, and safe resting places;
- a generous activation radius with clear visual anticipation;
- optional beat or event snapping for timing-sensitive interactions;
- braking assistance and reduced precision requirements;
- a short hold-to-rewind gesture that scrubs the current run backward;
- local rewrite from the rewind point while retaining the successful opening;
- a small timing nudge for an existing echo; and
- immediate rerecording of one echo without disturbing the rest.

Assistance should be visible and predictable, never a hidden correction that
makes the marble feel disconnected from the player's input. High-level play can
reward graceful execution, but ordinary progress should not require repeated
pixel-perfect futzing. Rewind and editing are safety nets for valuable
compositions, not substitutes for playing the marble game.

## Controls

### Mobile Accelerometer / Motion Control

On supported mobile devices, changing the phone's orientation tilts the game
world and applies force to the marble. This should feel like balancing a small
physical tray.

Requirements:

- Ask for motion-sensor permission only in response to a clear player action.
- Explain why permission is requested before showing the platform prompt.
- Provide a playable non-sensor default when permission is denied,
  unavailable, interrupted, or unreliable.
- Calibrate a comfortable neutral angle at the start of play and allow
  recalibration at any time.
- Support portrait and landscape orientation according to the final layout.
- Offer sensitivity, dead-zone, axis inversion, smoothing, and maximum-tilt
  settings.
- Pause or safely neutralize input when focus is lost or device orientation
  changes unexpectedly.
- Avoid requiring large wrist rotation, a fixed grip, standing, or repeated
  physical motion.

Motion control should represent the intended fantasy, but browser and device
differences must never become a progression barrier.

### Touch

A virtual stick or relative drag supplies continuous two-axis tilt. The control
should be position-independent where possible so the player's hand does not
cover important terrain. Adjustable size, side, opacity, sensitivity, and
re-centering behavior should be available.

### Keyboard

Arrow keys and WASD apply two-axis tilt. Input should ramp rather than switch
the world instantly between flat and maximum tilt. Sensitivity and response
curve should be adjustable.

### Gamepad

The left stick applies analog tilt. Dead zone, sensitivity, axis inversion, and
remapping should be supported. Buttons handle commit, restart, camera, pause,
and recalibration actions.

### Input Equivalence

All schemes control the same abstract pair of tilt values. Gameplay code should
consume normalized tilt input rather than device-specific events. This keeps
physics tuning consistent and lets players switch control schemes without
changing the level rules.

Optional assists may include:

- reduced maximum speed;
- stronger edge recovery or braking;
- time scaling during the current run;
- camera stabilization;
- trajectory or slope indicators;
- one-button reset to the last safe rest point; and
- reduced precision requirements.

## Level Structure

A level should introduce very few ideas and explore their relationships. A
useful working constraint is three movements:

1. Discover or establish a route.
2. Use the first echo to change what is possible.
3. Complete the composition with the earlier movement still present.

This is a guideline, not a mandatory three-run format. Some levels may be a
single expressive descent; others may require two, three, or more echoes.

Potential progression:

1. Learn rolling, braking, and recovery.
2. Record and observe one echo.
3. Use an echo to hold a pressure stone.
4. Coordinate position and timing.
5. Use momentum to interact with a physical object.
6. Combine surfaces, mechanisms, and multiple echoes.
7. Create open-ended or shareable performances.

![Early concept sheet exploring water and fire level
progression](assets/concepts/haiku-level-progression-concept.jpg)

*Concept contributed by Robert Racek (Sid Seatle). The imagery explores mood,
course silhouettes, and elemental progression; names, UI, and level count are
not production commitments.*

### Failure and Recovery Ladder

Failure should return the player to meaningful control quickly. Consequences
escalate with the seriousness and repetition of the mistake:

1. A near miss continues into another route, interaction, or smaller bonus.
2. A recoverable error creates an active save opportunity.
3. A lost live ball returns to a recent rest point or costs a limited resource,
   time, score, or current-run opportunity.
4. A failed performance discards or rewrites the current uncommitted run.
5. Only an exceptional failure state threatens a larger section of the
   composition, and committed echoes are protected by default.

The worst case to avoid is losing a ball and being required to reproduce a long
sequence of detailed work that has no remaining uncertainty. Setbacks should
change the present problem, not make the player repeat solved labor.

Persistence alone should not guarantee progress, however. Ignoring the course,
making no attempt to recover, or repeatedly playing carelessly eventually loses
the current ball or run. The system offers chances; the player still has to use
them.

## First Playable

Build one gray-box level before committing to production art, a title change,
multiplayer, or a large engine rewrite.

The level contains:

- a starting bowl;
- a broad curved track for testing acceleration and steering;
- one pressure stone;
- one bridge active only while the stone is held;
- a short route to the goal beyond the bridge;
- an 8–12 second cycle; and
- a completion replay showing the current marble and its echo.

Expected solution:

1. The first run reaches and remains on the pressure stone.
2. That run becomes an echo.
3. The echo holds the stone while the second run crosses the bridge.
4. The second run reaches the goal.

The prototype succeeds only if:

- rolling is pleasurable without the puzzle;
- calibration and all four input families are understandable;
- the echo reliably performs what the player remembers;
- the bridge solution is discovered without excessive explanation;
- a near miss creates a readable recovery or alternate outcome;
- a lost ball causes a meaningful but modest setback;
- careless play still fails without erasing committed echo work;
- rerecording is faster than frustration accumulates; and
- the completed solution is enjoyable to watch.

## Presentation Direction

“Project Haiku” is a working description for a serene garden world: water,
stone, bamboo, mist, blossoms, reflected light, and restrained calligraphic
motifs. These references should form a coherent fictional environment rather
than a collage of generalized “Zen” symbols.

The marble should feel precious and responsive: glass, water, polished stone,
metal, or another material with clear motion and contact feedback. Sound is
especially important. Rolling texture, impacts, bells, water, wind, and sparse
music can make the player's route audible as well as visible.

Echoes may gradually add notes, ripples, light, or environmental movement.
Completion should feel like resolving a phrase, not triggering a noisy reward
screen.

### The Echo Click

An echo activating a mechanism is a signature feedback event. Its sound should
be concise, warm, recognizable, and satisfying enough that the player wants to
hear several clicks align.

At that instant:

- the mechanism physically settles or responds;
- a controlled click, bell, or struck tone sounds;
- light, a ripple, or another readable visual response travels from the event;
- the music accepts the event on a compatible pulse when feasible; and
- simultaneous echo actions produce a chord or complementary voicing rather
  than louder noise.

Important mechanisms can have distinct timbres while sharing one sonic family.
The player's growing solution should gradually enrich an uplifting musical
arrangement. The final action resolves both the puzzle state and the musical
phrase, making “everything clicks” literal and figurative.

## Technology Direction

LoopTroupe remains a browser game built around the Silverware Games HTML5
engine. The 3D experiment should extend the engine rather than immediately
replace its existing time, input, audio, loading, and application conventions.

Likely technical pieces:

- a WebGL rendering extension with scene, camera, lighting, mesh, and asset
  support;
- a 2D overlay for menus, prompts, and accessibility controls;
- normalized tilt input shared by sensor, touch, keyboard, and gamepad;
- a 3D physics layer, with the recently released Box3D as a leading candidate;
  and
- deterministic recording, reset, and echo playback independent of render
  frame rate.

Later communal modes also require contribution validation, aggregation,
progress persistence, scalable echo representation, and a way to reconstruct
or commemorate completed Chorus Gates without replaying every full simulation.

Box3D's browser integration, WebAssembly binding approach, build size,
collision support, determinism, and mobile performance need a focused technical
spike before it becomes a dependency decision.

The first WebGL layer should remain narrow. Its purpose is to make this
prototype possible, not to turn SWGEngine into a general-purpose editor or
replace mature rendering libraries.

## Scope Boundaries

Not required for the first playable:

- 30 levels;
- final garden artwork;
- a haiku gallery;
- public leaderboards;
- persistent accounts;
- multiplayer or shared echoes;
- rivals or competitive troupe mechanics;
- arbitrary mesh destruction;
- a general-purpose 3D level editor; or
- a final decision between the LoopTroupe and Haiku names.

## Open Questions

- Is controlling world tilt more satisfying than directly applying force to
  the marble?
- Should the camera remain world-aligned when the terrain tilts?
- Does the whole level tilt, or is “tilt” an input metaphor applied to gravity?
- Should cycle length be fixed, player-controlled, or tied to reaching rest
  points?
- Can an imperfect echo create improvisation, or does it mainly create cleanup
  work?
- Which interactions can echoes perform without undermining deterministic
  replay?
- How many simultaneous echoes remain readable on a phone?
- Does “Haiku” become the title, a world within LoopTroupe, or simply the
  prototype codename?
- Can Box3D meet browser size, performance, and replay requirements?
- What contribution feels meaningful when thousands of voices share one gate?
- Which communal objectives reward discovery rather than raw repetition?
- How should an old Chorus Gate scale when the active population is small?

## Immediate Work

1. Preserve the original 2D prototype as an archival Git reference.
2. Validate the Box3D-to-WebAssembly path with a rolling sphere on simple
   collision geometry.
3. Add normalized tilt input and a calibration screen.
4. Build the one-level gray-box experience.
5. Playtest game feel and echo comprehension before expanding scope.

## Early Concept Credits

- **Robert Racek (Sid Seatle)** — Project Haiku visual concept and presentation
  explorations, including the mockups reproduced in this document; Echo Ball
  system articulation; and the signature synchronized “echo click” direction.
- **William Grahm (Gurella Gamer)** — original ghost-vs-ghost gameplay pitch,
  which helped establish the competitive and replay-interaction lineage of the
  design.

These credits recognize early creative contributions. Any ownership,
compensation, or revenue participation is separate and remains to be agreed.
