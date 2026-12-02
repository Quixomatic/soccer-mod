# Soccer Mod Changelog

## 1.5.27

### Changes
- **Build toolchain refresh**: Compiled with SourceMod 1.12.0.7264 (latest 1.12 build). Bytecode format unchanged, so this still loads on older 1.12 servers
- **CI updates**: Bumped GitHub Actions to current majors (checkout v7, action-gh-release v3, Pages actions v5/v6, all on the Node 24 runtime) and pinned wrangler to v4 for the self-updater deploy
- **Release manifest**: The `manifest.json` attached to GitHub Releases now includes file sizes, matching the one served to the self-updater
- **Setup script**: `npm run setup -- -Force` re-downloads the compiler without prompting

---

## 1.5.26

### New
- **Stats Sync**: Optional module to push stats to a remote API (soccer-stats server) in real-time via ripext HTTP
- Syncs player connections, round stats, MVP/MOTM awards, and match counts alongside local DB writes
- Full sync option to push entire local database to remote (Admin > Settings > Stats & Ranking > Stats Sync)
- Admin menu to configure API URL, API key, and enable/disable sync

---

## 1.5.25

### Fixes
- **Ready check system fix**: Removed `static` re-entrancy guard in `ReadyCheckEnd` that could permanently block the function if an error occurred mid-execution
- **Client 0 safety**: Fixed `MatchStart` and `MatchUnpause` crashing when called with client index 0 (from ready check system) due to `%N` format specifier requiring a valid client

---

## 1.5.24

### New
- **Pick order choice**: Knife fight winner can choose to pick first or second. Toggle in Admin > Settings > Match Settings > Pick Order Choice (default OFF)

---

## 1.5.23

### New
- **Point Values admin menu**: Configure ranking points for all 12 actions (goal, assist, save, etc.) from Admin > Settings > Stats & Ranking > Point Values

---

## 1.5.22

### Fixes
- **Fix training balls passing through walls**: Training spawn ball and personal cannon ball now named `"ballon"` so map invisible walls filter them correctly. Ownership tracked via `m_iHammerID` instead of unique targetnames.

---

## 1.5.21

### Fixes
- **Fix forfeit threshold menu item**: Buffer too small for menu item ID, causing vote threshold option to silently close

---

## 1.5.20

### New
- **Team-only forfeit vote**: New toggle sends the vote only to the forfeiting team instead of all players
- **Configurable vote threshold**: Set the percentage needed to pass (default 50%, was hardcoded 66%)
- **Configurable forfeit cooldown**: Set cooldown between votes in seconds (default 450s, was hardcoded to half period length)
- **Forfeit records match result**: Forfeits now save stats, show top 3, and send Discord notification like a normal match end

---

## 1.5.19

### New
- **Match Time submenu in Referee menu**: Set match clock to any time or jump to any period mid-match
- **Sprint toggle in Gameplay Settings**: Admins can now enable/disable sprint from the admin menu

### Fixes
- **Fix sprint re-enabling itself**: Sprint was force-enabled after cap abort/reset even when disabled in config

---

## 1.5.17

### New
- **Team rosters in Match Start embed**: Discord notification now shows both team lineups side by side

---

## 1.5.16

### New
- **`!discord <message>` command**: Admins can quickly send a message to Discord without opening the menu

---

## 1.5.15

### New
- **Discord webhook integration**: Auto-post match events to a Discord channel via webhook
- **5 event types**: Match Start, Match End, Goal Scored, Halftime, Cap Result — each individually toggleable
- **Rich embeds**: Team-colored goal notifications, bold scorer/italic assister, top 3 leaderboard with medal emoji at match end
- **Custom admin messages**: Send a message to Discord from in-game via the admin menu
- **Test notifications**: Send fake data for each event type to verify webhook setup
- **Admin menu**: Settings > Discord Webhooks — set/clear URL, toggle events, test, send messages

---

## 1.5.14

### New
- **Per-sound admin toggles**: Join, Leave, and Ready sounds can be individually enabled/disabled from Admin > Settings > Notifications
- **Join/leave sound files**: Added join.wav, leave.wav, ready.wav to the release package

---

## 1.5.13

### Changes
- Join/leave sound notifications now default to ON for new players

---

## 1.5.12

### Fixes
- **Fix join/leave sounds not playing**: Add sounds to engine downloads table (matching shout sound pattern)

### New
- **Sound test buttons**: Test Join/Leave/Ready sounds from Admin > Settings > Notifications menu

---

## 1.5.11

### New
- **Warm Cache menu option**: Downloads all files from CF Workers to verify sizes without applying — pre-warms CDN cache before updating
- **Automatic retry with cache warming**: If download verification fails, waits 5 seconds (first attempt warms CF cache) and retries once before aborting

---

## 1.5.9

### Fixes
- **Cache-busting on all download URLs**: Add `?t=<timestamp>` to all HTTP requests to prevent CF Workers CDN serving stale/corrupt files

---

## 1.5.8

### New
- **Remote .smx size check**: Admin menu option to verify the remote .smx file size before updating

---

## 1.5.7

### Changes
- Version sync release

---

## 1.5.6

### New
- **Self-updater file verification**: Downloaded files are now validated against expected file sizes from the manifest to prevent corrupt/partial updates

---

## 1.5.5

### Changes
- Clean up self-updater debug logging and test code
- Download progress messages now only visible to the admin who initiated the update

---

## 1.5.4

### Changes
- **Self-updater**: Switched file hosting to Cloudflare Pages for reliable downloads (ripext SSL compatibility)
- GitHub Action now deploys release files to Cloudflare Pages for the self-updater
- Updated manifest and download URLs to use Cloudflare Pages CDN

---

## 1.5.3

### New
- **Self-updater**: Built-in update system using ripext extension (replaces broken GoD-Tony updater)
  - Admin menu: Settings > Updater — check for updates, download patch (.smx only) or full update (all files)
  - Fetches `manifest.json` from GitHub to detect new versions via semver comparison
  - Optional auto-check on map start with configurable interval
  - ripext is an optional dependency — updater silently disabled without it
- **manifest.json**: Release manifest at repo root tracks all 87 release files with repo-to-server path mapping

### Changes
- Removed GoD-Tony Updater plugin dependency (broken on x64 servers — requires SteamWorks/cURL)
- Deleted `updater.inc` and `updatefile.txt`
- GitHub Action now includes `manifest.json` in release zip

---

## 1.5.2

### New
- **Auto-updater support**: Re-enabled Updater plugin integration — servers with `updater.smx` installed will automatically receive new `.smx` versions when released

## 1.5.1

### New
- **Chat input for vote settings**: Admin settings for thresholds, durations, cooldown, and min players now use chat input instead of cycling through presets — type any value within the allowed range
- **Persistent mutes across reconnects**: Vote mutes now survive disconnects and map changes — stored by SteamID with expiry timestamp in `cfg/sm_soccermod/soccer_mod_mutes.cfg`
  - Re-applied automatically on reconnect with remaining duration
  - Expired mutes cleaned up on map start
  - Player notified of remaining mute time on join

## 1.5.0

### New
- **Player Vote System**: Any player can initiate votes — no admin required
  - `!votekick` — vote to kick a player
  - `!voteban` — vote to ban a player (default 30 min)
  - `!votemute` — vote to mute a player's voice + text chat (default 30 min, auto-unmutes)
  - `!votemap` — vote to change map (from allowed maps list)
  - All vote types disabled by default, enable via Admin > Settings > Player Votes
  - Configurable per-type thresholds (kick/mute 51%, ban 75% default)
  - Per-initiator cooldown prevents vote spam (default 60s)
  - Minimum player requirement (default 4)
  - Admins are immune from being targeted
  - Menu-based target/map selection for ease of use
  - Uses SourceMod native vote UI

## 1.4.25

### New
- **Score in hostname status**: Live match score (CT-T) is now shown in the server hostname during matches
  - Live: `[5:00 (2-1)]`, stoppage: `[5:00 + 0:30 (2-1)]`, overtime: `[OT 5:00 (3-2)]`
  - Breaks: `[HALFTIME (2-1)]`, `[PERIOD BREAK (2-1)]`
  - Golden Goal and Pre-Golden Goal remain score-free (tied is implied)

## 1.4.24

### New
- **Configurable Cap Vote Duration**: Vote timer for captain approval is now configurable (default 20s, was hardcoded 30s)
  - Admin > Match Settings > Cap Vote Duration (10/15/20/25/30 seconds)
  - Saved to config as `soccer_mod_cap_vote_duration`
- **Configurable Prematch Countdown**: Ready check countdown before match start is now in admin menu (default changed from 60s to 30s)
  - Admin > Match Settings > Prematch Countdown (off/15/20/30/45/60 seconds)
  - "No Countdown" option waits indefinitely for all players to ready up

### Fixes
- **Fix hostname status stacking**: Hostname tags like `[PICKING]` no longer stack on repeated state changes
  - Always restores original hostname before applying new prefix
  - Removed `g_hostname.Close()` calls that invalidated the ConVar handle
  - Added missing status handlers: Voting, Ready-Up, Ready Check, Pre-Golden Goal, Public
  - Match timer is now properly killed on all status transitions

## 1.4.23

### New
- **Pick Pool System**: Robust player tracking during picking phase
  - Replaces fragile team-based filtering with dedicated pick pool
  - Players remain pickable even if they accidentally join a team
  - Properly handles disconnects and late joiners during picking
- **Pick Pool Mode toggle**: Admin > Cap > Pick pool mode (Legacy/Pool System)
  - Legacy mode preserves existing behavior for stability
  - Pool mode enables new robust tracking system
- **Late Joiner Handling**: Players who join during picking are flagged with `[LATE]`
  - Disallow late joiners setting: only allow late joiners if needed to fill slots
  - Admin > Cap > Disallow late joiners (OFF/ON)
- **Pick HUD**: Hint text showing available players during picking phase
  - Displays current picker, picks remaining, and all available players
  - Updates after each pick, shows `*` for late joiners in pool mode

### Fixes
- Fixed hardcoded "12" values in cap system now use `matchMaxPlayers * 2`
  - Pick menu threshold now respects configured team size (4v4=8, 5v5=10, 6v6=12)
  - Minimum capnr calculation now respects configured team size

### Changes
- Moved cap settings to Admin > Settings > Match Settings:
  - Cap Fight Health, Snake Draft, Pick Pool Mode, Disallow Late Joiners
- Reordered Cap menu: Auto Cap now appears above Reset cap
- Renamed "Debug mode" to "Debug Cap Mode" in Cap menu
- Hidden "Start picking" menu option (bypassed knife fight with no way to determine who picks first)

---

## 1.4.22

### Changes
- Reorganized Admin > Settings menu structure for better navigation
- Replaced bloated "Misc Settings" menu (17 items) with 5 focused subcategories:
  - **Match Settings**: Team Size, Ready Check, First 12 Rule
  - **Gameplay Settings**: DuckJumpBlock, Kickoff Wall, Kickoff Walls Setup, Damage Sound, GK saves only, Celebration
  - **Visual Settings**: Remove Ragdoll, Killfeed, Hostname Info, Class Choice
  - **Stats & Ranking**: Ranking Mode, !rank Cooldown, Load Map Defaults
  - **Notifications**: Join/Leave Notify, Join/Leave Volume

---

## 1.4.21

### Fixes
- Fixed ready check countdown timer spam bug that could crash the plugin
- Added re-entrancy protection to `ReadyCheckEnd()` to prevent double-execution
- Timer now properly stops when countdown reaches zero

### New
- Ball entities are now removed when cap/knife fight starts
- Prevents goals from being scored during knife fights which caused "Cap fight invalid" errors

---

## 1.4.20

### Changes
- `EnoughPlayers()` uses 80% threshold to handle disconnects near match end
- 6v6 requires 5+ per team, 5v5 requires 4+, 4v4 requires 3+, etc.

---

## 1.4.19

### Changes
- `EnoughPlayers()` now uses `matchMaxPlayers` setting instead of hardcoded 5v5
- Stats now properly respect configured team size (2v2, 3v3, 4v4, 5v5, 6v6)

---

## 1.4.18

### Fixes
- Fixed all 190 build warnings for clean SourcePawn 1.12 compilation
- Fixed `EnoughPlayers()` function call bug - was always returning true due to missing parentheses (function pointer instead of function call). Stats now properly require full teams during matches.

### Technical Changes
- Added `return 0;` to ~95 menu handlers (warning 209)
- Added `return Plugin_Continue;` to ~12 timer callbacks (warning 242)
- Fixed 3 array initialization syntax issues (warning 241)
- Fixed deprecated while syntax in settings.sp (warning 243)
- Added `#pragma unused` for intentionally unused parameters
- Added `_noop()` helper function to suppress warning 204 for globals

---

## 1.4.17

### Fixes
- Fixed kickoff walls for Y-orientation maps (field runs along X-axis)
- Enabled half-circle walls for Y-orientation maps using `CreateInvisWallCircleY`
- Fixed wall coordinates to use configured radius instead of hardcoded values
- Fixed inconsistent team assignments in Y-orientation wall creation

---

## 1.4.16

### New
- Added configurable kickoff walls system with per-map settings
- New config file: `soccer_mod_kickoffwalls.cfg` for storing map-specific wall configurations
- Admin menu: Settings → Misc → Kickoff Walls Setup
- `!kickoffwalls` command to open kickoff walls configuration menu
- `!setradius` command - walk to center circle edge and set radius
- `!setcenter` command - stand at ball spawn and set center position
- `!kwinfo` command - display current kickoff wall settings
- Wireframe visualization showing center point, radius circle, midfield line, and goal positions
- Ball entity auto-detection with fallback search (searches by name, then by model)
- Manual ball entity selection from list of physics entities
- Test Walls feature to preview walls for 10 seconds
- Added missing assets (wall.mdl model for half-circle walls)

### Changes
- Kickoff walls now use saved radius from config instead of hardcoded values
- Half-circle walls now work properly with calibrated center and radius
- Improved ball detection: tries config name → standard names → model search

---

## 1.4.15

### New
- Added `!fug` as alias for `!forfeit` command

### Changes
- Updated help menu with all current commands (mystats, autocap/pug, forfeit/fug, ready commands, timeout commands, whois, alias)
- Updated Git URL to https://github.com/Quixomatic/soccer-mod
- Updated documentation URL to https://quixomatic.github.io/soccer-mod/
- Updated credits page URL to https://quixomatic.github.io/soccer-mod/credits.html

---

## 1.4.14

### New
- Added stats URL integration for external stats websites
- Server command `soccer_mod_stats_url` to configure base stats URL
- `!mystats` command opens player's stats page in MOTD panel
- Stats URL uses SteamID3 format: `{baseUrl}/motd/[U:1:XXXXX]`

---

## 1.4.13

### Fixes
- Fixed database config not loading from `cfg/sourcemod/soccer_mod.cfg`
- Added `AutoExecConfig()` to ensure `soccer_mod_database_config` is set on plugin load
- Plugin now properly connects to MariaDB/MySQL when configured

---

## 1.4.12

### Fixes
- Fixed kickoff walls not loading on maps due to float equality comparison bug
- Map orientation detection now uses tolerance-based comparison (xDiff vs yDiff)

---

## 1.4.11

### New
- Configurable team size (2v2, 3v3, 4v4, 5v5, 6v6)
- Config setting: `soccer_mod_match_max_players` in Match Settings
- Map defaults support: `default_max_players` per map
- Admin menu: Settings → Misc → Team Size submenu
- Vote menu auto-reopens if closed without voting

### Changes
- Team size affects autocap, picking, join/leave notifications, First N rule
- Simplified vote HUD (removed percentage numbers)
- Debug mode now bypasses First 12 rule for captain eligibility

---

## 1.4.10

### New
- Auto-retry failed captain votes with new random captain pairs
- Generates all unique captain combinations and shuffles them at start
- Tries each unique pair in random order (no repeats until all tried)
- After all combinations exhausted, switches to purely random selection
- Shows remaining combinations count during voting
- 2-second delay between failed vote and next attempt
- Respects First 12 rule for captain eligibility

### Changes
- Vote HUD now uses ASCII characters for consistent alignment
- Captain selection properly filters by join order (First 12 rule)

---

## 1.4.9

### New
- Added Join/Leave notification system
- Chat notifications when players join or leave the server
- Shows player count vs required players (e.g., "11/12 players")
- Special "Ready to play!" message when server reaches capacity
- Per-player preferences for chat and sound notifications (via Settings menu)
- Sounds off by default (opt-in), chat on by default
- Admin controls in Misc Settings: global toggle and volume control
- Configurable sounds via `cfg/sm_soccermod/soccer_mod_joinleave.cfg`
- Graceful handling when sound files don't exist

### Config
- New config file: `soccer_mod_joinleave.cfg` with sound paths and volume settings
- Updated `EXAMPLE_soccer_mod_downloads.cfg` with joinleave sounds folder

---

## 1.4.8

### New
- Integrated WhoIS player tracking system as built-in module
- Tracks player names across sessions with first name, current name, and alias support
- Connect announcements: "Known as: [alias/first name]" for returning players
- Welcome message for new players
- `!whois` / `.whois` - Look up player info (name, alias, SteamID, connections, admin status)
- `!alias <name>` / `.alias` - Set your preferred display alias
- `!whois_history` / `.history` - Admin command to view player name history (last 10 names)
- Player selection menu when using commands without arguments
- IP address shown only to admins in whois lookup

### Database
- Added `whois_players` table (steamid, first_name, current_name, alias, ip, timestamps, connection count)
- Added `whois_names` table (name history with first/last used timestamps)

---

## 1.4.7

### New
- Added visual HUD display during captain voting with progress bars
- Vote HUD shows: YES/NO bars, percentages, vote counts, countdown timer
- HUD refreshes every second during voting phase

### Changes
- Enhanced chat messages with colors throughout cap system
- Green checkmarks (✓) for success, red X (✗) for failures
- Team colors: red for T, blue for CT
- Player names highlighted in green
- Vote pass/fail messages now colored

---

## 1.4.6

### New
- Added reusable Ready Check system with panel display
- Pre-match ready check auto-starts after cap picking completes
- Countdown timer (configurable, default 60s) - match starts when all ready OR countdown expires
- Ready commands: `!r`, `!rdy`, `!ready`, `.r`, `.rdy`, `.ready` (or press 1 on panel)
- Not ready commands: `!nr`, `.nr`, `.notready` (or press 2 on panel)
- Timeout system: `!to` / `.to` pauses match and starts ready check
- Time-in commands: `!ti` / `.ti` (caller or admin can end timeout)
- Admin commands: `!forceready` (force proceed), `!cancelready` (cancel without proceeding)
- Panel visibility: `!hide` / `.hide` and `!show` / `.show`
- Panel shows all players by team with ready status, refreshes every second

### Changes
- Fixed snake draft pick order: normal alternating (W-L-W-L...), loser gets back-to-back at end, winner gets last pick
- Ready check config options: `readyCheckPrematchCountdown`, `readyCheckTimeoutCountdown`

---

## 1.4.5

### New
- Added Auto Cap system (`!autocap`) - automated captain selection with voting
- Random captain selection from players
- Server-wide vote: "Start cap fight with X vs Y?" (need >50% yes to pass)
- Vote menu shows current status, allows changing vote, can be re-opened with `!vote`
- Early vote ending when outcome is guaranteed
- Ready-up phase for captains (`!k` or `.k` to ready)
- HUD display shows captain ready status
- Knife fight starts automatically when both captains ready

### Changes
- Fixed timer handle crash when stopping/resetting cap fight during countdown
- Improved vote system with vote tracking per player

---

## 1.4.4

### New
- Added cap control commands: `!stopcap`, `!resetcap`, `!startpick`
- Added snake draft pick order (configurable, default ON) - second picker gets compensation picks
- Added "Stop cap fight" option in cap menu (visible when fight is active)
- Added "Start picking" option to skip knife fight and go directly to picking
- Added "Reset cap" option for full cap system reset
- Added "Snake draft: ON/OFF" toggle in cap menu
- Captain disconnect now auto-resets the cap system to prevent stuck states

### Changes
- Refactored pick handler to use snake draft logic
- Timer handles now stored for proper cleanup on reset/stop
- Cap system tracks pick number for snake draft pattern

---

## 1.4.3

### New
- Added configurable cap fight starting health via in-game settings menu
- New menu option under Cap settings to set health (101, 100, 50, 1, or custom value)
- Cap fight health is saved to config file

---

## 1.4.2

### Changes
- Rebranded from "SoMoE-19" to "Soccer Mod"
- Updated plugin info and repository URLs
- Cleaned up README

---

## 1.4.1

### Changes
- Fixed include paths to use forward slashes for cross-platform compatibility (Windows/Linux)
- Fixed `SteamWorks.inc` typeset array syntax for SourcePawn 1.12
- Added GitHub Actions workflow for automated releases

---

## 1.4.0

### New
- Added `sv_alltalk` automatic toggle: turns off when match starts, restores when match ends
- Executes `soccer_match.cfg` on match start and `soccer_public.cfg` on match end/reset

### Changes
- Updated for SourcePawn 1.12 compatibility
- Fixed array parameter syntax in `afkkicker.sp` (`float v1[3]` instead of `float[3] v1`)
- Fixed `GetOffsetPos` in `training_adv.sp` to use output parameter instead of returning array
- Fixed `GetNames` in `savelogs.sp` to use output parameter instead of returning array
- Fixed `Hook_UserMessage` callback signature in `deadchat.sp` for newer SourceMod API
- Fixed int/char type conversions in `client_commands.sp` using `view_as<int>()`

---

## 1.3.7.1

### New
- Added Pre-Cap-Join option to First12 Toggle
- Added notification if a player that shouldn't be allowed to play joins a team / gets forced
- Added `!aim` command to find out coordinates to use with replacer configs
- Added optional (default ON) sound & text notification before a period ends
- Added option to disable the 'overtime-sound' only
- Added option to set custom sounds for the overtime countdown via config
- Added per client toggleable chat/hud information
- Added per client toggleable grassreplacer
- Added per client toggleable shout playing
- Added option to spawn a ball at mapstart if the map features a certain entity

### Changes
- Removed match reset at mapstart - `sm_maprr;sm_start` combination should work again
- Debug mode can be toggled from the menu now
- Main menu now leads to Settings submenu instead of directly to the sprintsettings

### Fixes
- More fixes to joinlist
- Minor fixes

---

## 1.3.1

### New
- Added First 12 Rule toggle
- Added Grassreplacer

### Fixes
- Fixes to joinlist
- Minor fixes

---

## 1.3.0 BETA

### New
- Added Advanced Training Mode (Lockable with a password in settings)
- Added Training Mode
- Added spawnable training props (Can, Hoop, Plate)
- Added option to spawn static or dynamic cones
- Added 2 target training modes (configurable ball respawn)
- Added `!profile <name>` command to quickly display the steamprofile of a target
- Added `!spec` command
- Added built-in Shout support

### Changes
- Minor cleanup
- Added cancel option to some cannon settings

### Fixes
- Fixed Duckjumpblock v3

---

## 1.2.9.x

### New
- Added weaponchoice for capfights (1.2.9.3)
- Added random option to capfight weapon selection (1.2.9.4)
- Added third alternative duckjump-block method (1.2.9.6)
- Added option to enable celebration weapons after scoring a goal (1.2.9.6)
- Added toggleable invisible walls at kickoff (1.2.9.7)
- Added top3 player display at halftime (1.2.9.7)
- Added Mapsound control (Disable / Enable ambient_generic sounds per map) (1.2.9.7)

### Changes
- Caps won't lose their knife if the weapon of choice is a gun (1.2.9.3 fix)
- Cap HP during a HE-Grenade fight set to 98 to allow 1-hit kills (1.2.9.3 fix)
- Removed Smokegrenade from capfight weapon selection (1.2.9.4)
- Improved toggleable walls at kickoff (laser indicating borders, coloring) (1.2.9.7)
- Changed final matchmessage to show top3 instead of only MOTM (1.2.9.7)

### Fixes
- Fixed sprint config section resetting (1.2.9.1)
- Fixed sprint re-enabling itself after a cap fight even if it was disabled (1.2.9.2)
- Fixed "set position"-Spam at capstart if no position set (1.2.9.4)
- Fixed misplaced duckjump-reset function (1.2.9.5)

---

## 1.2.9

### New
- Added option to track only saves done by a player using the gk skin
- Added admin command `!ungk <target>` (`<target>` can be either a player or t/ct)
- Added match tracking for ranking based on matches
- Added 2 alternative commands: `!late` (same as `!lc`), `!up` (same as `!unp` / `!unpause`)
- Added new preferred duckjumpblock-mode with 3 settings: OFF, ON, ON (NEW)
- Added ROOT command to adjust resettime for new duckjumpblock

### Changes
- `!gk` limited to one player per team
- Ranking can now be sorted by either pure pts, pts/matches or pts/rounds
- Changed rank reset options to set every value to 0 instead of deleting the row
- Stats will only count in matches if both teams have 5 players at the end of the round
- Added join number to pick menu
- Added join number message for each player when cap fight starts
- Added GK skin check prior to setting GK skin

### Fixes
- Fixed `!pos` menu being displayed everytime a cap is started
- Fixes to rounds won / lost tracking
- Fixed gk skin being locked if a gk skin user joins spectator before leaving
- Fixed issues with `!spray` command
- Added missing ball entity check

---

## 1.2.8

### New
- Added option to the help menu to print the url of documentation and github project in console
- Added option to the help menu to open documentation in the motd
- Added command to adjust GK areas ingame (`!gksetup`; requires RCON-flag)
- Added option to disable the killfeed (Always enabled during capfights)
- Added command to 'remove' spraylogos (`!spray`; requires GENERIC-flag)

### Changes
- Saves only count if the last hit before the gk's was done by an opponent now
- Reworked credits menu
- Reworked help menu

### Fixes
- Fixed hostname status not being applied after `!matchrr` usage
- Fixed stoppage time not working properly on maps rotated by 90 degrees
- Fixed `!pos` menu being displayed everytime a cap is started

---

## 1.2.7

### New
- Added `!lc` command to provide an accurate overview of the join order
- Adjustable rr tolerance to be used in conjunction with `!lc`
- Added optional hostname statuses displaying various states
- Added optional cooldown for `!rank` usage
- Added (requires Steamworks extension) a custom game description
- Added optional and configurable map defaults for periods, periodlength and breaklength
- Added option to change teamnames for the upcoming match only
- Added optional class selection screen disabler

### Changes
- Reorganized settings and its submenus

### Fixes
- Minor fixes

---

## 1.2.6

### Changes
- `!rank` command divided into 2 commands: `!rank` for match rankings and `!prank` for public rankings

### Fixes
- Various fixes related to ranking & statistics

---

## 1.2.3 - 1.2.5

### Fixes
- Fixes to customizable sprint timer added in 1.2.3

---

## 1.2.2

### New
- Added Duckjump toggle to settings menu

### Changes
- Adjustments to the duckjump toggle command according to the menu changes

---

## 1.2.1

### Changes
- Changes to the admin menu

---

## 1.2.0

### Changes
- Global ballcannon should no longer ask to select a ball if there is a soccer ball found in the map

---

## 1.1.6

### New
- Added modular permissions for soccermod admins

### Fixes
- Various minor fixes

---

## 1.1.5

### Fixes
- Various text fixes
- Other minor fixes

---

## 1.1.4

### New
- Added option to remove ragdolls after playerdeath

### Changes
- Changes to soundhandling
- Changed default lockset value to 0

---

## 1.1.2 - 1.1.3

### Fixes
- Various minor fixes

---

## 1.1.1

### New
- Added customizable Hud-Timer displaying sprint duration & cooldown

### Fixes
- Fixed Unpause not working after pausing the game for 5 minutes
- Other minor fixes
