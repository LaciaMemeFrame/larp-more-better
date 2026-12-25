# LaciaMemeFrame/larp-more-better fork

This fork is based on `larp-more-better` v0.8.1 (base commit `82a3657`) with:

- **PR #673** — `fix(textures): stream detail for the output size behind an upscaler`
  (commit `91a1c48`): behind DLSS/FSR/render scaling, streamed texture LODs now follow
  the output size instead of the smaller rendered size, fixing blurry signs, decals and
  vehicle liveries at distance.
- **`lmb.toml`** — a default configuration tuned on an RTX 4060 8 GB
  (PS5 Pro preset plus personal tuning). The machine-specific `[meta] game_dir` and
  `shader_hash` fields are omitted so the launcher can discover the game directory on
  another PC.

On 8 GB cards, `LARP_STREAM_OUTPUT_DETAIL = "1"` must be present in `[overrides]`
to enable the PR #673 fix (the PR enables it by default only on 12 GB+ cards).
`LARP_VRAM_PRESSURE = "0"` is included as an optional workaround from issue #668.

The fix only changes anything behind an upscaler: use `rr_mode = "balanced"` or
`"quality"`; with `rr_mode = "native"` (DLAA) there is no render scale to correct.

Place `lmb.toml` next to `larp-launcher.exe` (port root) to use it as the default config.

## Additional open PRs merged for this hardware/settings

Selected for Windows 11 + NVIDIA RTX 4060 8 GB (Ada) + Ryzen 5 3600 + 2560x1080 +
v0.8.1 PS5 Pro / Beer RR / DLSS RR / XeSS FG / 8 GB VRAM setup. All are still open
upstream PRs (not official releases):

- 8 GB VRAM / textures / streaming: #752, #740, #775, #792, #809, #751, #622, #623,
  #498, #497, #614, #485
- Ray Reconstruction / Beer RR / reflections / shadows: #743, #735, #554, #491, #736,
  #683, #459, #552, #578
- Window / display / mod compatibility: #742, #738
- Crashes / pools / long sessions / descriptors / GPU hot paths: #505, #492, #613,
  #219, #304, #518, #519, #517, #516

The upstream PRs that are AMD/Intel/Wine/Linux/hybrid-GPU/controller/DLSS5-NR/locale
specific were left out. Merge conflicts in #622/#623 (docs), #736 (energy shader
keep-bright fix combined with firefly clamp), #505 (module list), #519 (tests) and
#516 (HotEntry layout) were resolved by hand; #219/#517 duplicate helper was deduped.

## GTA Hub (Forgejo) PRs merged on 2026-12-25 (`integrate-gtahub`)

Four PRs from `https://git.gtahub.st/larp-more-better/larp-more-better/pulls` were
taken for the same hardware (RTX 4060 8 GB, Ryzen 5 3600, 2560x1080, `rr_raw = true`):

- #125 — `perf(subrender): 8 recording threads on 6C/12T CPUs` (Ryzen 5 3600 gets 8
  workers instead of 5; tested by the author on a 7500X3D, +8 fps / p99 -5 ms).
- #146 — `fix(poolheap): stay out of 3-5 fps after a settings change on 8 GB cards`
  (reuses the released alias-pool heap instead of placing a second one beside it).
- #147 — `fix(rr): read the views a raw pass needs from the copy its dispatch was
  bound with` (live log had 9 `LARP_RR_RAW_BLOCKED` "not bound" frames).
- #143 — `fix(rr): keep water and glass reflections on the card so every frame
  reaches Ray Reconstruction` (live log had water/glass guides dropped on many frames).

Adaptation: GTA Hub #143's `kept.rs` called `MismatchRing::acquire()`, which in our
tree is `#[cfg(test)]` after #735/#826; changed to the production `try_acquire()`.

Not taken: #148 is already covered by #736 (`finite_radiance` + 48 cap in
`rrraw/layers.rs`); #142 is untested on 8/12 GB and raises VRAM sharing; #141 changes
the look of reflections; #151 is not needed with an explicit `stream_budget = 6236`
(`pager_refusals=0`); #149 defaults to RTX 30 only; #137 is ultrawide/launcher work.

