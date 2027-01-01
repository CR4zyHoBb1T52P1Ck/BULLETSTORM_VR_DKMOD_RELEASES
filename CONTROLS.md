# Controls and weapon tuning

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

## Left temple shortcut and Echo Dropkits

- **Steam Frame** — In a skippable cutscene, bring the left controller beside your left temple, wait for the pulse and click the left thumbstick. Start with the stick released. The shortcut requests the game's View / Back action. Keep the controller clear of your headset. The menu button keeps its usual function.
- **Valve Index** — Bring the left controller beside your left temple and press the left touchpad after the pulse. The default near-head action is **View / Back** (two overlapping rectangles). Check your temple shortcut settings if you changed the mapping.
- **Echo Dropkit pods** — Connect using the leash when prompted. If the game asks for the two-rectangles button, it means **View / Back**. On Index, use the left-temple touchpad shortcut. On Frame, the temple click is limited to supported cinematic sequences. If a pod needs View / Back during normal gameplay, use a gamepad's View / Back button or the corresponding in-game keyboard prompt. Opening the VR settings menu won't satisfy that prompt.

## Controller diagnostics

See CONTROLLER-CAPTURE.md: QUICK/HOME capture button, menu-only held upper-face-button chord and empty-hand overhead grip+trigger capture. Capture shortcut tuning is on HOME. Ring defaults off.

## Recovery controls

HOME > Resume game / close mod menu is the explicit guarded resume action. Steam Frame bumpers use the documented bumper/click binding. Physical reload/charge guides default off; enable setup visualizers only while tuning. Use the launcher CREATE SUPPORT REPORT button for problems; F8 is helpful but optional. Do not press F7 as a mandatory launch step; on non-Quest profiles it toggles motion input.

## Controls and manual reloads

The launcher's **CONTROLS** page reads the selected saved profile. In-headset **INPUT** permits remapping; active edits/contextual bindings can differ from a printed table. Index has campaign testing. Frame has early campaign testing.

## Valve Index

- Left stick: headset-relative movement. Right stick: turn; movement/turn deadzones and smoothing are configurable.
- Dominant trigger: fire. Offhand/native LT remains available for aiming and progression prompts. Y enables charged/alternate fire where supported.
- Grips: grab/interact with a nearby ring/zone, support a gun for two-handed aim, grab the appropriate reload part, or transfer a gun. For handoff, grip with the receiving hand and release the holding hand; release triggers before firing again.
- Hold right thumbstick click: spatial weapon wheel. Point toward a slice and release; extended angular zones allow quick selection outside the drawn circle. Arsenal mode exposes earned/unlocked weapons.
- Left touchpad down: leash; up: Thumper. Right touchpad up/down provides distinct native menu shortcuts. Near-head haptic shortcuts take priority over ordinary pad actions.
- Both thumbstick clicks or F6: recenter. The optional lower-body/groin grip zone also recenters; its height/radius/haptics are configurable.
- Kick/slide/crouch and contextual native actions remain mapped by the saved profile; inspect CONTROLS/INPUT rather than assuming Xbox labels match a particular headset button. An owned alternating-trigger climb/QTE temporarily routes physical LT/RT; release both on entry.
- Holographic menu pointers use trigger selection; grip moves/resizes panels. Grabbing an interaction ring requests the game's original action. Touch/grip guides and haptics are configurable.

## Reloads

Manual reload is on by default. Grab ammo from the chest pouch, interact with the visible reload part/receiver and complete the weapon's stages. Generous zones, flick sensitivity, pull travel and per-hand/per-weapon placement are adjustable in the mod menu. Native/automatic reload can be enabled if preferred.

- **Peacemaker Carbine:** grab/remove magazine, fetch/insert replacement, then rack.
- **Screamer:** deliberate flick open, fetch/insert rounds, flick closed.
- **Boneduster:** deliberate break-open flick, fetch/insert shells, deliberate close flick.
- **Head Hunter:** unlock at the scope, slide grip, remove/replace the ammo assembly, close the grip. The lower grip remains available for two-handed handling. Scope/bullet-camera and bullet-steering input options are configurable.
- **Flailgun:** grip the lever on the left side and pump down/up; other shell areas support two-handed handling. Move the gun against the lever pull for a natural stroke.
- **Bouncer:** retrieve a ball, place it at the receiver and release; repeat per ball. A deliberate fire input abandons an unfinished/missed insertion without granting ammo; release fire/grip before fetching a fresh ball.
- **Penetrator:** fire a single shot, fetch a dart, place it anywhere along the open rail and release to close. Held-trigger behavior is noted in KNOWN-ISSUES.

## Recovery and captures

F5 retries VR; F6 recenters; F8 records diagnostics; F10 returns flat. Quit or Alt+F4 ends the game. Closing the launcher never ends the game. Use the flat/menu fallback or a gamepad for a still-unqualified progression input and include an F8 report.

## Physical charge interactions — Mk2

Default-on for new profiles and optional globally/per weapon. For Carbine and Flail, hold support grip, enter the fitted switch with trigger released, then squeeze. Right-held gun uses left support trigger; left-held gun uses right support trigger. Grip may begin outside the zone. Held-trigger entry needs neutral release before arming. Y remains available. Other weapons use fresh grip in a fitted sphere/box followed by a deliberate configured stroke. See PHYSICAL-CHARGE-MK2.md for the seven-weapon defaults and tuning. Setup guides hide with the menu and are off in the final preset.
