# Mouse Aim Flight Redux: Design

How the plugin works and why. The code follows this document.

## Scope

The mouse moves an aim point. Every physics frame, the plugin sets pitch, yaw and roll to bring the nose onto it. It draws a marker at the aim and one at the nose, and offers hotkeys and a settings window.

## Provenance

The original Mouse Aim Flight had two kinds of files:

- **BSD 2-Clause:** the vessel module and the scene addon. Their code is kept, adapted, in the files marked BSD under "Structure", each with that license's header.
- **All Rights Reserved:** everything else, meaning the controller, flight modes, settings and textures. All of it is replaced.

Replacement code is written from this document, never from the unlicensed files: not their structure, names, constants or tuning.

## Structure

One addon per flight scene runs mouse aim for the active vessel, since only that one is ever flown.

| File | Role | |
|---|---|---|
| `MouseAimPilot.cs` | Hotkeys, cursor, on and off, following the active vessel, sending inputs | BSD |
| `AimTracker.cs` | The aim point and free look | BSD |
| `AimCamera.cs` | The camera following the aim | |
| `ControlSurfaceBoost.cs` | The control surface speed-up | BSD |
| `AutopilotLockout.cs` | Keeping SAS and Atmosphere Autopilot off | |
| `AtmosphereAutopilot.cs` | Atmosphere Autopilot's master switch and surface speed, by reflection | |
| `UI/Hud.cs` | The on-screen markers | BSD |
| `UI/SettingsWindow.cs` | Toolbar button and settings window | BSD |
| `UI/ToolbarRegistration.cs` | Registering the toolbar button with Toolbar Controller | |
| `UI/ModWindow.cs` | Drawing windows through ClickThroughBlocker | |
| `UI/TuningOverlay.cs` | The tuning overlay | |
| `UI/Reticles.cs` | Marker textures | |
| `Settings.cs` | Player settings | |
| `Control/` | The controller, flight modes and terrain avoidance | |

Switching vessels, pausing or going on EVA turns mouse aim off. Leaving flight turns it off quietly.

## Frames and conventions

Geometry uses the vessel's `ReferenceTransform`: nose is `up`, canopy is `-forward`, right wing is `right`.

Angles come from `atan2` on those vectors, so signs follow geometry, not a library's handedness:

- **Pitch** is positive with the aim above the nose, and the pitch rate is `Cross(ω, nose) · canopy`.
- **Yaw** is positive with the aim right of the nose, and the yaw rate is `Cross(ω, nose) · right`.
- **Roll** is positive with the right wing down, and the roll rate is `Cross(ω, canopy) · right`.

`ω` is the root part's angular velocity. `FlightCtrlState` uses the same signs, as the kOS docs describe and KSP 1.12.5 confirms.

## Aim point

The aim sits 5000 m ahead of the centre of mass, fixed in world space so it stays put as the craft turns. The mouse moves it in the camera's frame, so right on the mouse is always right on screen. Sensitivity is in degrees per mouse step.

Keyboard pitch or yaw takes over, as in War Thunder: the aim stays put and the mouse still moves it, so the craft turns back to it on letting go. Keyboard roll takes over roll only. The right mouse button, or KSP's own mouse look, freezes the aim so the camera can move.

## Camera

With "Camera Follows Aim" on, KSP's flight camera swings round behind the aim, War Thunder style, so the mouse turns the view and the aircraft follows it.

- **Placing it:** the camera sits behind the aim, 8° above the line through it, and hands the position to `FlightCamera.SetCamCoordsFromPosition`, which works out heading, pitch and distance in the current camera mode's frame. KSP's camera always centres the vessel, so the aim shows 8° above the aircraft.
- **Up:** "above" is the camera's own up, so it matches the screen in every camera mode.
- **Smoothing:** it closes on its place with a 0.08 s time constant, in real time so physics warp doesn't change the feel. The direction is kept by the mod rather than read back, so a camera mode that turns with the vessel can't drag it off the aim.
- **Keyboard:** pitch or yaw keys fly the craft while the aim and camera stay where the player is looking, as in War Thunder.
- **Left alone:** in free look, while another vessel or a part has the camera, outside the flight camera, or while another mod has taken it over. Zoom, camera modes and KSP keeping the camera out of the ground work as before.

## Controller

Three stages, each axis on its own.

### Guidance

Turns the aim into an angle error per axis.

- **Pitch:** the aim's angle above the nose. Once banking toward the aim, it pulls by the whole angle off the nose, scaled by how well the bank has put the aim overhead, and never pushes while rolling.
- **Roll:** wings level below `bankBlendStart` degrees off the nose, fully banked toward the aim above `bankBlendEnd`, blended as directions in between so nothing wraps at ±180°. Wings level fades out between 30° and 10° from straight up or down, where it means nothing, and roll holds still there instead.
- **Bank limit:** `maxBank` caps the bank. When the aim would need more, pulling at it climbs or dives as much as it turns, so the turn seeks the aim's height instead: banked toward its side, with pitch working on the difference in height over the cosine of the bank. It blends in over the first 15° past the limit.
- **Yaw:** trims the last few degrees, fading as the bank takes over, plus a sideslip term to keep turns coordinated. Once committed to the bank it also follows the flight path's yaw rate, the yaw rate plus the change in sideslip. A turn short of 90° of bank needs the nose to yaw as well as pitch, and without it the turn skids.

All of this fades in between 0.3 and 1.5 kPa of dynamic pressure. Below that, as in space, pitch and yaw point straight at the aim, roll holds still, and the flight limits are off.

### Attitude loop

Turns angle error into a target rate.

- **Lead:** it works on the error left once the controls catch up, `error - rate · (rateResponse + controlLag)`, so it eases off before the target rather than after.
- **Rate:** the smaller of `error / attitudeResponse` and the braking curve `sqrt(2 · a · |error|)`, where `a` is `brakingShare` of the available angular acceleration. That's the fastest rate it can still stop from in time.
- **Moving target:** a target that moves, like the flight path yaw follows, adds its own rate, and the lead counts only the rate relative to it.
- **Limits:** `maxPitchRate`, `maxYawRate` and `maxRollRate`. Pitch is also capped at `maxG · g / airspeed`, halved when pushing, unless `maxG` is 0.
- **Angle of attack:** it only grows while the nose turns faster than the flight path. Near `maxAoA`, or `maxNegativeAoA` when pushing, pitch rate is capped at the flight path's rate, the pitch rate less the change in angle of attack, plus what closes the remaining margin over `attitudeResponse`. The margin is taken from where the angle of attack will be after `rateResponse + controlLag`. A turn held at the limit keeps turning, and one past it backs off. The changes in angle of attack and sideslip are measured each step and low-pass filtered over 0.1 s.

### Rate loop

Turns rate error into stick input, incrementally. It measures the angular acceleration it's actually getting and adds the shortfall over authority. The wanted acceleration is `rateError / rateResponse`.

Measuring beats modelling here. A stable plane needs a lot of held elevator to keep pitching, and a loop that only scales rate error by authority never gets there at speed. Measuring folds stability, trim and damping into the feedback.

- **Acceleration:** change in rate per frame, low-pass filtered.
- **Controls:** modelled as following the inputs with a `controlLag` delay, then passed through the same filter so the two line up. Controls that move at a fixed speed, like Atmosphere Autopilot's surfaces, are modelled at that speed instead, blended by their share of the axis's torque. Otherwise the loop keeps adding input while they catch up on a big change, then overshoots.
- **Gain:** `controlGain` scales each step. Too-high authority only slows it; too-low overshoots, which a gain below 1 guards against.
- **Pilot override:** the input the vessel actually got is fed back, so an axis resumes smoothly when the pilot lets go.

### Authority

Torque over moment of inertia, per axis.

- **Torque:** the sum of `ITorqueProvider.GetPotentialTorque` over the vessel, taken as x pitch, y roll and z yaw, with positive and negative averaged. RCS only counts while it's on. Refreshed a few times a second, since it changes with airspeed.
- **Inertia:** summed from the part rigidbodies about each axis through the centre of mass. That's each part's own inertia on the axis, plus mass times distance squared. Refreshed about once a second.
- **Floor:** a minimum keeps the division sane on axes with nothing to steer them.
- **Fixed-speed share:** the part of each axis's torque from Atmosphere Autopilot's surfaces, and their speed, for the rate loop's controls model.

## Flight modes

A mode is a set of limits and response times for the same controller, read from `MOUSE_AIM_FLIGHT_REDUX_MODE` nodes in `GameData/MouseAimFlightRedux/FlightModes.cfg`. ModuleManager can patch them. Each game starts in the first, and the mode hotkey cycles them in file order. The settings window can reload the file without a restart, though that reload skips ModuleManager.

| Key | Unit | Meaning |
|---|---|---|
| `name` | | shown on screen |
| `maxPitchRate`, `maxYawRate`, `maxRollRate` | °/s | rate limits |
| `maxG` | g | pull limit, halved when pushing, 0 for none |
| `maxAoA`, `maxNegativeAoA` | ° | angle of attack limits |
| `maxBank` | ° | bank limit |
| `bankBlendStart`, `bankBlendEnd` | ° | where the bank starts and finishes committing |
| `attitudeResponse` | s | attitude loop time constant |
| `rateResponse` | s | rate loop time constant |
| `controlLag` | s | how long the controls take to follow |
| `controlGain` | | share of each correction made at once |
| `brakingShare` | | share of the angular acceleration the braking curve counts on, 0.5 by default |

Four modes ship, in this order: **Normal** for general flying, **Aggressive** for aerobatics and combat, **Unlimited**, with no load limit and the angle of attack limit at 30°, where stock wings make the most lift, and **Cruise** for gentle, level-seeking long flights.

## Terrain avoidance

Keeps the craft out of the ground at the last moment, like a fighter jet's automatic ground collision avoidance. Off by default, switched on in the settings. It stands down with the gear down, landed or splashed, and below 1.5 kPa, where there's no lift to count on.

- **Prediction:** ten times a second, or every physics step once a recovery would clear by less than 60 m, it follows the recoveries it could fly if it took over now. First 0.3 s to take over and unload, then the roll that points the lift upward, then a pull that builds over the response times and pitch authority to the most the craft allows, then a climb for 5 s. Upright, the pull carries on while rolling. More than a quarter turn over, it fades first. The roll counts on the fastest the craft has been seen rolling, at least 60°/s. Speed trades with height, but lift is never assumed to grow as a dive speeds up, since airbrakes or drag may stop it. The path is checked against the ground every 0.25 s.
- **Climbs:** 15°, 30°, 45° and 60°, gentlest first. Flat ground only needs the first, and a mountain face needs one steeper than its slope. Diving steeply, pulling through toward where the canopy faces is tried too.
- **Limits:** predictions plan on at least Normal's limits, response times, gain and bank blend, or the mode's own where they're stronger, since a gentle mode's limits would make every recovery start early. The pull-up itself flies by at least the shipped Unlimited mode's, built in so editing Unlimited can't weaken it: no load limit and 30° of angle of attack. That lasts until the flight path reaches the climb, or 3 s after a prediction last came within 20 m, then the rest of the recovery flies by Normal's. Planning on Normal's and pulling by Unlimited's leaves the harder pull as margin, without taking over any later. In a fast dive the pull-up can reach well past 10 g.
- **Taking over:** when even the best recovery would come within 20 m of the ground, it takes over and flies the gentlest climb that clears by 40 m, or the best if none does. The HUD shows PULL UP. The nose is aimed above the climb by however far it sits above the flight path, and never below the climb the path already has. Holding a pitch or yaw key still overrides it.
- **Handing back:** once climbing, and once a dive toward the pilot's aim, from rolled right over, could itself be recovered with 40 m to spare. Aiming into the ground keeps it climbing until then, rather than letting it scrape along.
- **The ground:** the body's height map through `CelestialBody.TerrainAltitude`, with the sea as the floor on bodies that have one. It always looks ahead, however high the craft is above the ground below. Buildings aren't included.
- **What the craft can do:** learned while flying. Lift against angle of attack, per unit of dynamic pressure, is fitted with a straight line over about 5 s, so it holds at any speed and copes with wings set at an angle. Pitch input against angle of attack, taken only while the angle holds steady, shows where the elevator runs out on a craft that can't reach the mode's limit. Until the wings have been seen working, a 2 g pull is assumed.

## Tuning overlay

A window for tuning flight modes, switched on in the settings. It shows the last physics step the controller flew, and while mouse aim is off it keeps showing the last flight.

- **Top:** mode, airspeed, dynamic pressure, angle of attack, sideslip and G, then how far aircraft behaviour has faded in and how far the bank has committed toward the aim.
- **Camera:** the camera mode, whether it follows the aim, its pitch against the limits KSP holds it to, and its distance.
- **Terrain:** whether terrain avoidance is off, watching or pulling up, and whether by Unlimited's limits, how close its predicted recovery comes to the ground, the pull it counts on and whether that's learned or assumed, the height above the ground next to KSP's radar altitude, and how long the predictions took.
- **Per axis:** the angle error, the rate asked for against the rate flown, and the limits the request is held to. When it's held at one, what set it: Rate, G or AoA. Then the input as it reached the vessel, the authority, and the fixed-speed share.
- **Graphs:** 5.6 seconds per axis of the rate asked for, the rate flown, the input and the limits. Rates are scaled to 1.25 times the mode's rate limit and inputs to full travel. Anything off the scale runs along the edge.

Reading it:

- **Rate flown overshoots and rings around the rate asked for:** the rate loop is too eager. Lower `controlGain` or raise `rateResponse`, or raise `controlLag` if the surfaces are slower than it assumes.
- **Rate asked for reverses late and the error crosses zero:** the attitude loop brakes too late. Lower `brakingShare` or raise `attitudeResponse`.
- **Input at full travel and the rate still short:** the craft is out of authority. No setting fixes that.
- **Pitch held by G or AoA:** the mode's limits are doing their job.

## Settings

Saved to `GameData/MouseAimFlightRedux/PluginData/Settings.cfg`, which KSP doesn't load as config and updates never overwrite. Anything missing uses the default.

| Key | Default | |
|---|---|---|
| `version` | 2 | file format. Files from before 2 with `toggleKey` P, the old default, move to Y |
| `toggleKey` | Y | mouse aim on and off |
| `modeKey` | O | next flight mode, read only while mouse aim is on |
| `mouseSensitivity` | 1 | degrees per mouse step |
| `invertX`, `invertY` | False | |
| `reticle` | Crosshair | nose marker: Crosshair, Cross, Dot or None |
| `reticleOpacity` | 1 | |
| `reticleSize` | 0.75 | aim ring size, as a fraction of 1/32 of the screen width. The nose marker is half that |
| `keepAtmosphereAutopilotOff` | True | see "Other autopilots", shown only with Atmosphere Autopilot installed |
| `avoidTerrain` | False | see "Terrain avoidance" |
| `cameraFollowsAim` | False | see "Camera" |
| `tuningOverlay` | False | shows the tuning overlay |

To bind a hotkey, click its button and press a key. Escape cancels. "Reset to defaults" asks once more, then puts every setting above back to its default. Flight modes are untouched.

## Control surface speed-up

While mouse aim is on, stock control surfaces move 3.5 times faster and ease into position, which suits many small corrections. Each surface's own values are saved and put back exactly. Surfaces docked on while it's on are sped up as they arrive, and decoupled ones get their values back at once. Not applied under Ferram Aerospace Research, which drives its own surfaces. Only stock modules are sped up: `ModuleControlSurface` and its stock subclasses. Other mods' replacements keep their own movement, since the controller is tuned against stock surfaces. Atmosphere Autopilot replaces every stock control surface with its own at load, even when switched off, and those wobble when sped up.

## Other autopilots

Stock SAS and Atmosphere Autopilot steer through the same pitch, yaw and roll. SAS is always kept off while mouse aim is on. Atmosphere Autopilot is too, unless `keepAtmosphereAutopilotOff` is false:

- **Turning on** records whether each was on, then switches it off.
- **While on,** either one switched back on, by its key or anything else, goes off again in `LateUpdate`, before the next physics step.
- **Turning off** switches back on whichever was on and was switched off. Atmosphere Autopilot goes first, since it switches SAS off as it starts. Nothing is restored on a destroyed vessel.

Mouse aim flies in `OnPreAutopilotUpdate`, the earliest of the vessel's control callbacks going by their names and by how kOS and Atmosphere Autopilot use them. Atmosphere Autopilot flies in `OnAutopilotUpdate`, so when both are on it always runs second, reads mouse aim's output as the pilot's stick and flies that. Callbacks on one delegate run in the order they were added, which changes with vessel switches, so sharing `OnAutopilotUpdate` would not keep that order.

The default keys stay clear of Atmosphere Autopilot's. Its master switch is P, so mouse aim toggles with Y. Its fly-by-wire moderation toggle is O, read only while its fly-by-wire is on, and the mode key O is read only while mouse aim is on, so each press reaches one of them unless they fly together.

Atmosphere Autopilot is optional and reached by reflection, through public members only: `AtmosphereAutopilot.Instance`, `getVesselModules(Vessel)` and `TopModuleManager.Active`, plus `mainMenuGUIUpdate()` to refresh its toolbar button, and the constant `SyncModuleControlSurface.CSURF_SPD`, the speed its surfaces move at when not set to ease. Checked against 1.6.1. If any is missing or throws, it's left alone for the rest of the session, with one log line.

## Windows and toolbar

The plugin needs ClickThroughBlocker and Toolbar Controller, both by linuxgurugamer. It declares both as KSP assembly dependencies, so KSP loads them first, and skips the plugin with a warning in the log when either is missing.

- **Windows:** the settings window and the tuning overlay are drawn through ClickThroughBlocker, which locks the game's controls while the pointer is over one, so a click there doesn't also reach the game. Not while mouse aim holds the cursor: nothing can be clicked then, and the pointer held in place over a window would lock keyboard flying, throttle and staging until mouse aim let go.
- **Toolbar button:** added through Toolbar Controller, which puts it on the stock toolbar, Blizzy's, or both, as the player picks in its settings. It's registered at the main menu, since Toolbar Controller only adds buttons it knows about.
- **Icons:** Toolbar Controller only loads icons from files, so they ship as `Textures/ToolbarIcon38.png` for the stock toolbar and `Textures/ToolbarIcon24.png` for Blizzy's: a white ring with a dot in it, drawn the same way as the markers.

## Markers

Drawn into textures the first time they're needed, from signed distance functions, antialiased over one pixel. No image files ship for them. Each mipmap is drawn from the shapes at its own size, so markers drawn small stay clean. The nose marker is drawn at half the aim ring's size, so it sits inside it.

The Crosshair nose marker has a white centre dot and four arms with a gap between them. The outer half of each arm is a rounded rectangle of half see-through medium grey. The dot and those tips are outlined in black at 75% opacity, and the inner half of each arm is the same black, so it shows against bright sky and dark ground alike.

## Tests

`src/MouseAimFlightRedux.Tests` flies the controller and terrain avoidance against a simulated aircraft, outside KSP, with NUnit:

```
dotnet test src/MouseAimFlightRedux.Tests
```

It needs `KSPRoot` like the plugin, for Unity's vector maths. Nothing from KSP itself loads, so the camera is tested only for where it sits against the aim. The controller reads a vessel through `IVesselDynamics`, which `VesselDynamics` measures in game and the simulator fills instead. Terrain avoidance reads the ground through `ITerrain`, which is the body's height map in game and flat ground with an optional ridge in the tests.

- **Simulator:** a rigid airframe at a constant airspeed, stepped every 0.02 s. Each axis turns under its control surfaces, reaction wheels, stability and damping. Surfaces either ease into position or move at a fixed speed, like Atmosphere Autopilot's. Lift, side force and gravity turn the flight path. Lift is linear, with no stall.
- **Airframes:** a light fighter, also flown at 100 and 250 m/s, a cargo plane, a slightly unstable fighter, one with Atmosphere Autopilot's surfaces, one whose authority is misjudged by double and by half, one with random errors on every measurement, one with its wings set at an angle, and a probe in space.
- **Modes:** read from the shipped FlightModes.cfg, so tuning is tested as players get it. An unknown key fails the load.
- **Checks:** every mode settles on aims up to 150° off and straight up, then holds still. It holds level flight, keeps to its angle of attack, load and bank limits, points at the aim in space without rolling, levels out cleanly after the pilot lets go of roll, and turns with noisy measurements hardly more jittery than it holds level. The load limit caps how fast the flight path turns, so gravity can add up to 1 g on top of it.
- **Terrain checks:** every mode pulls up by Unlimited's limits then carries on by Normal's, pulls out of 30° to 90° dives, climbs over a ridge and over 30° and 45° mountain faces, leaves low level flight alone, takes over in a low turn only when the same turn without it would have come close to the ground, stands down with the gear down, and learns the craft's pull to within 10%. Here the simulated craft trade speed with height, with thrust and drag bringing them back to cruise speed over 10 s.

With `--logger "console;verbosity=detailed"`, each flight prints its settle time, angle of attack, G, bank and input activity, and each terrain flight its lowest height and takeovers, for comparing tuning changes.

GitHub Actions compiles the plugin and the tests on every change to the source or GameData (`.github/workflows/build.yml`), and keeps the built mod as a download. It can't run the tests: it compiles against KSP 1.12.5 DLLs with the code stripped out, and the tests need Unity's real vector maths, so run them before pushing.

## Compatibility

- **KSP:** any 1.12 release, and 1.13 through KSP Retooled. One build covers both, compiled against 1.12.5 for .NET Framework 4.7.2. Retooled's Unity 6 moved `Event` to another assembly and still finds it at the old place, but 1.12 can't find it at the new one, so never compile against Retooled. KSP before 1.8 ran .NET 3.5, so it can't load there.
- **Ferram Aerospace Research:** detected by assembly name, and the speed-up is skipped.
- **Atmosphere Autopilot:** detected by assembly name and kept off unless the player lets them fly together, see "Other autopilots".
- **ClickThroughBlocker, Toolbar Controller:** required, see "Windows and toolbar". Built against ClickThroughBlocker 2.1.10 and Toolbar Controller 0.1.9.
