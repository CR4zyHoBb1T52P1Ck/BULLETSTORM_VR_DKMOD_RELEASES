# Bulletstorm — Full Clip Reloaded VR

> [!WARNING]
> **Download only from the [official GitHub Releases page](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases).** The mod author reports that someone tried to redistribute their mods with malicious code added. Avoid mirrors, repacks and files sent in messages.
>
> If you downloaded a copy elsewhere, don’t run it. Download a fresh ZIP from the official release and compare its SHA-256 with the checksum published there before extracting it. If the values differ, stop and report it through [GitHub Issues](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/issues). Please don’t attach the suspect file.

## Download

**[Download the complete r360 Windows PCVR beta ZIP](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/download/v0.1.0-beta.1-gameplay-r360.1/Bulletstorm-VR-Gameplay-r360-r1.zip)**

[Release notes](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/tag/v0.1.0-beta.1-gameplay-r360.1) · [Controls](CONTROLS.md) · [Known issues](KNOWN-ISSUES.md) · [Physical charge guide](PHYSICAL-CHARGE-MK2.md) · [Previous installer](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/tag/v0.1.0-beta.1-frame-prologue-r221.1)

You'll need your own Steam copy of Bulletstorm: Full Clip Edition and a working PC OpenXR runtime. Steam Frame uses PC streaming.

**SHA-256** `90ea823d8ce494364378a55d7350ebeca911b88f9c4d8d228fd55239410fe8d2`

## What's new in r360

**Movement and head tracking**

- Hold sprint and steer by turning your head. Small changes in heading now have more effect, and you can combine head steering with deliberate sideways input or right-stick turning. We also reduced unwanted weaving when looking straight ahead.
- Smooth turning is the starting preset for fresh profiles. Choose Smooth or Snap under **Input → Movement**. Standing and seated play, physical crouch and T-pose calibration are available.
- Hard sprint reversals can still resist a direction change. Release and press sprint again if that happens.

**Arms, hands and weapon placement**

- The arm IK solver has better elbow stability and a steadier relationship between the tracked hand, wrist and gun. The Carbine stays closer to the palm during sprint and turns. You may still see brief drift during combined stick and head turns.
- Improved left- and right-hand grip poses, trigger-finger curl and two-handed support. The Screamer keeps the left arm under player control during charging. The Head Hunter has a fix for jumping away from the palm on unscoped shots.
- Tracked arms and finger animation carry through the Dead Echo flashback. Revisit the body fit if the reach feels wrong after changing your play position.

**Recoil and controller feedback**

- All seven campaign guns have individual visual recoil and shot vibration presets for each firing hand and each grip. Two hands steady the weapon. Charged bursts have a stronger kick, especially on the Carbine.
- In **Home → Weapon fit, recoil, haptics and turret → Weapon fit, recoil and shot haptics**, choose a gun, firing hand and grip. Adjust placement, kick, return speed, shot vibration, duration and two-hand support feedback. Set shot vibration to zero to mute it. Choose **Keep for this session** to try your edits. This panel changes the displayed model, not the aim or damage.
- Brushing the gun gives light feedback. Entering a grab or gesture zone gives a stronger cue. The default profile keeps setup guides hidden.

**Reloads, charging and controls**

- The Boneduster holds its open position more consistently, blocks firing while broken open and clicks on a fresh blocked squeeze. You can open and close it with the trigger held. The underside is easier to support with the second hand.
- The Head Hunter keeps manual reloads while zoomed. The Flailgun has a revised left-side lever zone. Fresh profiles include the updated Screamer charge position and radius.
- On Steam Frame, the dedicated bumper controls handle leash and charge. Squeezing a grip during normal play no longer doubles as those commands. Physical charge gestures and scripted prompts remain available.
- The launcher now gives more guidance about setup, turning, controller state and recovery. Keep the game window focused. If wireless startup leaves you on the desktop, confirm streaming and the active PC OpenXR runtime, focus the game and press **F5** once to retry.

## Install or update

1. Close the game and launcher. Back up your entire working launcher folder, including **runtime**. Keep that backup separate.
2. Extract the complete ZIP into a writable folder. For an update, merge the extracted folder's **contents** into your working launcher folder. A separate empty folder gives you fresh presets. Keep your old setup until you have confirmed the new one works.
3. Run **Start-Bulletstorm-VR.cmd**. Select Index, Steam Frame or Quest Touch. In **Install / Setup**, select your Full Clip Edition game and the included package, check the installation, review the action and apply the update. Extracting the ZIP alone leaves the previous game DLL installed.
4. Connect the headset to the active PC OpenXR runtime before choosing **Play**. Steam Frame needs PC streaming. Keep the game window in focus.
5. For the first fit, choose standing or seated, face forward and extend your arms sideways at shoulder height during the T-pose countdown. Apply and save. You can repeat the fit from the body settings.

The installer includes shared weapon fits and profile defaults. Your own body measurements, room setup and existing custom settings stay personal. A retained setting can differ from a fresh preset.

## Left temple shortcut and Echo Dropkits

- **Steam Frame** — In a skippable cutscene, bring the left controller beside your left temple, wait for the pulse and click the left thumbstick. Start with the stick released. The shortcut requests the game's View / Back action. Keep the controller clear of your headset. The menu button keeps its usual function.
- **Valve Index** — Bring the left controller beside your left temple and press the left touchpad after the pulse. The default near-head action is **View / Back** (two overlapping rectangles). Check your temple shortcut settings if you changed the mapping.
- **Echo Dropkit pods** — Connect using the leash when prompted. If the game asks for the two-rectangles button, it means **View / Back**. On Index, use the left-temple touchpad shortcut. On Frame, the temple click is limited to supported cinematic sequences. If a pod needs View / Back during normal gameplay, use a gamepad's View / Back button or the corresponding in-game keyboard prompt. Opening the VR settings menu won't satisfy that prompt.

## Mk2 weapon interactions

For Carbine and Flail switches, hold support grip, touch the fitted switch with the trigger released, then squeeze. Grip can start outside the zone. Other weapons use their fitted grip or stroke gestures. Each interaction is adjustable and optional. Y remains available. Manual reload and physical charge settings are separate.

You can place and resize grab zones using setup guides. The guides are hidden by default.

## Testing and known limits

This incremental beta focuses on gameplay. Developer playtesting covered the changes over several Steam Frame PCVR builds. The earlier campaign run on Index and the Frame prologue through saving Ishi and returning to Stygia are our baseline. The combined release was checked offline. A complete campaign replay on this package and broader Quest and Pico testing are still outstanding.

If something goes wrong, capture with **F8** while the symptom is visible, then create a Light report under **Diagnostics**. If VR never starts, a startup report is useful without F8. Check the report before sharing and tell us the headset, runtime, scene and what you saw. Nothing uploads automatically.

To roll back, close the game and launcher, restore your backed-up launcher folder and reapply its package through **Install / Setup**. You can also download the [previous r221 installer](https://github.com/CR4zyHoBb1T52P1Ck/BULLETSTORM_VR_DKMOD_RELEASES/releases/tag/v0.1.0-beta.1-frame-prologue-r221.1).

## Coming next

We're saving the rendering improvements for the next major patch, along with lots of other fun features. Thank you for the testing, detailed reports and patience that got us here. 💖

[Back to the download](#download)
