# Drone intercept demo videos (all simulated)

27 demo videos (about 0.9 GB) of a simulated camera-guided drone intercepting a thrown frisbee disc and, later, a foam glider.

**Every result in every video is simulated.** None of these are real flights: the drone is not built yet. Each clip shows one chosen throw (an example), not a catch rate. The rates quoted below come from batches of simulated throws.

The videos are not in the git history. They are attached to the release [`demo-videos-v1`](https://github.com/fmaleev/drone-intercept-demo-videos/releases/tag/demo-videos-v1) and each is linked below. The repo is private, so the links work only when signed in to an account with access.

## How the iterations are grouped

The iteration numbers and dates below are a grouping made for this README from the file modification dates and the notes beside the videos. They are not labels from the original project. File dates are modification times and can differ slightly from dates quoted in the notes. Where a video has no note and no README entry, the entry says so and only states what the file name supports.

## Overview

| Iteration | What changed | Videos |
|---|---|---|
| 1 | First four simulated disc passes, in two versions | 8 |
| 2 | Side-curving throws | 4 |
| 3 | Photoreal scanned field | 2 |
| 4 | New camera model, 30 m/s racer | 3 |
| 5 | Switch from disc to glider | 3 |
| 6 | Vision-tracking HUD and extra cameras | 3 |
| 7 | Spectator view, long chases, faster gliders | 3 |
| 8 | Obstacle avoidance (tree dodge) | 1 |

## Common setup (from the original notes)

- **Drone:** simulated 250 g, 3-inch racer (thrust-to-weight 4.8). Iterations 1 and 2 use a 20 m/s top speed, an early guess. Later iterations use a 30 m/s racer.
- **Camera loop:** one fixed forward camera tilted 25 deg up, 60 fps on one simulated CPU core, 17 ms latency. A small CNN finds the target, a tracker follows it, and guidance (MPC intercept, then proportional-navigation homing at close range) flies the drone. Frames are dropped while the simulated core is busy.
- **Catch zone:** a pass within 0.3 m counts as a catch.

## Iteration 1: first four disc passes (6 Dec, folder "Pass 1")

Four throws, each in two versions at 1920x1080. The `hero_` versions (about 30 s) are the ones to start with: a legend, the whole pass in real time (about 2 s), a 0.3x slow-motion replay from a chase camera, the same seconds through the drone camera showing what the CNN and tracker did, and the return home at 3x. Captions mark the release, lock-on, switch to terminal homing and closest pass. The numbered versions (about 25 s) are the analysis view: all panels throughout, 0.25x through the chase, 2x for the return home. These four throws were picked as clean passes, not typical ones.

| Video | Scene | Wind | Closest pass | Drone top speed | Size |
|---|---|---|---|---|---|
| [hero_1_open_field_wind_2.8.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/hero_1_open_field_wind_2.8.mp4) | open field | 2.8 m/s | 0.04 m | 7.4 m/s | 21.8 MB |
| [hero_2_open_field_wind_3.5.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/hero_2_open_field_wind_3.5.mp4) | open field | 3.5 m/s | 0.05 m | 7.6 m/s | 19.8 MB |
| [hero_3_cluttered_park_wind_3.3.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/hero_3_cluttered_park_wind_3.3.mp4) | park with people, cars, buildings, decoy discs, still birds, balloons | 3.3 m/s | 0.08 m | 8.1 m/s | 24.5 MB |
| [hero_4_clutter_and_flying_birds.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/hero_4_clutter_and_flying_birds.mp4) | throw 1 again, in clutter with flying birds | 2.8 m/s | 0.04 m | 6.9 m/s | 26.7 MB |
| [1_open_field_wind_2.8.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/1_open_field_wind_2.8.mp4) | analysis view of hero_1 | 2.8 m/s | 0.04 m | 7.4 m/s | 13.2 MB |
| [2_open_field_wind_3.5.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/2_open_field_wind_3.5.mp4) | analysis view of hero_2 | 3.5 m/s | 0.05 m | 7.6 m/s | 12.7 MB |
| [3_cluttered_park_wind_3.3.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/3_cluttered_park_wind_3.3.mp4) | analysis view of hero_3 | 3.3 m/s | 0.08 m | 8.1 m/s | 17.9 MB |
| [4_clutter_and_flying_birds.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/4_clutter_and_flying_birds.mp4) | analysis view of hero_4 | 2.8 m/s | 0.04 m | 6.9 m/s | 18.7 MB |

The pairing of each numbered clip with its hero clip follows the file names and the original folder README.

## Iteration 2: side-curving throws (6 Dec)

Throws 3 and 4 again, in the same scenes, wind and drone start, but the disc now glides forward and curves to the side instead of floating out and drifting back.

| Video | What it shows | Closest pass | Drone top speed | Size |
|---|---|---|---|---|
| [hero_3b_cluttered_park_side_throw.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/hero_3b_cluttered_park_side_throw.mp4) | As throw 3. Flat throw, 12.4 m forward, curves 6 m to the side, peaks at 4.4 m. Wind 3.3 m/s. No captions; the drone-camera part runs at 0.2x. A dropped frame is not shown: the last processed frame stays on screen. | 0.04 m | 9.6 m/s | 31.5 MB |
| [hero_4b_birds_side_throw.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/hero_4b_birds_side_throw.mp4) | As throw 4. 12.9 m forward, curves 20 m toward the drone's side, peaks at 6.4 m. Wind 2.8 m/s. Same no-captions format. | 0.09 m | 10.0 m/s | 33.4 MB |
| [3b_cluttered_park_side_throw.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/3b_cluttered_park_side_throw.mp4) | No note or README entry. By name and date, the same throw as hero_3b; the layout (probably the analysis view) was not checked. | not documented | not documented | 19.7 MB |
| [4b_birds_side_throw.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/4b_birds_side_throw.mp4) | No note or README entry. By name and date, the same throw as hero_4b; the layout was not checked. | not documented | not documented | 20.8 MB |

Selection: the side-curving throws were picked from 42 screened variants, of which 11 passed within 0.3 m. Throw 3b needed the launch prior set to a flat throw (0.15 rad instead of 0.45); with the default prior the pre-lock search missed the disc. In the scene with flying birds, all 18 variants that curved away from the drone failed.

## Iteration 3: photoreal scanned field (7 Dec)

The disc throw is placed in a photoreal Gaussian-splat scan of a field (scan 1994c65c, CC BY, never used in training).

| Video | What it shows | Size |
|---|---|---|
| [scan_open_field_v1.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/scan_open_field_v1.mp4) | No note or README entry. By name, a first version of the open-field scan scene. | 29.5 MB |
| [scan_field_with_sky_v2.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/scan_field_with_sky_v2.mp4) | No note of its own. The README names it as the source of the throw reused in scan_new_camera_model_30ms, so it is the same scan throw with the previous camera model (inferred; the README gives 0.157 m for that throw with the previous model on a 20 m/s racer). | 29.4 MB |

## Iteration 4: new camera model, 30 m/s racer (7-8 Dec)

The CNN is replaced by the new camera model `cnn_g0_sim` (from the long cluster training run, 2026-12-08), and the racer's top speed goes from 20 to 30 m/s.

| Video | What it shows | Closest pass | Size |
|---|---|---|---|
| [5_new_camera_model_30ms_clutter.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/5_new_camera_model_30ms_clutter.mp4) | Park clutter at the new default level (x0.75), 30 m/s racer, new camera model, wind 3.1 m/s. A typical catch, not hand-picked: 2 of 4 recorded throws passed within 0.3 m. Drone top speed 11.6 m/s. | 0.16 m | 18.4 MB |
| [scan_new_camera_model_30ms.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/scan_new_camera_model_30ms.mp4) | The new camera model in the photoreal scan, same throw as scan_field_with_sky_v2. The CNN found the disc in 73 of 102 visible frames (15 of 47 before), with no false detections (3 before). One throw, not a measured rate. | 0.064 m (0.157 m with the previous model on the 20 m/s racer) | 28.3 MB |
| [scan_homing_explained_30ms.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/scan_homing_explained_30ms.mp4) | An explainer of that throw, recorded again with the full control chain logged at 100 Hz. Shows the chase camera with the line of sight, MPC meeting point and commanded acceleration; the drone camera as the CNN saw it; the guidance law in use (MPC far out, proportional navigation inside 3 m); and one command traced from pixels to the 4 motor commands, with four charts. 0.2x slow motion with pauses at the PN switch and closest pass, 2x for the trip home. The thrower keep-out barrier (2.5 m) braking the drone on the way home is the safety filter working, not a fault. | 0.069 m (frame drops depend on CPU timing, so reruns differ slightly) | 39.9 MB |

Rates behind clip 5 (simulated): on 1200 fresh throws at 30 m/s the new model catches within 0.3 m in 79% of throws in clutter x0.75, against 72% for the previous model. With a model of a real, noisier camera the figures are 38% against 28%.

## Iteration 5: switch from disc to glider (7-8 Dec)

The target becomes a foam glider. The two documented clips use the photoreal scan 1994c65c and the 30 m/s racer.

| Video | What it shows | Closest pass | Size |
|---|---|---|---|
| [glider_scan_hud_v1.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/glider_scan_hud_v1.mp4) | No note or README entry. By name and date, an early glider HUD clip on the scan, before the explainer below. | not documented | 25.3 MB |
| [glider_scan_homing_explained_30ms.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/glider_scan_homing_explained_30ms.mp4) | The same explainer layout as scan_homing_explained_30ms, with the foam glider instead of the disc. Glider scan net "glider + scan" at threshold 0.325. PN homing from +0.83 s; glider found in 45 of 51 visible frames; 9 of 65 camera frames dropped. The second of two throws tried on the scan, after a screen of 58 held-out throws (32 of 58 within 0.3 m there). One throw, not a rate. | 0.225 m at +1.06 s | 30.6 MB |
| [glider_in_flight_spotted_and_caught.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/glider_in_flight_spotted_and_caught.mp4) | Starts with the glider already in the air, gliding in from 8-15 m away outside the camera's view while the drone hovers. There is no launch guess, so the CNN searches every full frame, and a track counts only once its bearing has moved more than 3 deg (a static tree's does not). Throw 28033: glider first visible at +0.57 s (6.1 m), target chosen at +1.77 s, PN homing from +2.88 s. Found in 91 of 108 visible frames; 82 of 208 camera frames dropped. Almost all at 0.2x, home at 2x. Picked from 3 tries after a screen; the screen rates within 0.3 m are 0.425 (plain) and 0.275 (moderate), against 0.965 for a drone given the glider's true position. About 1 in 6 gliders never enter a hovering drone's view. | 0.237 m at +3.44 s | 54.9 MB |

## Iteration 6: vision-tracking HUD and extra cameras (12 Dec)

One throw (seed 41098, scan 9baef54b, a city square, glider already in flight 8-15 m away, in-flight loop as adopted on 12 Dec). Target chosen at +0.96 s, 10.6 m away; closest pass 0.161 m at +3.21 s. The glider was found in 141 of 153 visible processed frames; 317 of 600 camera frames were dropped. One throw, not a rate.

| Video | What was added | Format | Size |
|---|---|---|---|
| [glider_vision_track_hud.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/glider_vision_track_hud.mp4) | The drone-camera view with a vision-tracking HUD. Every target number (range, speed, closure, lock box) is the drone's own tracker estimate, with the simulator's true value printed beside it. Rebuilt on the in-flight loop as adopted on 12 Dec, replacing an earlier 10 Dec clip of another throw (not in this repo). | 1440x1080, 30 fps, 20.2 s, 0.22x | 38.7 MB |
| [glider_vision_track_hud_multiangle.mp4](https://github.com/fmaleev/drone-intercept-demo-videos/releases/download/demo-videos-v1/glider_vision_track_hud_multiangle.mp4) | The same recording with two more cameras on the right: a chase camera behind the drone and a side camera at a fixed standing spot that pans and zooms to keep drone and glider in frame. | 1920x1080, 30 fps, 20.2 s, 0.22x | 48.6 MB |
| [glider_vision_track_hud_multiangle_replay.mp4](https://github.com/fmaleov/drone-intercept-demo-videos/releases/download/demo-videos-v1/glider_vision_track_hud_multiangle_replay.mp4) | The multiangle clip with a 1x (real time) replay of the same span appended after the 0.2x slow motion. | 1920x1080, 30 fps, 26.8 s | 65.8 MB |

## Iteration 7: spectator view, long chases, faster gliders (12 Dec)

These three share one layout: the drone camera with HUD on the left (1440x1080) and, on the right, a chase camera, a spectator (a bystander filming the catch on a phone) and a side camera, first in 1/3x slow motion and then in a 1x replay. Each is one chosen throw, picked by a rule written before the data was read, from throws the loop caught. The scan is 1994c65c and the net is the scan net `cnn_glider_scan_air2.pt` at 0.22.

| Video | What was added | Closest pass | Size |
|---|---|---|---|
| [glider_long_chase_spectator_replay.mp4](https://github.com/fmaleov/drone-intercept-demo-videos/releases/download/demo-videos-v1/glider_long_chase_spectator_replay.mp4) | The spectator view, the 1x replay and a longer chase. Seed 108905, chosen from the top decile of chase length (3.71 s from lock to pass in the clip; the baseline median is 2.02 s). Baseline: 820 of 1000 throws within 0.3 m. 26.4 s. | 0.077 m at +5.43 s | 62.4 MB |
| [glider_1.5x_tuned_long_chase_spectator_replay.mp4](https://github.com/fmaleov/drone-intercept-demo-videos/releases/download/demo-videos-v1/glider_1.5x_tuned_long_chase_spectator_replay.mp4) | Glider at 1.5x speed (2.25x the mass, same shape and trim). The loop is tuned for it: the tracker is given the glider's wing loading at this speed and the homing switch is at 9 m instead of 3 m. Seed 120863, chase 4.05 s, lock range 11.73 m. Rate on 1000 throws: 832 within 0.3 m (83.2%). 25.8 s. | 0.071 m at +4.81 s | 59.5 MB |
| [glider_2x_tuned_spectator_replay.mp4](https://github.com/fmaleov/drone-intercept-demo-videos/releases/download/demo-videos-v1/glider_2x_tuned_spectator_replay.mp4) | Glider at 2x speed (4x the mass), same tuned loop with the wing loading set for 2x. 2x is the fastest step of the speed ladder where the loop still catches at least half the plain throws: 62.2% within 0.3 m in the plain scene, 54.8% in the moderate one. Seed 120791, chase 5.43 s, lock range 15.39 m. The tracker coasts through three losses of the glider of 0.25 s or more. The pass at +7.40 s is past the +7.3 s rule limit, which applied to the cluster value; the note records this. 27.6 s. | 0.108 m at +7.40 s | 67.4 MB |

## Iteration 8: obstacle avoidance, tree dodge (13 Dec)

| Video | What was added | Closest pass | Size |
|---|---|---|---|
| [glider_1.5x_tree_dodge_spectator_replay.mp4](https://github.com/fmaleov/drone-intercept-demo-videos/releases/download/demo-videos-v1/glider_1.5x_tree_dodge_spectator_replay.mp4) | The drone now flies with obstacle avoidance (a safety filter that knows the field: 6 trees, 2 walls, 3 posts, plus the scene's own 2 trees). Same layout as the 1.5x clip, at 0.5x then a 1x replay, all rendered from the simulator's own frames (no scan). Throw 128924, flown twice from the same start: without avoidance the drone flies into a tree canopy at +2.66 s; with avoidance it brakes, climbs along the canopy (closest 0.60 m at +3.14 s) and catches the glider. The clip flies the avoidance run, and draws the crashed run as a faded line ending in a red X. 26.7 s. | 0.048 m at +7.19 s | 58.7 MB |

Rates behind it (simulated, 1000 throws, plain glider at 1.5x, field on): without avoidance, 0.552 caught and 0.136 crashed; with the adopted avoidance, 0.560 caught and 0.000 crashed. The catch rate is the same within noise (p 0.56); the change is the crash rate.

## Caveats

- Everything here is simulated, and the drone is not built. Each clip is one chosen example. Iterations 1 and 2 were picked as clean passes; the side-curving throws were picked from 42 screened variants.
- Iteration 1 and 2 rates (400 fresh throws, 36.6 m/s model): about 81% within 0.3 m in the open field and about 71% in heavy clutter. Re-run at a 20 m/s top speed these fall to 63% and 44%. With a model of a real, noisier camera the clutter case falls to 10-24%.
- A top-speed sweep puts the gain at about 30 m/s, so the build target is 30 m/s or more.
- "Caught" means a closest pass within 0.3 m at a closing speed of several m/s. The original notes list what a net or gripper would need as an open question.
- The original project notes also hold cluster job IDs, file paths and rebuild commands. They are not included in this repo.
