---
name: web-game-runtime
description: Build or diagnose a browser game's loading, controls, render loop, WebGL2 or WebGPU fallback, and frame pacing. Use for startup failures, input lag, missed frames, or comparing two builds.
---
# Web game runtime

Follow one frame from input through simulation to presentation. Preserve the project's renderer and update model unless measurements identify a reason to change them.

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
