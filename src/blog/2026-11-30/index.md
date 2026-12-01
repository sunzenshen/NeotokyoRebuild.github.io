title: Alpha v28.5 to Alpha v29.1 Release Notes
summary: Release notes from NEOTOKYO;REBUILD Alpha v28.5 to Alpha v29.1
author(s): kinoko


# Alpha v28.5 to Alpha v29.1 Release Notes
2026-11-30 kinoko

* [Download v29.1-alpha build](https://github.com/NeotokyoRebuild/neo/releases/tag/v29.1-alpha)
* [Install NT;RE (client)](/guide/install/)
* [GitHub Issues (Bug reports and feature requests)](https://github.com/NeotokyoRebuild/neo/issues)

## Gameplay fixes/changes/additions
* Fixed shotguns not firing the correct number of pellets
* Fixed rendering issues with cloaked players, including being less visible whilst inside smoke and when viewed through thermal vision
* Improved blood splatter consistency
* Various audio fixes related to players and water
* Fixed the player spawn distribution bias
* Fixed bullet penetration rendering multiple tracers
* Added toggle binds for crouching and sprinting
 
## Gamemode fixes/changes/additions
* Added gamemode-specific score/round limits
* Team score can no longer go past the limit in JGR
* Various fixes for the Deathmatch gamemode

## Bot fixes/changes/additions
* Bot commanding and waypoints are now enabled by default (`sv_neo_bot_cmdr_enable 1`)
* When bot commanding is disabled, pressing use on a bot now makes it drop its primary weapon
* Bots can no longer be taken over after a round has ended or in non-teamplay game types
* Improved the JGR capture reliability
* Bots playing as the Juggernaut can now use the alt-fire grenade launcher
* Fixed a rare crash when bots were shut down while disconnecting from a local server
* Various bot-related improvements:
	* Bots now take world fog into account in their visibility checks
	* Bots reload more proactively during extended fights
	* Improved ladder climbing reliability
	* Recon bots can now consider super jumping whilst busy with other tactical behaviours, such as retreating to cover or avoiding grenades
	* Bots briefly stop firing after damaging a teammate
	* Bots now message their commander about what they are doing

## Map related fixes/changes/additions
* Added Yard and JGR variant of Sentinel to the official map list
* Added soundscapes for Yard
 
## HUD fixes/changes/additions
* Added separate crosshair settings for pistols/shotguns and for hipfire
* Fixed the friendly fire warning crosshair being shown whilst hipfiring when the player has the hipfire crosshair disabled 
* Fixed the squad list breaking when a player was using a name consisting of whitespace characters
* Fixed rounded HUD corner textures overlapping
 
## UI fixes/changes/additions
* Added automatic server joining: when a server is full, the game keeps checking it for 15 seconds and joins as soon as a slot becomes available
* Added support for multiple key bindings in the main menu, such as for the `neo_mp3` bind
* Reworked the MP3 player:
	* Playback now runs on a separate audio backend, improving stability and fixing an unclean shutdown on exit
	* Volume now follows the music volume setting and the master volume
	* Controls are available directly in the main menu, with `neo_mp3` toggling pause/play
	* Music fades out and pauses when joining a server, then resumes once back in the main menu
	* Long song names now scroll, and songs are selected by clicking the song name

## Mapping related fixes/changes/additions
* Added basic I/O for mappers on objective spawn points
* Added expert compile presets for the 64-bit Hammer editor

## General fixes/changes/additions
* Improved Linux compatibility with older x86-64 processors, such as the AMD Phenom II
* Fixed a `neo_npc_targetsystem` crash
* Fixed the camera position not updating correctly when a player is leaned in STV demos
* Added free roaming to demos when a demo is paused
* Fixed missing script sound entries for VPK build
* Removed the ground glide when noclipping
* Fixed listen servers not being able to start automatic demo recordings
* Fixed SRCDS failing to read client cvar defaults 
* Changed the lightbulb in the server room on Rise
