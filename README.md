# Zen's Arcade 🎮

Games designed by Zen and built with Muse. This repo is separate from Zen's
learning apps (`red00013/zen`) so experiments here never break those.

Play online: https://red00013.github.io/zen-arcade/

## Games

- **Cube Clash: Showdown** (`showdown/`) — an original top-down arena battler.
  **112 characters** (2 BLAST 💥, 15 Legendary 👑, 30 Mythic 🔥, 25 Epic 💜, 40 Super Rare 💙),
  each with its own weapon class, Super, and special attack feature
  (🔥 Burn, ❄️ Frost, ⚡ Chain Shock, 🩸 Drain, 🎯 Critical, 🧲 Cube Magnet…). 10 fighters (you + 9 bots), smash
  crates for power cubes, hide in bushes, stay out of the closing ring of
  fire, last one standing wins. Pick characters by rarity filter or search. You start with 8 characters and
  earn ⭐ Stars every match to unlock the rest (Super Rare 20, Epic 50,
  Mythic 110, Legendary 250); winning a match earns a 🎁 Mystery Box (lose and there's no box!) — inside
  can be a ⬆️ level-up for a random character you own (max Level 10, +7% HP
  and damage per level), a brand-new character, or a ⭐ Star jackpot.
  Progress is saved on the device.
  - 📱 iPad/phone: left thumb moves, right thumb aims & shoots, ⭐ button = Super
  - 💻 Computer: WASD/arrows + mouse, SPACE or E = Super
  - Five modes: Showdown (ring of fire), Team Battle 3v3 (first to 10 KOs,
    respawns), Gem Grab 3v3 (gems pop into random places; first team to hold
    15 gems starts the countdown), Boss Fight (you + 2 teammates vs a giant
    boss, 12 shared lives), and Soccer 3v3 (dribble and kick the ball into
    the goal, first to 2 goals; big words only for the scorer)
  - 144 randomized battlefields (12 worlds × 12 layouts), a new one every
    match, named by a banner at the start
  - Background music: an original phonk song loop like NO BATIDÃO by ZXKAI &
    slxughter (130 BPM, F minor), plus a NO BATIDÃO ▶ button linking to the
    real song on Spotify
  - A realistic 3D arena: ponds that slow you down, trees, rocks,
    dirt paths, muzzle flash, recoil, stepping feet and shadows; characters
    face the way they walk (and the way they aim when shooting)
  - 10 weapon classes (sniper, bomb lobber, spray, cannon…) and 8 Supers
    (Star Fan, Bubble Shield, Giant Mode, Meteor Rain…)

- **Dot Duo** (`dots/`) — a draw-and-physics puzzle game like Brain Dots.
  Draw bridges, ramps and slides with your finger or mouse to bring the blue
  dot and pink dot together. 12 levels, stars to collect, undo/clear/restart,
  progress saved on the device.

## How a new game gets added

1. Zen designs it (hero, weapon, Super, map, rules).
2. We build it as plain HTML/CSS/JavaScript in its own folder here —
   no build step, so GitHub Pages serves it as-is.
3. Zen playtests, we tune what's too hard/easy/boring, repeat.
