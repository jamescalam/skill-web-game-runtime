---
name: web-game-runtime
description: Build or diagnose a browser game's loading, controls, render loop, WebGL2 or WebGPU fallback, and frame pacing. Use for startup failures, input lag, missed frames, or comparing two builds.
license: MIT
---
# Web game runtime

Follow one frame from input through simulation to presentation. Preserve the project's renderer and update model unless measurements identify a reason to change them.

## Choose the renderer before writing effects

- **New three.js game:** write custom effects in its shader language (TSL) from day one and draw with `WebGPURenderer`. One version then runs on WebGPU and falls back to WebGL 2.
- **Know what the fallback covers.** `WebGPURenderer` can't run `ShaderMaterial`, `RawShaderMaterial` or `onBeforeCompile` patches, on either backend. An existing game with custom GLSL needs those rewritten first: count them before promising a date.
- **Existing game:** rewrite its slowest effect first, on a page of its own. Match the stills, then time the old code, the new code on WebGPU and the new code on the WebGL 2 fallback. Don't expect the switch alone to speed up per-pixel work.
- **Check edge smoothing early.** WebGPU offers 1 or 4 samples, not 2. three.js can turn a request for 2 into none without a warning, so compare the edges and time 4 samples or a post-process pass.
- **Check nothing is missing before believing a faster time.** An effect that silently fails to draw looks like a win.
- **Keep the old renderer live** until pictures match and both backends are at least as fast on the players' hardware.

## Get to the first playable frame

- Test a cold navigation at the deployed path. Record the first failed resource, content type, decoding error or shader error. An HTML fallback returned with status 200 can masquerade as a broken model.
- Separate download, decode, GPU upload, pipeline compilation and the first interactive frame. Show progress against work completed. On retry dispose the previous scene and cancel its listeners and animation loop.
- Record the actual backend, adapter, drawing buffer dimensions and device pixel ratio after initialization. Exercise fallback explicitly. Verify input and assets again after a resize and context restoration.

## Keep movement stable

Sample controls independently from presentation. Clear held keys on blur, pointer lock loss and visibility changes. Consume a pointer delta once even when multiple simulation steps run in one frame. For fixed-step physics, cap catch-up work after a stall and interpolate render poses using the remaining accumulator. Reset elapsed time on resume. Test identical travel at low and high refresh rates and after switching tabs.

## Diagnose a slow view

1. Pin the bundle hash, scene and texture hashes, camera path, seed, exposure, resolution and quality. Verify what each URL actually serves before timing.
2. Warm both builds equally. Alternate their order on an idle machine. Record CPU load, active GPU jobs and thermal changes. Keep cold startup results separate.
3. Capture frame intervals per view. Report sample count, median, p99 and frames over the chosen display budget. A 60 Hz display gives about 16.7 ms. Inspect the distribution for jumps to a second refresh interval.
4. Log draw calls and triangles per frame across all passes. Periodic exposure or reflection work can create a second count. Compare slow-frame frequency with and without that work before blaming it.
5. Change one variable at a time. Lower render resolution to test pixel cost, isolate a pass, or simplify geometry at fixed draw count. Use a CPU profile and available GPU timers to confirm the cause. A triangle reduction alone does not establish a frame-time win.

Repeat on each supported backend. Report inconclusive results when run-to-run variation exceeds the claimed improvement. Include the smallest reproduction and the change that reversed the regression.

## Make comparisons reproducible

Reserve one GPU queue. Before every run inspect active processes with `top` (including old headless browsers and bakes): never time during a bake or beside another headless browser. A forgotten 35-day-old test browser once moved a control's p99 from 15.5 to 24 ms. Verify the bundle each port serves against the manifest (`curl -s localhost:PORT | grep -o 'index-[^"]*'`): a "control" port can quietly serve a rebuilt dist. Confirm the intended scene in a still pose before timing. Record the idle baseline for that host. The station benchmark used load below 1. Discard contaminated pairs and repeat. For bursts after an asset change, cross old and new code with old and new compatible maps in all four combinations.

Keep camera, simulation step and grain seed fixed. First prove the effect is in frame with a clear line of sight (a positive control) before calling a render check clean: one round of stills had the effect hidden inside a wall. Disable one component per URL switch and subtract off from on in signed floating point. Display losses and gains separately. An absolute difference hides unwanted darkening. Count draws per framebuffer, including offscreen targets. A planar reflector with `bounces:false` still rendered the whole scene each frame. Removing redundant work reduced one hall from 323 draws to 191. Verify the reflection after any change.

On a headless WebGPU host, record a null first adapter request and try a bounded warm-up retry before fallback. Confirm the selected adapter. If the screenshot is black, copy the rendered texture before presentation with COPY_SRC enabled into a readable staging buffer using aligned rows. Wait for the copy before mapping, then remove row padding and correct channel order. Headless requestAnimationFrame intervals don't wait for the GPU, so they misreport frame time: for timing on such a host, wait for `device.queue.onSubmittedWorkDone()` before scheduling the next frame. This serializes submission and changes pacing, so compare those runs only with each other, never with normal requestAnimationFrame intervals.
