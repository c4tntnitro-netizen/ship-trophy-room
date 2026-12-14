# Project instructions

- Isa must not offer Peerless training. Preserve the independent, idempotent A Borrowed Name completion-point award and its existing receipt key; do not restore the removed training menu or spending rules.

- `AddIsa` sets the durable `$ship_trophy_room_isa_officer_granted` recruitment flag after a successful addition or when Isa is already in the player roster. Rerunning it repairs the flag without adding a duplicate officer. Invalid syntax, wrong context and unavailable fleets must not set it; no other quest-completion flags are advanced.

## Starsector rules

- `data/campaign/rules.csv` is the runtime dialogue authority and must remain valid UTF-8 CSV with exactly these seven columns: `id,trigger,conditions,script,text,options,notes`.
- Never put typographic double quotation marks (`U+201C` or `U+201D`) in `rules.csv`. Starsector misparses them and may throw `NumberFormatException: For input string` during startup.
- Write spoken quotation marks as ASCII `"` characters. Inside a quoted CSV field, escape every literal ASCII quote by doubling it as `""`.
- Multiline quoted CSV fields are supported. Preserve their CSV quoting and do not process this file as independent physical lines.
- Every bracketed runtime status or quest-progression line in the `text` column must be included verbatim in `SetTextHighlights` for that rule.
- After every `rules.csv` edit, run `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\tools\validate_rules.ps1`. Treat any validation failure as blocking.
- Before packaging, regenerate the rules-derived proofreading copies with `tools/build_gan_eden_master.ps1`, then run the normal build and package scripts.

## Releases

- For every release, set `modVersion` in `hall_of_triumph.version` to the `mod_info.json` version and add a short entry to `changelog.txt`. Version Checker and LunaLib read both from GitHub `main`; `package.ps1` stops when the versions differ.
