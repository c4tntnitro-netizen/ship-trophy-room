# Hall of Triumph changelog

## 2.5.7 Chinese editions, pre-beta 2 - 2026-12-16

- Corrects older dialogue in both Chinese editions against the English text, including options that said the wrong thing, such as "Remain in Gan Eden" and the "Leave" option at the Shrouded Substrate briefing.
- Uses one name per term across dialogue, quests, and tooltips: the Hall of Triumph, Coronal Hypershunts, the Power Transit Gate, Pathers, the Collapse, credits, flux, hullmods, Cherubim, and Lahat Haharev.
- Matches the built-in hullmod names in Awe's bonus list to the names used by the Simplified Chinese game localization, with Traditional equivalents.
- Adds the settled terms to the localization glossary so the translation check enforces them, and stops that check from counting a sentence-ending period as part of a number.
- These translations have not been reviewed by a fluent speaker or tested in-game.

## 2.5.7 Chinese editions, pre-beta 1 - 2026-12-15

- Rebases the Simplified (`zh-Hans-CN`) and Traditional (`zh-Hant-TW`) Chinese editions from 2.0.0 onto 2.5.7.
- Translates the dialogue, interface, and settings text added or changed since 2.0.0, including the pristine Kite conversation, Isa's recruitment and Hall-completion scenes, the Ship Gallery, and the preservation stipend.
- Moves Isa's sensor-profile and burn-level bonus labels and the monthly story-point message into the localizable strings file.
- These translations have not been reviewed by a fluent speaker or tested in-game.

## 2.5.7 Beta - 2026-12-13

- Adds update checking through Version Checker and LunaLib.
- Uses the Awe artwork as the mod icon in LunaLib.

## 2.5.6 Beta - 2026-11-19

- Fixes the A Borrowed Name hypershunt blockades (the Pather Order of Sanguinius and the Tiger Shark Raiders) opening an empty dialog with only "Leave". The guard fleets no longer carry `has_interaction_dialog`, so hailing them opens the fleet encounter and their quest dialogue again. Existing blockades in current saves are repaired automatically.

## 2.5.5 Beta - 2026-11-19

- Fixes startup without Peerless Skills by routing the optional A Borrowed Name completion-point award through Hall's local bridge. The completion checks and existing one-time receipt key are unchanged.

## 2.5.4 Beta refresh - 2026-11-12

- Makes Peerless Skills optional. Its completion-point award runs only when that mod is enabled and retains the existing one-time receipt key.
- Removes Peerless training from Isa's Hall menu. Completing A Borrowed Name still awards one Peerless point when Peerless Skills is enabled.

## 2.5.4 Beta - 2026-11-11

- Targets Starsector 0.98.5a-RC4 and credits caccus as the mod author in the launcher.
- Requires Peerless Skills 0.1.0 or later. Completing A Borrowed Name awards one Peerless point; existing completed quests can claim it by opening Isa's Hall menu.
- Adds Peerless Helmsmanship training to Isa's Hall menu, spending one Peerless point to raise Elite Helmsmanship's top-speed bonus from +10 to +30 su/second total.
- Separates ordinary Space Elevator leave options from the final scene's completion action so leaving without completing Isa's closing scene does not complete the quest.
- Supports Eternal Iron Shell (`selkie_eis`) alongside Iron Shell (`timid_xiv`) for the Discipline doctrine and its eligible ships.
- Retains the known Transverse Jump arrival issue and the default-off, unstable Ship Gallery from 2.5.3 Beta.

## 2.5.3 Beta - 2026-10-31

- Attempts to move Power Transit Gate transverse arrivals to 14,000 units from the gate and holds the Custodians near the gate until the player approaches within 6,000 units. Known issue: the Transverse Jump arrival problem still persists in-game; players can still arrive on top of the gate and Ivory Ordo. The spacing changes have not resolved the reported behavior.
- Sends Pather and pirate fight choices directly to vanilla battle preparation, removing the duplicate Engage and Continue steps.

- Adds `SpawnIvoryOrdo` to spawn a fresh Custodian fight near the player without resetting Gan Eden quest progress.
- Builds the Ivory Custodian Ordo directly from dedicated ivory variants instead of generating ordinary Remnants and swapping their hull specs. Migrates surviving legacy Custodians once without refilling losses or replaying defeated encounters.

## 2.5.2 Beta Hotfix - 2026-10-26

- Disables the Ship Gallery by default and adds a LunaLib Gallery toggle labeled "Ship Gallery (Unstable)", with a warning about background and ship-display issues.
- Fixes LunaLib settings being ignored under Starsector's script restrictions, including the Ship Gallery opt-in toggle.
- Returns the unfinished Isa masterwork's Back option to the Hall ledgers.
- Clears Isa's portraits when ending a conversation and clears remote-call state before closing her Contacts intel overlay.
- Makes `AddIsa` set or repair Isa's durable recruitment flag without adding duplicate officers or advancing other quest flags.

## 2.5.1 Beta - 2026-09-11

### Experimental crash compatibility fix

- Avoids Hall-triggered rebuilds of Starsector 0.98a's shared market-location cache when looking up markets by id. The reported crash occurred while that unsynchronized cache was being rebuilt.
- Uses cache-neutral market snapshots for Gan Eden legacy cleanup, Shattered Ring recovery, and quest-clue stocking while preserving existing market-registration behavior.
- Does not remove player industries, force colony growth, or change Gan Eden's four settlement sites.

This is a beta mitigation for a reported `ArrayIndexOutOfBoundsException` in `ReachEconomy.updateLocationMap()`. The affected save and complete mod list were unavailable, and whether AotD was installed is unknown. This build removes Hall as a possible competing cache rebuilder but cannot prevent another mod from accessing the same cache off-thread.

## 2.5.0 - 2026-08-17

### Hotfixes

- Reduces the Hall preservation stipend from 10 credits to 1 credit per unique base ordnance point per month.
- Prevents the full "Welcome aboard, Chief" Hall-completion cinematic from replaying when showcased ships are removed and returned.
- Adds console recovery commands for mod-conflicted Gan Eden hypershunt interactions.
- Makes the Ivory Custodian encounter save-safe and lightweight, uses static ivory hull skins, and prevents its AI ships from retreating.
- Restores Gan Eden, Log V, and Cherubim music by replacing repeated stream requests with a single timed handoff.

### Ship Gallery

- Adds a sortable and filterable Ship Gallery to the main interaction menu of player colonies with a functional Hall. The Gallery is available before Isa joins the fleet and catalogs every unique hull preserved across the Hall network.
- Adds a curated exhibit rack, searchable manufacturer filter, base-game Codex descriptions, hull-size-aware hero presentation, and a dedicated unfiltered track for selecting stored civilian-frigate tour shuttles. The shuttle bay remains empty when no eligible ship is preserved.
- Adds a flyable, top-down Hall tour using the selected exhibit rack. Ships occupy fourteen inward-facing berths around a central aisle, and the Gallery theme plays once followed by twenty seconds of silence before repeating.
- Keeps Gallery touring decorative. It grants no fleet or campaign bonuses.

### Hall economy and settings

- Adds a monthly network preservation stipend worth 1 credit per base ordnance point from each unique displayed hull. Functional Halls divide the stipend evenly so extra structures and duplicate hulls cannot multiply it.
- Adds a demand of one unit each of crew, heavy machinery, and supplies to every Hall. A shortage suspends that Hall's stipend share without affecting Gallery access or story-point generation.
- Adds the optional LunaLib Custom Hullmod Unlocks setting. Disabling it hides reward hullmods and prevents new installations while leaving already-installed Hall hullmods fully functional.
- Adds optional Hall achievements when Nexerelin and MagicLib are both installed. LunaLib, MagicLib, Nexerelin, and Console Commands remain optional.
- Consolidates Hall story-point messages into one monthly summary and prevents subfaction unlocks from adding unintended story-point bonuses.

### Isa and balance

- Recruits Isa at level 8 after completing Awe with her original Field-Refit Doctrine and Redline Calibration skills.
- Adds a hidden, repeatable pristine Kite conversation to Isa's unique-hull menu, with no attached hullmod or mechanical reward.
- Adds configurable post-recruitment conveniences for crew pay, sensor profile, and fleet burn level without changing Isa's dialogue.
- Rebalances Gaze, Contempt, and Iaido and prevents the unique showcase hullmods from being installed on the hulls used to unlock them.

### Gan Eden and compatibility

- Extends Cherubim and Lahat Haharev's reconstruction interval to one campaign year and adds the countdown to the Space Elevator.
- Corrects the Power Transit Gate and Gan Eden arrival text, keeps the repeat Space Elevator interaction escapable, and restores Hall-completion dialogue after all vanilla programs are complete.
- Preserves existing installed Hall hullmods, prior Gallery reward-script saves, Isa's legacy skills, Hall inventories, and Gan Eden quest progress.

This is the English 2.5.0 release for Starsector 0.98a. The separate Chinese 2.0.0 editions have not yet been updated to the 2.5.0 feature set.

## 2.0.0 Hotfix — 2026-08-12

### Fixes

- Removes the Flaming Sword from the Shrouded Substrate weapon-assembly menu.
- Consolidates Hall story-point notifications into one 30-day summary.

## 2.0.0 Beta — 2026-08-07

### Highlights

- Expands Isa Leicester's storyline into the complete **A Borrowed Name** quest through the coronal hypershunts, Power Transit Gate, Gan Eden, Tree of Life, Golden Omega confrontation, and Space Elevator finale.
- Adds the Shattered Ring homecoming, Gan Eden Archives, the full Isaac/Ludd afterstory, and a 1,000,000 XP quest-completion reward.
- Adds pirate and Luddic Path Mk IV hull programs, authored variants, faction paint treatments, and ordinary-fleet propagation after combat victories.
- Adds Gan Eden's four colonizable inner-shell settlement sites, Heavens Scar, persistent transit route, and escalating Golden Omega rematches.

### Dialogue and presentation

- Makes `data/campaign/rules.csv` the runtime authority for Gan Eden dialogue and generates proofreading copies from it.
- Breaks long arrival and Tree of Life scenes into readable Continue beats.
- Replaces the Heavens Scar interaction illustration and refreshes trophy hullmod, ship-system, Mk IV, and ivory Remnant artwork.
- Restores the full eighteen-beat post-quest conversation with Isa.

### Balance

- Sets Domain Derelict/Explorarium trophy doctrine unlocks to 20 unique DP.
- Sets all other subtype doctrine unlocks to 40 unique DP.
- Reduces pirate Mk IV tiger-stripe opacity while retaining the Luddic Path blood-marking treatment.

### Fixes

- Uses vanilla fleet-interaction cleanup for blockade battles and withdrawals, preventing ghost fleets and null fleet-goal errors.
- Prevents hypershunt blockade fleets from losing combat readiness in stellar coronae and provisions Mk IV flagships at full readiness.
- Moves Gan Eden Transverse Jump arrivals away from the gate, its guard fleet, and stale autogenerated gravity wells.
- Keeps Isa's suit investigation out of unrelated station contact menus.
- Removes misleading reputation-impact text from the unaffiliated Golden Omega encounter.
- Improves save migration, encounter persistence, Golden Omega reconstruction, and final-log music cleanup.
