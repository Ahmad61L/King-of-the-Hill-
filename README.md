# Qevn KOTH 1.0.0 (Minecraft 26.3, Fabric, server-side)

**Status: source code. Not yet compiled against Minecraft or tested in game.**

## Build the JAR (no software needed, works from a phone browser)
1. Create a GitHub repository and upload the *contents* of this folder, including `.github`
   (GitHub's upload page may skip hidden folders; if so use "Add file > Create new file",
   name it `.github/workflows/build.yml` and paste the file).
2. Open the Actions tab and wait for "Build Qevn KOTH".
3. Green run: download the `qevn-koth-1.0.0` artifact (a zip containing the JAR).
   Red run: copy the error lines and send them back for fixing.

On a PC with JDK 25 you can instead run `./gradlew build`; the JAR appears in `build/libs/`.

## Install
1. Back up the world.
2. Server needs Java 25, Fabric Loader 0.20.1 and Fabric API 0.170.0+26.3.
3. Put `qevn-koth-1.0.0.jar` and Fabric API in `mods/`, then restart.
4. Players need nothing. Bedrock players join through your Geyser/Floodgate setup.

## Set up
1. Hold an item: `/qevn wand`
2. Left-click the hilltop (centre), right-click a point on the edge.
   Bedrock/touch fallback: stand there and use `/qevn pos1`, `/qevn pos2`.
3. `/qevn height 10`, `/qevn time 600`
4. Hold each reward, run `/qevn reward`, click the red or green middle slot.
5. `/qevn start`

## Commands
Admin (op level 2+ or listed in config): wand, pos1, pos2, time, radius, height, reward, start,
stop, status, reset, overtime, restart, countdown.
Everyone: `/qevn hof|top|stats`, `/event reward|claim|hof|top|stats`.

## Rules worth knowing
- Creative and spectator players cannot capture or score.
- The same killer/victim pair counts once per 30 s (anti-farming).
- Overtime defaults to 300 s, then a tie is declared. `/qevn overtime 0` = no limit.
- Kill ties give no reward unless `killTieBreaker` is `"points"`.
- Rewards are copies of the item you showed; you keep the original.
- Full inventory: the reward is held until `/event claim`.
- A server restart cancels a running event. `/qevn stop` also pauses auto restart.
- Height is measured both up and down from the centre block.

## Config: `config/qevn_koth.json` (restart after editing)
`extraAdminUuids`, `killTieBreaker` ("none"/"points"), `comebackGapPoints`, `repeatKillCooldownSeconds`.
Saved data: `<world>/qevn_koth/data.json`.

## Geyser / Bedrock
- The champion crown is a gold particle ring, since Bedrock does not show the glowing outline.
- Particle size, firework shapes, chat centring and title timing can look slightly different.
- Item lore and custom enchantment data are saved exactly; Bedrock tooltips may display them differently.
- Fireworks launch during the first 3 seconds; the last sparks fade a moment later.

## Test checklist (before using on the live SMP)
Two accounts (one Bedrock): wand does not break blocks; contested pauses; kills count; GUI items
cannot be taken (try shift-click, drag, number keys); fireworks cause no damage (stand next to an
armor stand); full-inventory claim; restart keeps rewards.
