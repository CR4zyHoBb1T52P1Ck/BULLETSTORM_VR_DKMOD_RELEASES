**Latest complete download: [Controller diagnostics r186](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/tag/v0.1.0-beta.1-controller-capture-r186.1).** Includes r185 recovery plus QUICK/HOME capture buttons, a menu-only controller chord and an optional overhead grip/trigger capture gesture. Extract the complete ZIP and run INSTALL / SETUP; your existing personal calibration is retained. Quest/VDXR and Frame hardware confirmation remains pending.

**[Download complete Mk2 for Windows x64](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/tag/v0.1.0-beta.1-installer-recovery.1)** · [Mk2 gameplay release notes](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/tag/v0.1.0-beta.1-weapon-interaction-mk2) · [Controls](CONTROLS.md) · [Known issues](KNOWN-ISSUES.md)

# Bulletstorm: Full Clip Reloaded VR — Mk2

Weapon Interaction Technical Expansion - Physical Reload Engine Chargedshot Update Mk2

Physical manual reloads and fitted charge interactions across all seven campaign weapons, tested by the owner on Valve Index in both hands, with setup guides on and off. This is a PCVR mod for the Windows Steam version of Bulletstorm: Full Clip Edition. You must own and install the game; this download contains only the mod, launcher and its dependencies.

## Install — complete package

1. Extract the **entire ZIP** to a writable folder. Keep Start-Bulletstorm-VR.cmd, BulletstormVRLauncher.exe, package, tools, assets and runtime together. Python is bundled; no separate Python install is needed.
2. Start **Start-Bulletstorm-VR.cmd**, choose **INSTALL / SETUP**, and browse to your actual Bulletstorm: Full Clip Edition game folder.
3. Select this download's **package/manifest.json**. Press **CHECK PACKAGE / INSTALLATION**, review the r128-r2 candidate, then **INSTALL / UPDATE REVIEWED PACKAGE**. Opening the launcher or selecting a package does not install the game DLL.
4. Under **PLAY**, select your controller profile. Connect the headset through your active PC OpenXR runtime before Play. Use SteamVR or a compatible OpenXR PC connection; Quest/Steam Frame hardware qualification remains pending. This is not a standalone APK.
5. Calibrate/recenter in game. Use the in-game menu for reload, gesture, comfort, HUD and input preferences. Close the game yourself before installing any update; there is no session timer or automatic shutdown.

## Existing installations and settings

Keep your existing launcher folder and runtime profiles. You can select the new **package/manifest.json** in the existing launcher for the reviewed DLL update. To use this updated launcher while retaining settings, close the launcher yourself and extract this release into the existing launcher folder. The ZIP contains runtime/python dependencies, not runtime/index, runtime/quest or runtime/frame personal profiles. Back up the folder first, keep the prior release ZIP and retain launcher-state/backups.

Existing preferences/calibration are retained. New device profiles use the tuned Mk2 defaults: physical charges enabled, setup guides hidden, manual reloads and toggle crouch enabled. Existing profiles retain their own choices; enable and fit physical interactions in the menu if previously unconfigured. Use the supplied physical-charge guide and charge-only preset files for reference. Do not replace a complete personal INI with a preset fragment.

## Controls and choice

See **CONTROLS.md** and **PHYSICAL-CHARGE-MK2.md**. Carbine and Flail switch interactions: hold support grip, touch the fitted switch with trigger released, then squeeze. Grip may start outside the zone. Other weapons use their fitted grip/stroke gestures. Each interaction is adjustable or optional; Y remains available. Manual reload and physical charge choices are separate.

Sphere or oriented-box grab zones can be placed, resized and tuned with setup visualizers. Guides disappear with the menu and are hidden by default in this final preset. The launcher has controller/runtime selection, settings, update checking, diagnostics and appearance controls.

## Diagnostics and rollback

F8 captures diagnostics during a failure; F5 retries VR, F6 recenters and F10 returns flat. Diagnostics stay local until you choose to share them. Include your headset/runtime, build, weapon/hand/action, exact context and video time. Review exported logs for private paths before uploading; never upload game files or credentials.

A reviewed native update retains the previous DLL and receipt under the game's Binaries/Win64/BulletstormVR/disabled-builds. Unknown modified proxies are refused. Restore a verified earlier package through the same reviewed install flow. Keep personal runtime profiles and backups; closing the launcher does not close the game.

See **KNOWN-ISSUES.md** for remaining polish and hardware qualification. Per-eye DLSS and experimental live physics/melee/leash-to-dual-wield are in development and are not enabled here. FSR1/bicubic spatial rendering remains available. No measured FPS gain or universal headset acceptance is claimed.

Public release: https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/tag/v0.1.0-beta.1-installer-recovery.1
