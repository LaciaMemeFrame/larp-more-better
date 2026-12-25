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
