# ZM Experiment – feature status report

Legend: ✅ implemented in code · 🧪 additionally verified here · ⚠️ implemented but untested on a device · ❌ not implemented

**Nothing in this app has been compiled or run on a phone yet** (no Android SDK was available).
What *was* verified: every GLSL shader (39) compiles and links in a real WebGL (GLSL ES 1.00) engine; the VFX shaders and
the geometry/chroma/mask pass were rendered on a test image and inspected visually. Unit tests are written but not run.

## 2. Editing
| Feature | Status |
|---|---|
| Video import, photo import | ⚠️ (files are copied into app storage so projects reopen reliably) |
| Multiple video tracks | ❌ one main video track. Text/image overlay layers can be stacked; video picture-in-picture is not built |
| Multiple image layers | ⚠️ |
| Cut / Trim / Split / Reorder / Duplicate / Delete / Replace | ⚠️ (reorder via Move ◀ ▶ buttons, not drag) |
| Crop, Rotate 90°, Flip H/V, Fit/Fill | ⚠️ crop by sliders (no on-canvas handles) |
| Merge, timeline editing, zoom | ⚠️ |
| Frame-by-frame preview | ⚠️ |
| Undo / Redo | ⚠️ 100 steps; slider drags merge into one step |
| Project save / resume / auto-save | ⚠️ |

## 3. Seamless merging
⚠️ Designed for gap-free output (single continuous sequence + normalisation, see README) and the app verifies each export.
**Not tested.** Do not rely on "gap-free" until you have exported and checked the verification report on your phone.
Mixed resolutions, aspect ratios and frame rates are normalised by the renderer; mixed audio sample rates by Media3.
A 50/60 fps export of a 30 fps source repeats frames (no new frames are invented).

## 4. Animation
| Feature | Status |
|---|---|
| Keyframes: position, scale, rotation, opacity | ⚠️ clips (camera zoom/pan/Ken Burns) and layers |
| 3D tilt X/Y | ⚠️ text/image layers only (not clips) |
| Anchor point | ⚠️ layers only |
| Motion path (smooth curve through position keys) | ⚠️ no on-canvas path editor |
| Bezier + easing (linear, in/out, overshoot, bounce, elastic, hold, custom bezier) | ⚠️ |
| Graph editor | ⚠️ value-time graph with draggable keys; no handle-based bezier editing in the graph |
| Text / logo / object animation presets (14 in/out presets), custom presets | ⚠️ |
| Motion blur on animation | ❌ (a separate *Motion Blur* effect exists) |
| Layer-level animation of effects/masks | ❌ effects and masks are static (not keyframed) |

## 5/6. VFX and video effects
All 25 requested VFX exist as procedural GPU shaders with intensity, position (tap/drag on the preview), scale, speed,
colour, opacity, start/end time and fade: Fire, Explosion, Smoke, Dust, Lightning, Electric Shock, Sparks, Particles,
Magic, Energy, Light Rays, Lens Flare, Impact, Flash, Laser, Rain, Snow, Fog, Water Splash (VFX tab);
Glitch, RGB Split, Chromatic Aberration, Motion Blur, Camera Shake, Neon (Effects tab). 🧪 compile + visual check.
They are stylised shader effects, not photographic footage, and render in the export through the same renderer. ⚠️
Video effects: 12 cinematic filters, exposure, contrast, saturation, temperature, tint, highlights, shadows,
sharpen, Gaussian/radial/zoom blur, vignette, grain, glow, VHS, retro, `.cube` LUT import. ⚠️

## 7/8. Green screen and masking
| Feature | Status |
|---|---|
| Chroma key, green/blue screen, similarity, feather, spill, background colour / image | ⚠️ 🧪 (render check) |
| Key colour picker | ⚠️ palette picker only, no eyedropper on the video |
| Background video | ❌ |
| AI background removal / object isolation | ❌ |
| Rectangle and circle mask, feather, expansion, opacity, invert, position | ⚠️ static, one mask per clip |
| Freehand mask, pen tool, mask tracking, rotoscoping | ❌ |

## 9. Text
Add text, Hindi + English (system font fallback), custom fonts (.ttf/.otf import), size, colour, gradient, shadow, stroke,
background box, 3D-style extrusion, presets (title, lower third, neon, subtitle), animated in/out, timing. ⚠️
Subtitle editing is manual (text layers). **Auto captions: ❌**.

## 10. Audio
Music import, several audio tracks, voice-over recording, trim, split, volume (to 200%), fade in/out, mixing in export,
timeline offset, waveform, audio extraction from video. ⚠️ (audio start offset uses a custom audio processor – untested)
Sound-effects library: ❌ (no bundled sounds; import your own files). Noise reduction: ❌.

## 11. Speed
Slow/fast motion 0.1–8× with pitch-preserved audio, freeze frame. ⚠️
Speed ramp, custom speed curve, reverse, optical flow, frame interpolation: ❌.

## 12. AI features
❌ None implemented (automatic captions, background removal, object removal, subject detection, smart reframing,
auto-enhance, suggestions). They need an on-device model or an online service that has not been chosen or integrated.
No placeholder buttons are shown.

## 13. Transitions
15 transitions with adjustable duration: Dip to Black, Dip to White, Flash, Zoom, Pull, Slide, Push, Wipe, Spin,
Blur, Glitch, Light Leak, Whip Pan, 3D Flip, 3D Turn. ⚠️
They play *through the cut* (outgoing clip animates out, incoming clip animates in) so the timeline length never
changes. **A true Cross Dissolve (two clips overlapping and blending) is ❌.** Dip-style transitions are dark/white by design.

## 14. Canvas and export
9:16, 16:9, 1:1, 4:5, custom; 720p/1080p/2K/4K (checked against the phone's encoder before starting); 24/25/30/50/60 fps;
progress, cancel, error messages, foreground service, save to gallery, share, audio-only export, storage clean-up. ⚠️
No watermark or logo is drawn anywhere in the export path.

## 15–17. Interface, technical, testing
Dark purple/magenta/orange interface, your logo on the splash screen (unmodified, including its "EXPERMINT" spelling) and
as the launcher icon. ⚠️ Not tested: any of the 17 test items in your brief (multi-clip merges, 4K, long videos,
low-memory devices, watermark check). Those must be run on a phone after the first successful build.

## Honest summary
This is a solid first version of the core editor, effects and export engine. It is **not** a finished replacement for
a full desktop tool: items marked ❌ above are not built, and nothing is proven until it has been built and run.
