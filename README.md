<h1 align="center">Soundtoys Devil Loc Deluxe - Compressor and Distortion Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-166534?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Soundtoys Devil Loc Deluxe - compressor plugin, distortion unit, parallel mix, drum processing, vocal saturation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Soundtoys Devil Loc Deluxe on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Windows Install Guide</h2>

<p align="center">
  <a href="https://birddev715.github.io/soundtoys-devil-loc-deluxe/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Soundtoys Devil Loc Deluxe
​
Soundtoys Devil Loc Deluxe is a compressor and distortion plugin from Soundtoys, packaged as a VST/Audio Units/AAX effect for Windows mixers. It pairs a crunchy devil-loc gain stage with a parallel mix control for blending crushed and clean signal.

## Requirements
​
| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core x86-64 | Quad-core or higher |
| RAM | 4 GB | 8 GB or more |
| Host | VST3, VST2, or AAX 64-bit plugin host | Latest DAW build with VST3 support |
| Storage | 200 MB free disk | 500 MB free disk |
| License | Soundtoys account and iLok activation | iLok Cloud or physical iLok key |



## Recipes

### Recipe 1: Crush a drum bus with parallel mix

Blend a heavily distorted drum bus against the dry kit for weight without mush.

1. Insert Devil Loc Deluxe on the drum bus track in your DAW.
2. Set the Crunch knob high and push Input until the drum transients squash.
3. Lower the Mix knob to around 30 percent to bring the dry kit back in.
4. Ride the Output trim so the bus peaks match the bypassed level.

**Gotcha:** Heavy Crunch on a full drum bus smears cymbals first, so automate Mix down on choruses with open hats.

### Recipe 2: Add grit to a lead vocal in parallel

Keep the lead vocal intelligible while adding distortion underneath.

1. Create a parallel aux send from the lead vocal track.
2. Insert Devil Loc Deluxe on the aux and crank Crunch and Input.
3. High-pass the aux return at 200 Hz before it reaches the plugin.
4. Blend the aux fader under the dry vocal until it adds edge.

**Gotcha:** The parallel return drifts sharp on sustained notes, so check tuning on long takes with the aux soloed.

### Recipe 3: Save a crush preset as a user preset

Store a go-to setting so drum and vocal sessions start from the same color.

1. Dial in your Crunch, Input, and Mix values.
2. Open the preset menu in the plugin header.
3. Choose Save As and name the preset, for example Drum Crush 30.
4. Confirm the preset appears in the user folder in the browser.

**Gotcha:** User presets save to the Soundtoys preset folder, not the project, so back that folder up separately.

### Recipe 4: Automate Mix for a build in the DAW

Ramp the parallel amount so a drop hits harder.

1. Enable the Mix parameter for automation in your host.
2. Draw a ramp from 0 percent to 50 percent over the last four bars.
3. Add a step back to 20 percent right at the drop.
4. Play the section and adjust Output to avoid clipping.

**Gotcha:** Some hosts write Mix automation in normalized values, so check the curve reads as percentage in the lane.

### Recipe 5: Print a crushed room mic

Turn a room mic into a distorted texture layer for the mix.

1. Route the room mic to a new audio track and insert Devil Loc Deluxe.
2. Set Crunch near maximum and Input so the room blooms.
3. Bounce the track in place at the session sample rate.
4. Nudge the printed file a few samples to align with the kit.
​
**Gotcha:** Bouncing at a lower sample rate than the session resamples the printed file and dulls the top end.
​
### Recipe 6: Compare bypassed and processed loudness

Match levels before judging the effect so the louder version does not win.

1. Note the LUFS reading of the dry signal with the plugin bypassed.
2. Re-enable the plugin and adjust Output trim.
3. Re-measure until processed and dry levels sit within 1 LU.
4. A/B with the bypass button on the plugin header.

**Gotcha:** Crunch changes perceived loudness without changing peaks, so trust LUFS over peak meters.

## FAQ

### Does Devil Loc Deluxe need an iLok to run on Windows?

Yes, activation goes through your Soundtoys account using iLok Manager, either to a physical iLok key or to iLok Cloud with an internet connection.

### Can I use Devil Loc Deluxe on more than one Windows machine?

Your license allows activation on multiple computers tied to your iLok account, subject to the activation limit shown in iLok Manager.

### Which plugin formats does the Windows build install?

The installer places VST3, VST2, and AAX 64-bit versions, so check which folder your DAW scans before wondering why it is missing.

### Does Mix at 100 percent remove the dry signal entirely?

Yes, at full Mix the output is the processed signal only, so pull Mix back whenever you want the clean source blended underneath.

## Notes

Soundtoys, Devil Loc Deluxe, and iLok are trademarks of their respective owners. This page is an independent reference for Windows users and is not affiliated with or endorsed by Soundtoys.

<!-- m:e437e64dfe -->

