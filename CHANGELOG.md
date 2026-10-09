# DragonMineZ v2.2 — Changelog

Everything that changed from **v2.1.3** to **v2.2**.

---

## 🌍 World & Exploration

* Added the Demon Realm (Daima): a new dimension with three stacked Demon Worlds (Third, Second and First) linked by giant tunnels with Shields of Light, reached by Space Pod after Daima Saga quest 3
* Demon Realm: added the Sea of Darkness (blinds you and deals 25% of your max health per hit), Makai, Adobe, Demon Rock and Turquoise Rock building blocks, Gas Vents, Makai Agave and Bush, Majilite Ore, and Makai soil that can be tilled for farming
* Added Demon villages with Demon Realm Villagers (Medi-Bug traders) and a Time Patroller who sells maps to the Tamagami lairs
* Added Gomah Soldier patrols around Demon villages and Gomah Camps on every Demon World
* Reworked the Otherworld: new terrain with a cloud realm, an upper tournament deck and Hell below, a new sky, and new spots for King Kai, Yemma and Baba
* Added Grand Kai, who sends you to the Otherworld Tournament grounds
* Added Hell: Hell Ground, Stone and Deepstone terrain with crystal spikes, bone spines, thorn balls and floating candy orbs, Red and Blue Ogres, a Hell Ogre quest NPC, and Mini Janemba stampedes if you stay too long
* New structures: Fortuneteller Baba's Palace, the Tree of Might, the Big Gete Star, Saiyan Craters, Namekian Ruins, Demon villages and Gomah Camps
* Added Gete Robot attacks on Namekian villages and Metal Cooler patrols around the Big Gete Star
* New treasure maps: Baba's Palace and Buu's House (Capsule Corp Assistant), Big Gete Star (Namekian Traders), the three Tamagami lairs and Gomah's Horn Cradle (Time Patroller); maps to structures that don't exist yet now show as out of stock instead of disappearing
* New Space Pod destination: the Demon Realm
* Huge structures (Tree of Might, Big Gete Star) are added to existing worlds gradually and never overwrite chunks players have lived in for over an hour
* Tournament arenas are protected from building, explosions and mob griefing, and Baba's Palace from ki griefing
* Piccolo's House now spawns in plains, and Gero's Lab in rocky biomes or mountains
* Story structures (the houses of Goku, Roshi, Buu, Piccolo and Yamcha, Baba's Palace, Kami's Lookout, the Cell Arena, Vegeta's Pod, Trunks' and Frieza's ships, the Grand Elder's House, Old Kai's Pillar and the Time Chamber) now fit the terrain they spawn on: no more square cuts into hills or walls of filler blocks, Frieza's Ship stands on its legs and the Time Chamber no longer sits a block too high
* Structures pick better spots: DMZ checks the biome, water and slope over the whole footprint before placing them, and /dmzlocate now points at the structure itself
* Chi-Chi now lives in Goku's House, also in houses that were already generated
* Added Buu's House, home of Majin Buu, in plains biomes, and Gomah's Horn Cradle, a floating island caged by giant horns above the First Demon World
* Reworked wild enemy spawning: Bandits, the Red Ribbon Army, Sabertooth Tigers, Frieza's Soldiers and Mini Buus have their own mob cap, separate from vanilla monsters, and spawn on the surface under open sky, day or night, away from light; no more spawns in caves, while the Red Ribbon Tower keeps its indoor garrison
* Smaller wild enemy groups: Red Ribbon soldiers 1–3, robots alone, Sabertooth Tigers and Bandits 1–2
* Added translations for dimension and biome names

## ⚔️ World Bosses, Raids & Tournaments

* Added World Bosses: Janemba (Hell), Turles (Tree of Might), Metal Cooler Core (Big Gete Star), Tamagami Number 3, 2 and 1 and Gomah (Demon Realm); they respawn after an hour, and the Tamagamis drop Dragon Balls
* Gomah's Demon Eye grows up to 5 stacks (bigger, stronger, new moves) and turns him into the Demon King with a Demon Eye Eruption; 3 hits from behind knock it loose, and he can drop the Demon Eye
* Every Tamagami has its own moveset (meteors, pillars, cyclones, gales, counter stances, flash cuts…), and missing a move leaves them exposed to 25% more damage
* Metal Cooler Core can't be damaged while charging the Supernova, and its guardians and copies heal it meanwhile
* World Bosses can Zanzoken on any hit, and their fights have their own music
* New lairs for every World Boss, plus /dmzworldboss locate (it tells you where to explore if a lair hasn't generated yet)
* World Boss fights: shared contribution ranking (damage, mitigation, damage taken and healing) with a HUD panel, ranked rewards and a results screen; you get knocked out instead of dying, with 3 lives and an ally Revive technique
* World Bosses can teach techniques: Supernova (Metal Cooler Core), Kill Driver and Meteor Burst (Turles), Dimensional Warp (Janemba)
* Added the Tamagami Sword, Tamagami Trident and Tamagami Hammer (Tamagami drops)
* Reworked raids: Saiyan Assault (Earth, with Oozaru transformations), a reworked Frieza's Invasion (Namek, from Cui to the Ginyu Force) and the new Gomah's Army (Demon Realm); start them by killing the scout at a raid site, with an omen, boss bar, dormant bosses, party participants, a leash countdown, rewards and an alignment penalty on defeat
* Added Tournaments: Fortuneteller Baba's Tournament (Gauntlet), The Cell Games (lethal Bracket) and The Otherworld Tournament (Bracket), solo or as a party, with PvP bouts, a rules screen, Ready checks, a bracket screen, TP and alignment rewards, and cooldowns

## 📖 Story & Quests

* Added the Classic Saga (52 quests): Kid Goku's adventures, from the Pilaf gang and the Red Ribbon Army to Fortuneteller Baba's fighters, King Piccolo and three World Martial Arts Tournaments; it is now the first saga
* Added the GT Saga (46 quests): the Black Star Dragon Ball hunt, Baby, Super 17 and the Shadow Dragons up to Omega Shenron and Super Saiyan 4 Gogeta
* Added the Daima Saga (17 quests): Gomah's wish, the three Demon Worlds, Glorio, the Tamagamis, Majin Kuu and Duu, and King Gomah
* Expanded the Saiyan Saga from 8 to 16 quests, and added 20 new quests to the Frieza, Android and Buu sagas (the Grand Elder, Nail, Porunga, the heart virus, Android 16, the Cell Games, Videl, Gotenks, Ultimate Gohan, Vegetto, the Spirit Bomb plan and more)
* Added 37 new side quests
* Added saga title cards: "A New Saga Begins" appears for you and your party when a saga starts
* New quest objectives: Spar (non-lethal duel), Deliver (hand items to an NPC), Survive Waves, Escort and Checkpoint Race
* Added repeatable quests (with a cooldown), daily quests and timed quests; quests can now fail (time out, escort killed, party wiped) and be restarted
* Added a waypoint compass for location, escort and checkpoint objectives
* Saga fights can now set the stats of an enemy's next form, or stop an enemy from transforming
* Story enemy AI now follows your difficulty (Easy → Novice, Normal → Smart, Hard → Elite, Expert for final bosses on Hard)
* Added NPC dialogue: branching conversations with masters, editable as world JSON, with conditions, alignment/TP/command actions and quest hand-off
* Added %placeholders% in quest and dialogue text (%player%, %race%, %class%, %level%, %alignment%, %deaths%, %form%, %dimension%)
* Added Fortuneteller Baba's temporary revive: dead players can "borrow time" and walk the living world as a spirit; a lethal hit knocks you out instead, and the timer drains faster while transformed, in harsher dimensions and with every reuse (optional hardcore mode)
* Dead players in the Otherworld don't get hungry and earn double TP
* Reworked the Quest and Notifications HUD
* Reworked quest rewards: saga and side quests now give Attributes, half as Attribute Points and half as the TP those points cost you right now, so rewards keep their value as your stats get pricier
* Legendary forms are now unlocked by Broly's Second Coming, Giant Bio-Broly and Super Hildegarn (after the GT or Daima saga)
* Rebalanced every saga, the movies and side quests to fit the new form curve
* NPC quest lists are sorted in story order, and completed quests stay visible

## 🧬 Races, Forms & Character

* Added the Glind race: an ancient lilac-skinned race with male and female models, hair and ears, Super forms (Buffed, Out of Control, Super, Absorption, True Form), Legendary forms (Transcended, Dark King, Time Power: Dark King, Time Power: Realm of Light) and a fully passive racial skill (Divine Ki, Celestial Body, Divine Punishment, Light and Darkness)
* Added the Unversed class: balanced stats and the Resonance passive (ki attacks empower your next melee hits or Strike, and melee hits empower your next ki attack)
* Reworked every racial skill into several parts:
  * Human: Blood-Fueled Ki, Fast Learner and Adrenaline; Androids get Android Core and the new Absorption Barrier
  * Saiyan: a new Zenkai on lethal blows, and Limitless Power
  * Namekian: Assimilation (with accept/reject requests), Regeneration and Water Affinity
  * Frost Demon: Prodigious Strength, Evolutionary Mastery, Hardened Body and Power Reserve
  * Bio-Android: Vital Drain, Self-Destruct and Summon Cell Jr., depending on your form
  * Majin: Absorption with ejectable slots, Sweet Tooth and Healing Magic
* Removed the Majin self-revive
* Race selection now shows every racial skill
* Added False Super Saiyan: a hidden rage form for Saiyans that triggers at low health and lasts while its rage meter holds
* Forms can now require a saga quest to be bought, following the story (level requisites are also available, off by default); sagas no longer require a level
* Rebalanced transformations: every race form is about 15% stronger, each race's top tier (SSJ 4, Super Namekian, Fifth Form, Ultra Majin, Ultra Perfect, Solaris, True Form) gets an extra +1.0, and form upkeep was reworked: higher base drains for every form and Kaioken tier, mastery now discounts the whole upkeep, and your base offense (not the form's multipliers) only raises it once it passes 5× your max Ki
* Rebalanced mastery: 0.025% per hit and 0.004% passive every 5 seconds; Ultimate charges with the mastery of the form it copies and never copies a top-tier form
* Frost Demons no longer drop below Final Form when descending or running out of energy
* Smoother form transitions: while charging a transformation your character gradually takes on the new form's colors, size (hitbox included) and body model, and smoothly morphs back when powering down
* Reworked Mutants: instead of permanent Legendary access, they fill a rage meter in combat and borrow a Legendary form while it's full, at the power of their best form +0.5 (capped at the Legendary form)
* Legendary groups now show their own names (Mutant, Artificial, Bio-Corruption, Demon); updated looks for several forms (Super Saiyan 4, Super Saiyan Grade 3, Bio-Android and Frost Demon forms, and more)
* Added Beetle (Medi-Bug) fusion: eat a matching pair within 30 seconds to fuse with any race
* Fusion Dance: dancers within 8 blocks line up automatically so the full dance always plays; both must be in the same form, and the fusion keeps it
* Reworked fusions: fused players share skills, techniques and masteries, cross-race fusions can use the partner's forms, and fusions now inherit the look of both players (two-tone hair, tails, horns, antennae, wings…)
* Reworked Vitality and Defense: health and flat defense per point now grow on a curve, up to 4× the class scaling
* Rebalanced damage mitigation: the reduction cap went from 75% to 88% (93% with enchantments), with stronger adaptive mitigation against small hits
* Added the Speed system: Resistance raises your Speed (up to 3× movement speed and step assist)
* Max stat value raised to 1,000,000; Training Points are now stored with full precision
* New TP boosts: ×2 while dead in the Otherworld, Kami's Blessing from Dende (×1.2 for 5 minutes), Hero of the World after a raid victory (+25% for 10 minutes), and TP from training minigames
* Party TP sharing now requires the earner to know Instant Transmission
* The progression TP bonus now goes up to +75% (was +50%) and is reached at the stat cost of level 10,000
* Stamina regeneration now grows with both VIT and RES
* Improved the Paladin passive: redirected damage is reduced by the Paladin's defense, never takes them below 1 HP, and no longer heals them
* Improved Dynamic Growth: practising a stat also gives 50% of the XP to its linked stat (STR/SKP, RES/VIT, PWR/ENE), and stat points earned through practice no longer raise the TP cost of buying stats
* Reworked the Hair Editor: a strand-based, Blockbench-style editor with inspector, outliner, per-segment edits, mirroring, physics preview, undo/redo and a new Super Saiyan 4 hair slot
* New Hair Editor features: presets, global hair color, better import/export, hide or drag the body, and segment edits that carry over to the next segments; old hair codes still import, and the Hair Salon website has its own button
* Added Auto-generate to the Hair Editor: it builds your Super Saiyan, SSJ 2, SSJ 3 and SSJ 4 hair from your Base style (all of them or one slot at a time)
* Updated the hair presets: ten of them were redrawn (a new Raditz style among them), and several come with their own Super Saiyan 4 hair
* Added per-pixel painting for eyes, eyebrows, hair and custom tattoos (64 resolution, or 128 and 256 as a Patreon benefit)
* Reworked character customization: tabbed preview grids for body, hair, eyes, face and tattoos, a transformation preview, a class stats and passives panel, and interactive tutorials
* Every race can now use the Human/Saiyan eyes, noses and mouths
* Male Majins can now have hair, and Bio-Androids have 6 body types (up from 3)

## 🥋 Skills, Techniques & Combat

* New ki techniques: Heat Dome Attack, Hellzone Grenade, Dodon Ray, Tri-Beam, Neo Tri-Beam, Assault Rain, Blaster Meteor, Mouth Blast and Kill Driver
* New strike techniques: Spirit Breaking Cannon, Shining Sword Attack (needs the Brave Sword), Oozaru Slam, Gum Punch, Blue Hurricane, Grab Throw, Meteor Combo, Meteor Burst, Dimensional Fist and Dimensional Slash
* New Evasion Techniques category: Afterimage, Solar Flare (moved here), Rage Scream, Sleep Recovery and Dimensional Warp
* Reworked Soul Punisher, now also used by NPCs
* Oozaru loadout: as Oozaru or Golden Oozaru, your first three slots become Mouth Blast, Oozaru Slam and Rage Scream
* Added Ki Surge: charging at full Ki releases a Ki Burst that pushes back weaker enemies; keep charging to enter a Ki Surge with a damaging burst and boosted ki damage, ki speed, movement, flight and attack speed
* Ki charging is now interrupted by hits and deflects arrows and other non-ki projectiles
* Ki attacks (except Small, Medium and Giant Ball) can now be released before reaching full charge
* Ki attack sizes now grow with Ki Power, with bigger caps while transformed
* Reworked beam clashes: a timing meter (PERFECT / GOOD / MISS), stat-based push, and the loser is left exhausted; firing beams destroy smaller ki attacks
* Reworked the Technique Creator: a two-step screen with a live in-world preview of your attack for every ki type, an orbit/zoom camera, and a full color picker (hue, saturation, brightness or hex) for the core, border and outline
* Added a passive melee dodge for players with Meditation; perfect evasion now has a 1.5 s cooldown
* Reworked melee timing: every attack has a short windup synced with its animation, checked by the server against the real hitbox and line of sight; other players see your swing as it starts, and blocking cancels it
* Beam steering is now smooth and capped at 60° per second
* Reworked terrain destruction from ki attacks: smoother on performance and with debris; Disk attacks and Dimensional Slash cut through terrain
* Added damage-scaled knockback: heavily mitigated hits push less, heavy hits push much harder
* Added a global strike attack cooldown, so strike attacks can't be chained
* Parrying a strike attack now counters it; missing a strike refunds part of its Ki and halves its cooldown
* 0% Power Release hides you from Ki Sense
* Reworked the Power Pole: its own 3-hit combo with a 360° spin, faster swings, and the pole extends with each swing
* Reworked enemy AI: enemies decide in real time, read your guard, dodge and sidestep ki, flank and focus as a group, punish you while you charge or transform, and use ki barriers; four AI tiers (Novice, Smart, Elite, Expert) and per-character Zanzoken levels
* Hitting a giant enemy (Hirudegarn, Slug, Janemba…) counts once per swing, no matter how many of its body parts you touch
* Dinosaurs, Sabertooth Tigers, the Red Ribbon Army, Bandits, Flying Dinosaurs and Namekian Warriors use the new combat AI and alert their pack; animals flee when badly hurt
* New status effects: Adrenaline, Self-Destruct cooldown, Kami's Blessing, Medi-Bug Shell, Emperor's Wrath, Hero of the World, and the plant buffs

## 🧙 Masters, Minigames & NPCs

* New masters: Fortuneteller Baba at her palace on Earth (teaches Ki Control and Meditation, and hosts a tournament) and Majin Buu at Buu's House
* Reworked the NPC dialogue: masters and quest NPCs now open one menu with all their options (Quests, Skills, Train, services, Tournament) with a live portrait of the NPC, typewriter text and keyboard controls
* NPC services no longer close the screen: locked options show the reason in a tooltip, and cooldowns (Senzu Beans, Kami's Blessing, Baba's revive, repeatable quests) show a live countdown
* Quest givers now also list their locked quests (with what's missing) and repeatable quests on cooldown; quests can be accepted and turned in without leaving the dialogue
* Masters with an alignment requirement now always talk to you, but lock Skills, Train and their new quests until your alignment fits
* Every master now has several greeting lines, plus cold lines when they dislike your alignment; Toribot got new easter egg lines
* Masters teach new techniques: Afterimage (Roshi, Krillin, Cell), Hellzone Grenade (Piccolo), Heat Dome Attack and Shining Sword Attack (Trunks), Spirit Breaking Cannon (Vegeta); most masters now teach Ki Control, and Instant Transmission moved from Frieza to Cell
* Dende now offers Kami's Blessing to good-aligned players
* Reworked every minigame, now verified by the server: Control is a ki-orb balancing game, Shadow Boxing a typing combo game, and Gravity a pod flight through rock pillars
* The Rhythm minigame is now a four-lane highway with 4 difficulties, latency calibration, and auto-mapping for any music disc
* Minigames are learned by playing them 3 times with their master, and replaying one at its master gives a +25% mentor bonus
* New creatures: Giant Fish (hunts swimmers) and Giant Turtle (drops Turtle Scales)
* New hostile mobs: Red and Blue Ogres, the Mini Janemba stampede, Gete Robots and Gomah's soldiers
* New NPCs: Demon Realm Villagers, Time Patrollers, the Hell Ogre, Grand Kai and the Otherworld Tournament Announcer
* New saga characters with their own models and textures, including the whole Classic Saga cast (Kid Goku, Bandit Yamcha, Jackie Chun, the Red Ribbon Army, Tao Pai Pai, King Piccolo and more), the GT cast (Pan, Uub, Baby, Super 17, the Shadow Dragons, Omega Shenron and more) and the Daima cast (Glorio, Majin Kuu and Duu, the Tamagamis, Gomah)
* New Gogeta (Super Saiyan) and Gogeta (Super Saiyan 4) models
* Updated models and textures for many existing characters: Goku, Gohan (kid, teen, adult and future), Vegeta, Trunks, Future Trunks, Goten, Piccolo, Videl, Chi-Chi, Androids 17 and 18, Janemba, Turles and more, plus the Goku, Piccolo, Trunks, King Kai and Old Kai masters
* Reworked the models and textures of Raditz, Nappa, Zarbon, Dodoria, Cui and the Ginyu Force

## 🎒 Items & Gear

* Added farming: Namek Moss and six stat crops (Oozaru Root, Katchin Sprout, Meteor Flower, Aura Lily, Hermit's Fern and Kaioshin Fruit) that give short stat buffs, plus the Zenkai Lotus, which clears negative effects and combat cooldowns
* Added Senzu Bean crops: Health, Ki and Stamina Senzu Beans with their own seeds; one of each plus Namek Moss makes 3 regular Senzu Beans
* Added the Curative Flask (brew a Water Bottle with Namek Moss)
* Stat capsules are now craftable from crops, a Curative Flask and the new Empty Capsule
* Added the Mastery Capsule: +5 mastery to your active transformation
* Added the Medi-Bugs: Ant (restores 85% of health, ki and stamina), Rhino (30% less damage for 45 s), Worm (more form mastery for 5 minutes) and the Beetle pair (fusion)
* Added Turtle Scale, Majilite, and Giant Fish and Giant Turtle meat
* Added a brewing recipe for Heart Medicine: a Senzu Bean on any Potion of Regeneration
* Added the Demon Eye (Gomah drop) and the Sacred Water (×1.1 to all stats, reward of Korin's quest The Sacred Water)
* Added the Senzu Bag: carries up to 64 Senzu Beans of any color in one slot; Shift + right-click eats a bean straight from it
* Added the Pattern Station: a new crafting table for armor patterns, with JEI support
* New armors: Taiyou Gi, Brightly's Regular Wear and Time Patrol (Trunks Xeno)
* Removed the Gete Smithing Template

## ✨ Visuals & Animations

* Added 3D auras (Smooth, Sparking and, for the Glind race only, God) with a flying trail, selectable in character creation
* Reworked 2D auras: they now face the camera, scale with your Power Release and leave a trail while flying
* Added an "aura border" flame effect for supervillains and players
* Reworked outlines: now smoother and with a blooming effect, and NPCs can have outlines too
* Added a bloom effect to auras and ki attacks
* Dead NPCs now wear a halo
* Reworked lightning effects: new lightning for forms and techniques, new Frost Demon lightning colors and hidden-power sparks
* Reworked ki waves and ki balls, a better Kamehameha cast, and new strike attack VFX
* Added trails for the Flying Nimbus and small ki balls
* New animations: ki attacks, predefined techniques, stun, Porunga and dinosaurs; saga characters now use the player's strike and evasion animations
* Reworked body textures with colored shadows, also on noses, mouths and race parts
* Saiyan tails now have shading like the hair
* New body models: Bio-Android forms, Frost Demon forms, buffed bodies, and the Oozaru model with new Oozaru hair
* New Bio-Android passive and self-destruct effects
* Improved hair colors: shading now shifts hue based on the hair's shape and length
* Reworked hair physics and hair collisions
* Improved how Search Fly and the Over Shoulder camera feel; high flight levels now descend and slow down more smoothly
* Improved the third-person crosshair: it glides smoothly to where your attacks will land and softly locks onto hostile targets in reach

## 🖥️ HUD & Interface

* Reworked the HUD: a new HUD Editor to move, resize, mirror and hide every element, four HUD styles (Xenoverse, Modern, Compact and Vanilla), animated bars, and a shareable hud_layout.json
* New HUD animations: a shine across the bars, a ki ripple that speeds up while charging, a heartbeat below 25% health, smooth health colors and ki bars in your ki color; the Modern style got a metallic look with segmented bars
* Reworked the Ki Sense display: sensed beings get a panel above their head with health (plus ki and stamina for players), Battle Power and damage taken
* New HUD elements: a notifications stack (quest notices, party invites, update alerts and the tracked quest), Power Reserve and Rage meters, a party panel, technique hotbar rows, and Baba timer and World Boss contribution panels; the scouter readout can now be placed too
* Added party markers: a pin with each ally's face over their head; point at one to see their name and distance
* Reworked every screen, with tutorials for almost every one
* Reworked the Wishes screen: left-click to pick, right-click to remove, numbered slots, and an in-screen target picker for revive wishes
* New flight options in the Utility Menu: switch Search/Combat Fly, cap your flight speed (5% to 100%) and a Mode Lock that returns you to your chosen mode; Flight Speed and Limit Release also work with the mouse wheel
* New icons for every Utility Menu entry
* Menu panels keep their pixel-art frame at any size
* The Stats screen now shows the real costs charged by the server (stat costs, stamina regen and per-hit cost, form drains)
* Numbers across the UI now use a compact, easier-to-read format
* Scouters, Pothala Earrings and Weights now work in the cosmetic Curios slots
* New client options: Party Markers, Tutorials, Flight Turn Sensitivity, Rhythm audio offset, 3D aura style and type, enemy 3D aura style, hair physics quality, Reserve First Hotbar Slot and Ki Sound Volume
* Shadow Boxing follows your keyboard layout (AZERTY, QWERTZ…), and the Rhythm lanes show your keyboard's keys
* Lots of QoL changes on texts, scrolls and displays
* The "update available" notice now shows in the notifications HUD

## 🐉 Dragon Balls & Wishes

* Dragon summons turn the sky into a starry night (visual only), gathered Dragon Balls glow and chime, and dragons fade out in a white flash
* New Shenron and Porunga models
* The Training Points wishes are now Power Boost wishes (×100 Attributes from Shenron, ×75 from Porunga)
* Added revival wishes: Shenron revives up to 3 dead players, Porunga 1 per wish
* Added a "repeatable" option for wishes, to stop the same wish being picked twice in one summon
* Improved Dragon Ball generation, tracking and syncing: balls are tracked through any placement or removal, lost balls respawn, extra copies are topped up when the copies setting grows, and an unused dragon leaves after 10 minutes and rescatters its balls
* Addon Dragon Ball sets can use any number of stars and the new natural_spawn key
* Porunga's Pothala wishes now grant a full pair of earrings with a world-unique ID

## ⚙️ Configs & Commands

* Raids and tournaments are now editable JSON files in config/dragonminez/raids/ and config/dragonminez/tournaments/ (custom raids supported)
* New world-save folder <world>/dragonminez/dialogues/ for NPC dialogue trees
* The HUD layout moved from general-user.json to its own hud_layout.json (old HUD keys are migrated automatically)
* general-server.json: racialSkills is now split into one section per race, including the new Glind (old flat keys are migrated automatically)
* general-server.json: new worldBoss, falseSuperSaiyan, mutant.rage and hair sections; new keys for Baba's temporary revive, the Otherworld TP boost, Kami's Blessing, Sacred Water and Demon Eye, form requisites, party markers and the Vitality/Defense curve knees
* general-server.json: new TRAINING source and OTHERWORLD boost in tpGainBoosts; new progressionReferenceLevel, attributeRewardPointRatio, mutant.rageBorrowedFormBonus and pixelTattooPaintingEnabled (turns custom tattoos off) keys; the default structure max distance from spawn is now 10,000
* combat.json: new keys for the Speed system, passive dodge, knockback, ki charging, Ki Surge and the global strike cooldown
* dynamicGrowth: new linkedStatXpShare and growthStatsCountForTpCost keys
* skills.json: new evasionSkills list; techniques.json gained an EvasionAttacks section and ki attack size caps
* Race and form configs: new 3D aura options (auraType3D, aura3DStyle), slimBodyTypes, hideTail, furUsesHairColor, Otherworld timer drains, levelRequisite and sagaRequisite, and VIT_scaling_max / DEF_scaling_max in stats.json
* The max weight each master can give you is now configurable
* Improved JSON and database player storage: logins wait for the pending logout save, slow loads are never discarded, failed loads are retried, and progression is locked until your data has loaded
* New commands: /dmzworldboss, /dmztournament, /dmzraid, /dmzminigame, /dmzdragonballs and /dmzracial reply
* New command options: /dmztech add|remove all, /dmzskill set|add|remove all, /dmzstats max, /dmzforms all; /dmzlocate now also finds the Otherworld Tournament
* /dmzreload story now also reloads NPC dialogue
* New quest reward types ATTRIBUTES and ATTRIBUTE_POINTS, and wish types attributes and attributepoints
* /dmzworldboss tp, reset and ready default to the nearest lair, and reset also restores the Tree of Might, Big Gete Star and Horn Cradle
* Gamerule: allowBuildingInArenaStructures
* New /dmzstructure here|npcs command (permission dragonminez:dmzstructure) to read structure-local coordinates and check structure NPCs
* New datapack folder data/<namespace>/structure_npcs/ to place NPCs inside DMZ structures without editing their .nbt files
* general-server.json: structureMinDistanceFromSpawn and structureMinDistanceBetween now default to 500 (were 0 and 250)

## 🧩 Add-on API & Compatibility

* Added QuestObjectiveRegistry and QuestRewardRegistry so addons can add their own quest objective and reward types
* Added DMZTextPlaceholders so addons can add their own %placeholders%
* New events: PlayerDamageMitigatedEvent and BarrierAbsorbEvent; FusionEvent now covers Beetle fusion, and QuestFailEvent has the new TIME_EXPIRED and ESCORT_FAILED reasons
* Added Apotheosis compatibility: the Kikono Station keeps an item's rarity, affixes and sockets
* Added Lukas' Weapon Leveling compatibility: the Kikono Station keeps a weapon's level and progress
* Live Crowdin translations are now always on (turn them off with -Ddmz.crowdin.enabled=false)
* Added more than 1,600 new translation strings

## 🔧 Fixes

* Fixed a lot of exploits, dupes and client/server desyncs (packets, rewards, wishes and dialogue are now validated by the server)
* Fixed gravity rooms not working on dedicated servers
* Fixed modified clients being able to change their appearance at any time: appearance changes are only accepted at character creation, with a Re-Customize wish or (hair) at Mr. Popo, and every value is checked by the server
* Fixed every player cooldown and duration (dash, techniques, knockdowns, Senzu gift, racial abilities…) lasting only half of its configured value
* Fixed skills being purchasable from anywhere: buying now requires being near a master that offers the skill
* Fixed %player% in command wishes with unusual player names
* Fixed dragons not rescattering their balls when killed, and Dragon Balls staying tracked after being removed
