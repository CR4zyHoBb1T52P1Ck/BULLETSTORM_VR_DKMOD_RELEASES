# Bulletstorm: Full Clip Reloaded VR

## Download

**[Get the complete Windows PCVR installer — r201 (test build)](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/tag/v0.1.0-beta.1-cable-recovery-r201.1)**

Under **Assets**, choose `Bulletstorm-VR-Cable-Recovery-r201-r1.zip`. Start here for both fresh installs and updates. You don’t need earlier builds or separate patches.

This build targets controller prompts switching to mouse buttons during the prologue cable climb. Headset confirmation is pending, including Quest/VDXR and Steam Frame. This is a Windows PCVR package, not a standalone headset build.

Before updating, close the game and launcher and back up your launcher folder. After extraction, run **INSTALL / SETUP** as described [below](#install-or-update).

[Controls](CONTROLS.md) · [Known issues](KNOWN-ISSUES.md) · [Older installers for rollback](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases)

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
