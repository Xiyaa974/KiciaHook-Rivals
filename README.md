# KiciaHook Rivals Premium — standalone build

Standalone build of the KiciaHook Rivals menu (1,699,019 bytes), rebuilt keyless from a decompiled **Kicia Rebuild / Kiciahook v3** leak. No KiciaHook/Luarmor license key, HWID check, or loader session required.

**Status:** rebuilt v3 leak, not the latest live Luarmor payload. Boot and full UI are validated in Rivals; individual cheat features and toggles were not exercised, so some features may still have bugs, be missing, or differ from the current paid build.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Xiyaa974/kiciahook-rivals/main/KiciaHook-Rivals.lua"))()
```

Run inside Rivals in your executor.

## How it works

- Live loader checks key. This standalone build does not.
- Read loader. See Luarmor v4 key check, stage2/stage3 VM, `x.luarmor` warm chain, and `/init` auth.
- Get readable hub. Decompiled leak `yamalskibs_kiciahookdeobf.txt` — **Kicia Rebuild / Kiciahook v3**, not the latest live Luarmor payload.
- Leak is already keyless. No `script_key` check, no HWID auth, no Luarmor endpoints. Only asset GETs (`kiciahook-org/v3-assets`) and Roblox group-role GETs.
- Package. Embed the readable hub in a self-contained loader. Runtime boots the embedded hub via `loadstring`; no auth fetch, no key, no session.
- Validate. Real executor, Rivals `placeId 17625359962`, `getgenv().script_key == nil`: `KiciaRebuild=true`, title `KiciaHook | Rivals | Premium Build`, menu 1,478 descendants.
- Limits. Validated on Rivals only; empty places stall on Rivals-specific `WaitForChild` calls. Cheat features/toggles not tested; leak audit was static/pattern-based.

## Details

- Credit: KiciaHook / Kicia Rebuild (Kiciahook v3) authors; rebuilt from the decompiled leak. Keyless standalone packaging and validation: this repo.
- Leak source: `yamalskibs_kiciahookdeobf.txt` (66,414 lines, 1,698,777 bytes, SHA-256 `a7e95cd091d62ae65f70f593faa0d8fee87df0c29cb2dd3ab915cd4007bc68f5`).
- Live Luarmor payload not included: `/init` auth stayed blocked and the extracted `load_006` / `load_007` payloads remain double-Luraph virtualized.
- Configs are local (`kiciarebuild/rivals/configs/` in the executor workspace). There is no online cloud-config or Luarmor session path in this build; anything gated by a live Luarmor session is not available.
- Shipped file: `KiciaHook-Rivals.lua` (1,699,019 bytes) = tested standalone loader with the explanatory provenance comment headers stripped (comments only, 1,277 bytes removed; no code change). Its embedded hub is byte-identical to the decompiled leak `yamalskibs_kiciahookdeobf.txt` (1,698,777 bytes).
- Use only on accounts/places you are authorised to test.

SHA-256: `6c65c796e929a5c68f6bcd27b577a66604876ce9a40700ebe77542fe762f4b8c`
