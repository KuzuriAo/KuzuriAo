### Hi, I'm Kuzuri

I build tools for 3D printing and fix the problems I run into along the way. Most of my work right now is on the **Snapmaker U1**: the slicer, the firmware, and getting projects from other printers onto it.

[kuzuriao.com](https://kuzuriao.com)

## any2orca

Converts Bambu Studio, Creality Print, Anycubic Slicer Next, ElegooSlicer, Flash Studio, QIDI Studio and PrusaSlicer `.3mf` projects for the Snapmaker U1, keeping the creator's settings, painted colors and every filament slot. It runs **entirely on your own machine**: your file is never uploaded.

- **Web app:** [any2orca.com](https://any2orca.com), drag and drop, nothing to install
- **CLI and library:** [any2orca](https://github.com/KuzuriAo/any2orca) (`npx any2orca convert model.3mf`), MIT licensed, for batches, scripting and your own code
- **Presets and diffs:** apply your own print settings to other people's models, or see exactly what a creator changed from Snapmaker's stock profile

It replaces bambu2orca / b2o.

## any2u1

A browser extension built on any2orca. Download a 3MF from any site the way you always do, and it offers to convert it for the U1, on your device, with nothing uploaded.

- **Install:** [Chrome Web Store](https://chromewebstore.google.com/detail/any2u1-3mf-to-snapmaker-u/bjjicgfpooegokebfimgbkabinlbhidk) (Chrome and Brave) · [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/any2u1-3mf-to-snapmaker-/cfninckbfcdecfaogpaiifjhmpkghgfi) · [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/any2u1/)
- **Source:** [any2u1](https://github.com/KuzuriAo/any2u1)

## Snapmaker U1 contributions

### Print-by-object collisions

The U1 could crash the toolhead into finished objects in print-by-object jobs in three places: homing at the end of the print, tool changes, and pausing. I reported it to Snapmaker with videos, then fixed each one where it can be fixed.

| Collision | Where it's fixed | PRs |
|---|---|---|
| Homing after the print | Slicer profile | [OrcaSlicer #13854](https://github.com/OrcaSlicer/OrcaSlicer/pull/13854) and [#14066](https://github.com/OrcaSlicer/OrcaSlicer/pull/14066) (both merged, in OrcaSlicer 2.4.0, credited in the release notes) |
| Tool changes | Slicer profile | [Snapmaker Orca #958](https://github.com/Snapmaker/OrcaSlicer/pull/958) (merged, in Snapmaker Orca 2.4.1) · [OrcaSlicer #16094](https://github.com/OrcaSlicer/OrcaSlicer/pull/16094) |
| Pausing (the Pause button and spaghetti detection) | Firmware | [u1-klipper #17](https://github.com/Snapmaker/u1-klipper/pull/17) · [Extended Firmware #763](https://github.com/paxx12-snapmaker-u1/SnapmakerU1-Extended-Firmware/pull/763) |

All of them were tested on a U1 with the same collision test file, which is attached to the PRs.

### Sequential printing

The clearance check depended on the order objects were listed in, flagged material below the gantry rod as a collision, and measured objects without the raft under them.

- [Snapmaker Orca #630](https://github.com/Snapmaker/OrcaSlicer/pull/630) and [#793](https://github.com/Snapmaker/OrcaSlicer/pull/793), also merged into a Snapmaker developer's dev branch ([#10](https://github.com/zackaree-shen/OrcaSlicer/pull/10)), and [#1148](https://github.com/Snapmaker/OrcaSlicer/pull/1148), which checks the part above the rod against the rod's full reach
- Upstream, all merged: [OrcaSlicer #14987](https://github.com/OrcaSlicer/OrcaSlicer/pull/14987), [#15544](https://github.com/OrcaSlicer/OrcaSlicer/pull/15544), [#17217](https://github.com/OrcaSlicer/OrcaSlicer/pull/17217), [#17235](https://github.com/OrcaSlicer/OrcaSlicer/pull/17235) and [#17445](https://github.com/OrcaSlicer/OrcaSlicer/pull/17445)
- U1 profile, with the rod height and distance taken from Snapmaker's CAD values: [OrcaSlicer #17276](https://github.com/OrcaSlicer/OrcaSlicer/pull/17276) (merged, in OrcaSlicer 2.5.2, credited in the release notes) · [snapmaker-profiles #3](https://github.com/Snapmaker/snapmaker-profiles/pull/3) and [#4](https://github.com/Snapmaker/snapmaker-profiles/pull/4)

### Multi-color and imported projects

- Filament 17 and up didn't print on layers it shared with a lower-numbered filament: [Snapmaker Orca #1208](https://github.com/Snapmaker/OrcaSlicer/pull/1208)
- Text on rotated copies of an object in Bambu Studio projects floated off the copy: [Snapmaker Orca #1280](https://github.com/Snapmaker/OrcaSlicer/pull/1280) · [OrcaSlicer #17942](https://github.com/OrcaSlicer/OrcaSlicer/pull/17942) (merged, in OrcaSlicer 2.5.3, credited in the release notes)

### Printer profile

- The 0.4 mm and 0.6 mm U1 profiles had the two nozzle types swapped (stainless and hardened steel). Snapmaker changed the defaults in Snapmaker Orca 2.4.2 and credited the report in the release notes: [Snapmaker Orca #1059](https://github.com/Snapmaker/OrcaSlicer/pull/1059)

### macOS and opening projects

- On macOS, models opened from Snapmaker Space were loaded and then thrown away: [Snapmaker Orca #852](https://github.com/Snapmaker/OrcaSlicer/pull/852) (merged)
- The Home page stopped rendering in builds from `main`; I traced it to the macOS SDK the app was built with, and tested Snapmaker's validation build of the fix: [Snapmaker Orca #853](https://github.com/Snapmaker/OrcaSlicer/issues/853) (fixed in [#865](https://github.com/Snapmaker/OrcaSlicer/pull/865))
- Projects opened from a link now open as projects, with their settings: [Snapmaker Orca #856](https://github.com/Snapmaker/OrcaSlicer/pull/856) · [OrcaSlicer #15652](https://github.com/OrcaSlicer/OrcaSlicer/pull/15652)
- `orcaslicer://` links were ignored when OrcaSlicer wasn't already running: reproduction and log analysis in [OrcaSlicer #14602](https://github.com/OrcaSlicer/OrcaSlicer/issues/14602), fixed upstream in [#16769](https://github.com/OrcaSlicer/OrcaSlicer/pull/16769)
- The command line no longer rejects every project file: [Snapmaker Orca #839](https://github.com/Snapmaker/OrcaSlicer/pull/839) (in Snapmaker Orca 2.4.2, credited in the release notes)
