## Commands

### ☰ General
* **New!** `say settings` or `settings` — Show server settings.
* `help` — Lists and explains all commands in your console.
* `aglistvotes` — List available votes.
* `play_team <file.wav>` — Play wav files to your team m8's
* `play_close <file.wav>` — Play wav files to your team m8's close to you.
* `dropitems` or `drop flag` — Drop flag in CTF mode.
* `say_close` — Only teammates close to you receive your message. 
* `say, say_team` command enhancements:
  * `%H` — Health.
  * `%A` — Armour.
  * `%L` — Location.
  * `%W` — Weapon.
  * `%Q` — Ammo.
  * `%P` — Long jump status.
  * `%D` — Death location.
  * `%S` — Score.
  * `%F` — Flag status.
* *Not Implemented* `customtimer` (seconds) — Shows countdown for the amount of seconds.
* *Not Implemented* `variables` — Server variable list.
* *Not Implemented* `timeout` — Call 1 minute timeout in matches.
* *Not Implemented* `ready/notready` — Set ready mode in arena.

### ☰ Admin/Rcon
* `agstart` — Start a match.
* `agallow` name — Allow a player into the match.
* `agpause` — Pause server.
* `agnextmap <map>` — Set next map.
* `agnextmode <mode>` — Set next mode.
* `agforcespectator <name or #userid>` — Force a player into spectator mode.
* `agforceteamup <name or #userid> <teamname or #teamid>` — Force a player into a team.

*All gamemodes (TDM, Arena, etc.) are included in the admin command list.*

### ☰ Votes
* **New!** `mp_falldamage`— No information.
* **New!** `mp_bunnyhop`— No information.
* **new!** `mp_footsteps`— No information.
* **New!** `mp_forcerespawn`— No information.
* **New!** `mp_flashlight`— No information.
* `agstart` — Start a match.
* `agallow` name — Allow a player into the match.
* `agpause` — Pause server.
* `agnextmap` (map) — Set next map.
* `agnextmode` (mode) — Set next mode.
* `ag_spectalk <0-1>` — Allow spectators to talk to all.
* `mp_timelimit` — No information.
* `mp_friendlyfire` — No information.
* `mp_weaponstay` — No information.
* `mp_fraglimit` — No information.
* `ag_gauss_fix` — No information.
* `ag_rpg_fix` — No information.
* `sv_maxspeed` — No information.
* *Not Implemented* `agadmin` — No information.

*All gamemodes (TDM, Arena, etc.) are included in the vote list.*

## Console variables

### ☰ General
* **New!** `sv_ag_hud_color "230 230 0"` — Changes the color of AG Hud.
* `sv_ag_allowed_gamemodes "ffa;tdm;arena;arcade"` — The allowed gamemodes. Set this in startup_server.cfg.
* `sv_ag_max_spectators 32` — Max spectators allowed.
* `sv_ag_start_minplayers 2` — Minimum amount of players to allow match with agstart command.
* `ag_spectalk` — Allow spectators to talk to all.
* *Not Implemented* `sv_ag_pure 1` — 0 is regular spike and wallhack check. 1 adds checks so that standard models are the same as the servers (aimbot protection), it also adds the variable checker.
* *Not Implemented* `sv_ag_show_gibs 1` — Show dead bodies.
* *Not Implemented* `sv_ag_spawn_volume 0.5` — respawn sound volume. The default value is half the regular value.
* *Not Implemented* `sv_ag_allow_timeout 1` — Allow players calling timeout when playing a match.
* *Not Implemented* `ag_spec_team_only 0` — Limit spectators to their team only.

### ☰ Votes
* **New!** `sv_ag_vote_duration 30` — Duration of vote.
* **New!** `sv_ag_vote_oldstyle 0` — Sets the style of the vote. Old style (text vote) or the new style (HUD vote).
* `sv_ag_allow_vote 1` — Allow voting.
* `sv_ag_vote_setting 1` — Vote ag_xxx settings.
* `sv_ag_vote_gamemode 1` — Allow gamemode switching. This is limited with the sv_ag_allowed_gamemodes variable.
* `sv_ag_vote_kick 0` — Allow voting a kick.
* `sv_ag_vote_map 1` — Allow map voting.
* `sv_ag_vote_start 1` — Allow agstart/agkick.
* `sv_ag_vote_allow 1` — Allow agallow..
* `sv_ag_vote_failed_time 15` — Seconds until next vote can begin if last failed.
* `sv_ag_vote_mp_timelimit_low 10` — Lowest timelimit to vote on.
* `sv_ag_vote_mp_timelimit_high 1440` — Highest timelimit to vote on.
* `sv_ag_vote_mp_fraglimit_low 0` — Lowest fraglimit to vote on.
* `sv_ag_vote_mp_fraglimit_high 999` — Highest fraglimit to vote on.
* *Not Implemented* `sv_ag_vote_admin 0` — Allow voting an admin.
