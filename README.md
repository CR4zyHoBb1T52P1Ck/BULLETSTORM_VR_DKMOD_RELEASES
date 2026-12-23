# Bulletstorm: Full Clip Reloaded VR

## Download

**[Download the complete r221 Windows PCVR beta ZIP](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/download/v0.1.0-beta.1-frame-prologue-r221.1/Bulletstorm-VR-Frame-Prologue-r221-r1.zip)** · [Release notes, setup and checksums](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/tag/v0.1.0-beta.1-frame-prologue-r221.1)

Steam Frame uses PC streaming. This installer works for fresh installs and updates. Close the game and launcher, back up your launcher folder, extract the full ZIP and run **INSTALL / SETUP** as described [below](#install-or-update).

Developer testing on Steam Frame covered the prologue through saving Ishi and returning to Stygia. The Novak and barrel shoot prompts, cable climb, cutscene skips, physical reloads and menu transitions worked in that run. The updated profiles, gesture settings, weapon fits and body tracking aim to match Valve Index. Extended Frame campaign testing continues. Quest and VDXR still need confirmation.

[Controls](CONTROLS.md) · [Known issues](KNOWN-ISSUES.md) · [Older installers for rollback](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases)

## Left temple shortcut and Echo Dropkits

- **Steam Frame** — In a skippable cutscene, bring the left controller beside your left temple, wait for the pulse and click the left thumbstick. Start with the stick released. The shortcut requests the game's View / Back action. Keep the controller clear of your headset. The menu button keeps its usual function.
- **Valve Index** — Bring the left controller beside your left temple and press the left touchpad after the pulse. The default near-head action is **View / Back** (two overlapping rectangles). Check your temple shortcut settings if you changed the mapping.
- **Echo Dropkit pods** — Connect using the leash when prompted. If the game asks for the two-rectangles button, it means **View / Back**. On Index, use the left-temple touchpad shortcut. On Frame, the temple click is limited to supported cinematic sequences. If a pod needs View / Back during normal gameplay, use a gamepad's View / Back button or the corresponding in-game keyboard prompt. Opening the VR settings menu won't satisfy that prompt.

## Mk2 weapon interactions

Physical manual reloads and fitted charge interactions across all seven campaign weapons, tested by the owner on Valve Index in both hands, with setup guides on and off. This is a PCVR mod for the Windows Steam version of Bulletstorm: Full Clip Edition. You must own and install the game; this download contains only the mod, launcher and its dependencies.

## Install or update

Close the game and launcher before updating, and back up your existing launcher folder. Start with the [complete package](#download) and follow its release-specific instructions. Run **INSTALL / SETUP** with the new package’s `package/manifest.json`, then **CHECK PACKAGE / INSTALLATION** and **INSTALL / UPDATE REVIEWED PACKAGE**. Updating launcher files alone does not install the game DLL.

Reviewed setup preserves personal calibration and valid custom settings. Keep your backup and previous ZIP for rollback.

## Controls and choice

See **CONTROLS.md** and **PHYSICAL-CHARGE-MK2.md**. Carbine and Flail switch interactions: hold support grip, touch the fitted switch with trigger released, then squeeze. Grip may start outside the zone. Other weapons use their fitted grip/stroke gestures. Each interaction is adjustable or optional; Y remains available. Manual reload and physical charge choices are separate.

Sphere or oriented-box grab zones can be placed, resized and tuned with setup visualizers. Guides disappear with the menu and are hidden by default in this final preset. The launcher has controller/runtime selection, settings, update checking, diagnostics and appearance controls.

## Diagnostics and rollback

If you hit a problem, select **CREATE SUPPORT REPORT** on **PLAY** or **DIAGNOSTICS** in the launcher. Share the small ZIP with your headset/controllers, PC OpenXR runtime, and what happened. Nothing uploads automatically. F8 is optional; if you can capture during the problem, create the support report afterward. For capture shortcuts and their testing status, see the [current release](#download).

A reviewed native update retains the previous DLL and receipt under the game's Binaries/Win64/BulletstormVR/disabled-builds. Unknown modified proxies are refused. Restore a verified earlier package through the same reviewed install flow. Keep personal runtime profiles and backups; closing the launcher does not close the game.

See **KNOWN-ISSUES.md** for remaining polish and hardware qualification. Per-eye DLSS and experimental live physics/melee/leash-to-dual-wield are in development and are not enabled here. FSR1/bicubic spatial rendering remains available. No measured FPS gain or universal headset acceptance is claimed.

[Back to the current download](#download)
