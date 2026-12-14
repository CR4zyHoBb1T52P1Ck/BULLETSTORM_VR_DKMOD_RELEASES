**Latest complete download: [Weapon Interaction Mk2 — r128-r2](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/tag/v0.1.0-beta.1-weapon-interaction-mk2).** Includes the portable launcher, Python runtime, final seven-weapon physical reload/charge defaults and setup guide. No older beta or patch chain is required. Existing settings/calibration are retained. Read the release instructions before updating.

---

**Latest incremental update: [Early-campaign ammo HUD fix — r112-r3](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/tag/v0.1.0-beta.1-early-campaign.2).** Index owner-tested: the native gun-mounted ammo counter is back in the early campaign. Existing settings and calibration are preserved.

**New installation:** extract the [complete Beta 1 launcher](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/tag/v0.1.0-beta.1), then apply the latest incremental update. **Existing installation:** apply the patch and finish INSTALL / SETUP → Check package/installation → Install/update reviewed package. Updating the launcher alone does not replace the game DLL.

**Next development targets:** VRIK joint/body alignment and calibration polish; per-eye DLSS prerequisites and integration; optimization/performance; and separate qualification of Echoes, Ultimate Echoes, Overkill, Duke Nukem content and Anarchy. DLSS/foveated rendering are not enabled. Quest and Steam Frame hardware acceptance remain pending volunteer testing.

---

**Quest users:** [Emergency native test patch r105 and installation instructions](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/tag/v0.1.0-beta.1-quest-native.2). After applying its folder, **Install / update reviewed package in the launcher** to activate the new DLL. Quest headset confirmation remains pending; the original Beta 1 download below is unchanged.

**[Download Public Beta 1 (Windows64 ZIP)](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/download/v0.1.0-beta.1/Bulletstorm-Full-Clip-Reloaded-VR-v0.1.0-beta.1-win64.zip)** · [Release notes](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/tag/v0.1.0-beta.1) · [Known issues](KNOWN-ISSUES.md) · [Controls](CONTROLS.md)

# Bulletstorm: Full Clip Reloaded VR — Public Beta 1

An unofficial PCVR conversion for **Bulletstorm: Full Clip Edition on Steam (Windows x64)** by DevDoesDevThings.

The campaign has been cleared in owner-led Index playtesting. Tracked weapons, physical manual reloads, two-handed handling, weapon handoffs, the arsenal wheel, motion leash/Thumper, native-art anchored HUD and spatial menus are included. This is a public beta: see **KNOWN-ISSUES.md** for current qualification and polish work.

## Install

1. Own and install **Bulletstorm: Full Clip Edition** through Steam. This mod does not include the game. Other editions/builds are not qualified; the installer checks the supported game executable.
2. Download the Windows64 ZIP from the public release page. **Extract the whole ZIP** to a writable folder. Keep all subfolders together; do not run inside the ZIP or copy only the launcher. The included Python runtime needs no separate installation.
3. Start your PC OpenXR runtime and connect the headset. Index is the campaign-tested device. Quest Touch and Steam Frame PCVR profiles are included but are not hardware-qualified in this release. This is not standalone headset support.
4. Open **Start-Bulletstorm-VR.cmd**. In **INSTALL / SETUP**, browse to `StormGame-Win64-Shipping.exe` in the game's `Binaries/Win64` folder. The included mod package is selected automatically.
5. Close Bulletstorm yourself. Choose **CHECK PACKAGE / INSTALLATION**, review the folders/action, then **INSTALL / UPDATE REVIEWED PACKAGE**. Unknown DXGI proxies are not overwritten. Existing supported mod settings/calibration are retained, with the prior DLL/receipt kept on update.
6. Create a profile for your controller if the launcher offers it. On **PLAY**, select the controller and **Launch in VR, including menus**, then Play. Steam owns game startup. Closing the launcher leaves the game running.

Requires Windows10/11 x64, .NET Framework/WPF, Steam Full Clip Edition, and a PC OpenXR runtime/headset. Most Windows10/11 installations include .NET Framework; use Microsoft's official installer if Windows reports it missing. A tracked motion controller and SteamVR/OpenXR setup are required for the intended experience.

## Start playing

- Press A to continue compatible startup/loading prompts. **F6** or both thumbstick clicks recenters. **F8** captures diagnostics; **F10** returns flat; **F5** retries VR.
- See **CONTROLS.md** for Index mappings and manual reloads. **Quick Access** in the floating mod menu exposes common gameplay controls; fine weapon/hand/body and HUD placement stay in the headset.
- Manual reload is enabled by default. You can enable native/automatic reload behavior in the in-game reload controls if preferred. Release triggers after entering a weapon/context or handing a weapon over, then fire.
- The launcher **CUSTOMIZE** page controls artwork, separate left-menu/content panel opacity and staged launch settings. Choose **Save launcher preferences** to keep appearance changes. The mod menu has the detailed live controls.

## Updating and rollback

Keep the extracted release folder: it stores your per-device profiles, calibration, launcher preferences and logs. Keep a backup before moving it. For an update, select the new release's `package/manifest.json` in the existing launcher and use Check → Install / update. Do not overwrite existing runtime profile folders with another user's files. Do not delete the game-side `BulletstormVR` directory while it contains your receipt/backups.

A supported DLL update retains the prior DLL and receipt in `Binaries/Win64/BulletstormVR/disabled-builds`. The launcher deliberately refuses unknown proxies/SDK changes. To return to flatscreen temporarily, use F10 or the flat startup option. If you need to disable the mod entirely, close the game and move only this mod's `Binaries/Win64/dxgi.dll` out of that directory; retain settings and backups. Do not remove another mod's files. Restore a verified older version using its package and the same reviewed update flow.

## Reports and support

Press F8 during a failure. In **DIAGNOSTICS**, preview the summary, choose which logs/captures/configurations to include, and export a local report. Review it before posting; raw reports may contain local paths. Nothing uploads automatically. Include the beta/build, headset/controller, game location/context, expected/actual behavior and a video if available. Never include saves, retail game files, account credentials or private media in a report.

Public downloads/issues: https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES
Projects: https://github.com/CR4zyHoBb1T52P1Ck
Portal VR: https://github.com/CR4zyHoBb1T52P1Ck/PORTAL_STEAM_FRAME_STANDALONE_VR/releases
CTR VR: https://github.com/CR4zyHoBb1T52P1Ck/CRASH_TEAM_RACING_MOD
Support: https://ko-fi.com/devdoesdevthings

Native r104 DLL SHA256: `71b389d6e30d9c9a04ae9323c5c433714ea88bc499cc157048402816ca97ba60`. The outer release manifest/checksum list identifies all included files. No game EXE, retail packages, game audio/video, private captures, personal profiles or game PDB are included.
