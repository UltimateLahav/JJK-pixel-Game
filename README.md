# Void Limit

A browser fighting game built with HTML5 Canvas, including four playable
fighters and two-player online rooms.

Open `index.html` directly in a modern browser for guest/offline play. No
installation is required for guest mode.

## Accounts and cloud progress

Void Limit now has an optional Google account panel. Guest Mode still works for
Casuals, Survival, Domain Use, Training, offline fights, and Online Battle.

Google login only works when the game is hosted by the local Node server, such
as `http://localhost:4173`. If the game is opened through `file://`, the Account
panel shows: "Google login requires running the Node server. Guest Mode is still
available."

For Google Sign-In or Sign-Up, run `start-online.bat` and use
`http://localhost:4173`. The direct `index.html` / `file://` version is Guest
Mode only.

Google login is already configured with the public Web Client ID in the local
server. To use it:

1. Create a Google OAuth **Web application** client ID in Google Cloud Console.
2. Add `http://localhost:4173` and `http://127.0.0.1:4173` to **Authorized
   JavaScript origins**.
3. Run `start-online.bat`.
4. Open `http://localhost:4173` and use **Account** from the main menu.

If Google shows `Error 401: invalid_client` or `no registered origin`, the
OAuth client in Google Cloud is missing the exact origin shown by the Account
screen. Add that exact origin, usually `http://localhost:4173`, under
**Authorized JavaScript origins**. Do not add a path like `/index.html`, and do
not use the `file://` version for Google login.

The browser never stores a Google client secret. The browser sends Google's ID
credential to `server.js`, and the server verifies the token with Google's
public keys using the same `GOOGLE_CLIENT_ID` that `start-online.bat` passes to
the server. If `server.js` is started directly, it uses the configured public
Client ID by default. Production deployments can replace the built-in verifier
with Google's official `google-auth-library`.

Signed-in progress is saved outside the game version folder by default, in
a permanent Void Limit account folder. On Windows, `start-online.bat` uses
`%APPDATA%/VoidLimit/account-data`. If the server is started without the batch
file, it uses `VOID_LIMIT_DATA_DIR` when that environment variable is set, then
falls back to `%APPDATA%/VoidLimit/account-data` on Windows or
`~/.void-limit/account-data` on Mac/Linux. The server prints the exact folder as
`Account saves: ...` when it starts.

That permanent folder contains `users.json`, `sessions.json`, `account-secret.txt`,
and `backups/`. New copies or new versions of the game reuse this same folder,
so Google account progress does not reset just because the game folder changed.
The stable `account-secret.txt` also keeps local sessions from randomly breaking
between versions. New builds also accept the old local session signature, so
accounts made before the permanent secret system should not suddenly appear
logged out just because you copied the game folder.

On startup, the server migrates old save files from earlier locations such as
`data/users.json`, `data/sessions.json`, `void-limit-account-data/users.json`,
and `outputs/void-limit-account-data/users.json`. Migration merges progress
safely: totals are added, best survival wave and max combo keep the highest
value, character play counts are added, and costumes/titles/badges are combined.
The server writes saves atomically, makes timestamped backups before writes, and
renames corrupted JSON to a `.corrupt-TIMESTAMP.json` file instead of deleting
it.

Guest progress is saved in browser `localStorage` as `guestProgress`. On sign-in,
guest progress is automatically merged into the Google account. The guest save is
removed only after the cloud merge succeeds. If cloud saving fails, the game
keeps a local fallback and the Account panel shows "Cloud save unavailable,
local save kept." Failed signed-in saves are also queued locally and retried
after the next successful sign-in or server connection. The browser also keeps a
per-account cloud backup on `localhost`; if a new version ever loads lower
account stats than that backup, the game sends only the missing progress back to
the server to repair the save without duplicating totals.

## Online battle

1. Run `start-online.bat`.
2. Open `http://localhost:4173` on the host computer.
3. Choose **Online Battle**, enter a name, and create a room.
4. Player 2 opens the same address using the host computer's local network IP,
   such as `http://192.168.1.20:4173`, then joins with the seven-character code.
5. Both players ready up. The host chooses the stage, time or **No Timer**,
   starting energy, and starts the synchronized match.

Rooms support two players only. They include lobby chat, ping indicators,
host-controlled settings, synchronized loading, reconnect protection, rematches,
and online battle statistics. When both players choose the same character, one
fighter is randomly assigned an inverted palette so mirror matches remain
readable.

Online combat uses a server-authoritative 60 Hz simulation. Clients send
timestamped input frames rather than positions, health, hits, or match results.
Local actions are predicted immediately, then reconciled against authoritative
snapshots. Remote movement is interpolated about 100 ms behind the newest server
frame for smooth motion.

The server keeps recent frame history for rollback and lag compensation. Inputs
arriving within the compensation window rewind and resimulate hits, parries,
projectile reflections, dodges, Domains, and clashes. A high-latency warning
automatically increases interpolation, and disconnected players have a
20-second reconnect window before the server awards a forfeit.

## Character selection

Every offline and online match now opens the character selection screen first.
Online selections are visible to both players and the match cannot load until
both fighters lock in.

- **Satoru Gojo**: technical defense and space control using Red, Blue, Hollow
  Purple, and Unlimited Void.
- **Ryomen Sukuna**: aggressive rushdown and counter-offense using Dismantle,
  Cleave, World Slash, and Malevolent Shrine.
- **Kinji Hakari**: high-pressure gambling brawler using Rough Cursed Punch,
  Shutter Doors, Reserve Balls, and Idle Death Gamble.
- **Hiromi Higuruma**: tactical gavel fighter using Shapeshifting Gavel,
  Gavel Hook, Giant Gavel Sentence, and Deadly Sentencing.

All fighters use the same movement and button layout. Higuruma adds clean
mid-range gavel control, pull/throw routing, and a heavy gold-impact sentence
slam. His Domain opens a courtroom trial with a charge, testimony choice,
argument choice, a short scale-of-justice verdict clash, and a cinematic verdict
that can Confiscate techniques or grant Executioner's Sword. Hakari has unique
five-hit ground and air chains, a Heat Meter, and a three-slot Domain sequence.
In online battle, Deadly Sentencing is server-authoritative: both players see the
same charge, choices, clash scores, verdict, punishment, and READY/FIGHT resume.
Idle Death Gamble allows five completed rolls. A roll only begins after two
Domain techniques: two Reserve Balls, two Shutter Doors, or one of each. The
base Jackpot chance is 1 in 239. Green keeps the chance unchanged, red
multiplies it by 3, and gold multiplies it by 6; both setup rarities multiply
together. Jackpot lasts 38 seconds with unlimited cursed energy and automatic
healing.

During Jackpot, `Q` becomes **Fever Breaker**, a launch-and-spike combo, and
`R` becomes **Gambler's Luck**, a ground-dragging throw. Both have low energy
costs and long cooldowns.

The online server uses only Node.js built-in features and does not install
packages. Windows Firewall may ask the host to allow local network access the
first time the server starts.

`start-online.bat` also sets the public Google OAuth Web Client ID and
`VOID_LIMIT_DATA_DIR`, creates the permanent account save folder if needed, and
prints the save folder path before launching `server.js`. Do not put a Google
client secret in the game files.

## Casuals

Story Mode has been replaced with **Casuals**, a custom offline fight mode. Pick
your fighter, pick the enemy fighter, choose the map from the title screen, then
set the match rules before the fight starts.

Casuals settings include enemy AI presets:

- Passive: blocks and walks a lot.
- Aggressive: rushes nonstop and punches often.
- Zoner: stays far and uses ranged moves.
- Counter Fighter: waits for mistakes and punishes.
- Domain Hunter: builds cursed energy and uses Domain fast.
- Random Maniac: unpredictable casual chaos.

You can also set starting cursed energy to 0%, 25%, 50%, 75%, or 100%; control
player and enemy Domain rules; and tune enemy HP, damage, speed, knockback
taken, and stun time.

## Stages

Choose a stage from the title screen:

- Shinjuku: ruined neon city and collapsed highways
- Jujutsu High: mountain academy courtyard
- Shibuya: rain-soaked nighttime crossing
- Kyoto Goodwill Event: forest tournament grounds

Each stage has its own lighting palette and destructible props.

## Controls

- `A` / `D`: Move
- `W`: Jump / wall jump
- `S`: Guard / perfect parry / aerial fast fall
- `Mouse 1`: Five-hit M1 chain / aerial chain
- `Mouse 2`: Heavy attack / Black Flash timing input
- `Shift`: Short dash / air dash / hit-confirm dash cancel
- `C`: Hold to charge cursed energy
- `E`, `R`, `Q`: Character special techniques
- Tap `E` for up to 0.3 seconds: Normal Red, Dismantle, or Shapeshifting Gavel
- Hold `E` longer: Charge Gojo's Red, Sukuna's Dismantle barrage, or Higuruma's giant gavel
- Sukuna `E` + `R`: Fuga when cursed energy is at least 70%
- `T`: Character Domain / advanced arena technique. Higuruma uses Deadly Sentencing.
- During Higuruma's trial: press `1`, `2`, `3`, or click an option.
- During the verdict clash: press or hold `A` / `D` to slightly push the scale.
- `A` / `D`: Alternate during clashes
- `Esc`: Pause

## Advanced combat

- Hold forward during M1 hit five for a launcher.
- Hold down during M1 hit five for a downslam.
- Jump after a launcher to continue into the aerial chain.
- M1 hits two and three can be dash-cancelled after they connect.
- Blue, Red, and Purple can special-cancel from confirmed M1 hits.
- Eligible hits briefly show an `M2 NOW` Black Flash timing prompt.
- Red/Red, Blue/Blue, Purple/power attacks, and Domain/Domain can clash.
- Domain clashes use dedicated synchronized `A`/`D` inputs, a moving advantage
  boundary, and a split-screen scene showing both competing Domain environments.
  Unlimited Void displays Gojo's raised-hand pose, Malevolent Shrine places
  Sukuna above the shrine, and Idle Death Gamble surrounds Hakari with station
  blocks and rolling numbers.
- Activating a Domain while trapped inside an active enemy Domain now starts a
  Domain Clash instead of replacing or canceling the existing Domain.
- Every playable character has 600 HP.
- Holding `C` charges cursed energy but locks movement and attacks. Releasing
  it creates a 0.2-second recovery and a one-second cooldown before charging
  can begin again.
- A projectile that reaches a perfectly timed guard is reflected toward its
  owner with the same base damage.
- Blue actively pulls its target. An enemy Red colliding with the player's
  active Blue also creates unstable Hollow Purple.
- Unlimited Void costs nothing to open, freezes its trapped opponent, and drains
  20 cursed energy per second. Malevolent Shrine drains 10 per second; guarding
  reduces its 15-damage slash ticks by half.
- The match clock pauses while a Domain is opening or active. When a Domain
  ends, its owner loses access to special techniques for five in-game seconds.
- Sukuna's World Slash costs 95 cursed energy, deals 200 damage, and can be used
  twice per match. It unlocks after five Dismantles, two Cleaves, and one
  Malevolent Shrine.
- Reserve Balls deal 30 damage and have a longer cooldown. Rough Cursed Punch
  launches an active Shutter Door, while its aerial version becomes a crater
  downkick.
- Red and Dismantle taps released within 0.3 seconds perform the normal attack.
  Longer charges wait 0.5 seconds after release and auto-fire after five seconds.
  Charged Red becomes faster, stronger, and smaller; held Dismantle fires a
  straight volley with exactly 0.2 seconds between slashes, while individual
  damage falls from 20% below normal to 70% below normal at maximum charge.
- A high-energy Cleave gains damage, range, and a longer cooldown. Double-jump
  Blue performs a pull-and-downkick finisher. Single-jump Dismantle cuts straight
  down beneath Sukuna; after the double jump it auto-aims at the opponent.
- Fuga combines Dismantle and Cleave at 70 or more cursed energy. Sukuna forms
  the flame arrow while invulnerable and immobile; its explosion permanently
  burns the struck fighter.
- Online players receive the same Domain backgrounds, projectiles, Hollow
  Purple instability, Shrine slashes, and cinematic combat effects.
- If unstable Hollow Purple collapses online, both clients see the same
  explosion and both fighters keep a character-specific burned appearance for
  the rest of the match. The old screen-line and expanding-circle overlay is
  not used for this explosion.

## Hollow Purple

Hollow Purple cannot be cast directly. Create and fire it with this sequence:

1. Press `R` to cast Blue.
2. While Blue is active, press `E` so Red collides with the Blue sphere.
3. The fusion creates an unstable Hollow Purple with a short countdown.
4. Press `Q` before the timer expires to compress and fire it.

If the timer expires, the sphere explodes and damages both fighters. Gojo becomes
Burnt Out: movement and energy regeneration are reduced, his sprite becomes
charred, and Red, Blue, and Domain Expansion are temporarily disabled.

The generated arena artwork is original and is used as a parallax backdrop.

Win Casuals to unlock the Snowfall costume. Clear Domain Use to unlock
Eclipse. Unlocks persist in browser storage.
