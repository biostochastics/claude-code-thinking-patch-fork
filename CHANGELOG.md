# Claude Code Thinking Patch — Technical Changelog

> **v2.1.113 format change:** npm now ships a native Bun SEA binary
> (`bin/claude.exe`) instead of a `cli.js`. Patching is done via same-length
> byte substitution in the binary + ad-hoc `codesign` on macOS.
> Older versions retain the `cli.js` text-replace approach.

This document tracks minified identifier changes between Claude Code versions.

---

## Identifier Reference

### v2.1.x Identifiers

| Version | Component | React | Box | Text | ThinkingContent | Gate | Install |
|---------|-----------|-------|-----|------|-----------------|------|---------|
| **v2.1.332** | `Ir` (+ `zd` narration) | `e`/`o` (jsx/jsxs) | `g` | `n` | `Uc` (prose) | case-level `!N&&!b` + fold `H8o` | native installer / npm (binary) |
| v2.1.318 | `dr` (+ `Cl` narration) | `e`/`r` (jsx/jsxs) | `s` | `n` | `Bl` (prose) | case-level `!F&&!C` | native installer / npm (binary) |
| v2.1.302 | `Ds` (+ `ci` narration) | `e`/`r` (jsx/jsxs) | `s` | `n` | `Va` (prose) | case-level `!W&&!M` | native installer / npm (binary) |
| v2.1.289 | `Ss` (+ `Za` narration) | `e`/`r` (jsx/jsxs) | `s` | `n` | `oa` (prose) | case-level `!U&&!R` | native installer / npm (binary) |
| v2.1.204 | `Rer` | `Ste` (jsx runtime) | `A` | `h` | `Kf` (multi-line) | case-level `!cit&&!BY` | npm (binary) |
| v2.1.145 | `NA6` | `nJH` | `B` | `V` | `eA` | `Le5` | npm (binary) |
| v2.1.121 | `K96` | `c$H` | `p` | `v` | `fY` | `dW5` | npm (binary) |
| v2.1.119 | `_86` | `j$H` | `p` | `k` | `rz` | `ZJ5` | npm (binary) |
| v2.1.116 | `Vi_` | `L5H` | `m` | `L` | `pA` | `RH5` | npm (binary) |
| v2.1.113 | `Yl_` | `g1H` | `m` | `L` | `SA` | `ni1` | npm (binary) |
| v2.1.112 | `cg8` | `R96` | `u` | `T` | `xw` | `wKY` | npm |
| v2.1.109 | `oF8` | `i36` | `u` | `T` | `kw` | `m7Y` | npm |
| v2.1.107 | `qU8` | `V96` | `u` | `v` | `Ew` | `d9Y` | npm |
| v2.1.104 | `Ng8` | `O96` | `u` | `V` | `S2` | `eOY` | npm |
| v2.1.90 | `AI8` | `bK6` | `u` | `T` | `DA` | `Udz` | npm |
| v2.1.89 | `Wx8` | `DK6` | `m` | `T` | `HA` | `EQz` | npm |
| v2.1.85 | `Xb8` | `Zq6` | `B` | `T` | `Q$` | `Tpz` | npm |
| v2.1.81 | `rE8` | `A16` | `B` | `T` | `zw` | `ty_` | npm |
| v2.1.76 | `_N1` | `lY6` | `m` | `T` | `U_` | `oTY` | npm |
| v2.1.74 | `kv1` | `NY6` | `m` | `T` | `d_` | `TGY` | npm |
| v2.1.69 | `LN1` | `Ww6` | `B` | `T` | `zO` | `TcY` | npm |
| v2.1.63 | `qN1` | `$z6` | `m` | `T` | `GH` | `ZgY` | npm |
| v2.1.50 | `rT1` | `LY6` | `b` | `f` | `WO` | `jiY` | npm |
| v2.1.44 | `dW6` | `O91` | `I` | `f` | `SJ` | `fyY` | npm |
| v2.1.37 | `Mj6` | `y31` | `I` | `f` | `MJ` | `iGY` | npm |
| v2.1.32 | `Cj6` | `L31` | `I` | `f` | `$J` | `EPY` | npm |
| v2.1.30 | `FD6` | `A31` | `h` | `f` | `DJ` | `IMY` | npm |
| v2.1.19 | `oG1` | `VqA` | `I` | `f` | `qO` | — | npm |
| v2.1.4–v2.1.12 | `WkA` | `z9A` | `j` | `$` | `$D` | — | legacy |

v2.1.30+ has a gate function (IMY/EPY/iGY/fyY/jiY/ZgY/TcY/TGY/oTY/ty_/Tpz/EQz/Udz/eOY/d9Y/m7Y/wKY/ni1/RH5/ZJ5/dW5/Le5) that controls whether thinking blocks render at all. **v2.1.204 removed the dedicated gate function** — the equivalent guard is inlined as `if(!cit&&!BY){return null}` at the top of the `case"thinking"` / `case"redacted_thinking"` blocks. The renderer component was also renamed (`Rer`), the `hideInTranscript` prop was dropped, and the inline `"∴ Thinking…"` string was replaced by a variable reference (`OQo="∴"`).
v2.1.76+ has server-side thinking redaction via the `"redact-thinking-2026-02-12"` beta header — all patches must disable this.
The custom-peach patch includes gate fixes; standard/custom patches only modify the display component.
v2.1.113+ ships as a native Bun SEA binary instead of a `cli.js` — the patchers now use same-length byte substitutions and ad-hoc `codesign`. The custom-peach patch *does* reproduce the peach border/warning header in the binary by repurposing the dead-code branch (the 25 bytes freed by simplifying `{dimColor:!0,italic:!0}`→`{c:!0}` and `{marginTop:J}`→`{c:J}` in the now-unreachable transcript-mode path exactly offsets the 25 bytes added by `borderStyle:"single",borderColor:"warning",paddingX:1` in the live render path). The plain `custom` variant cannot apply visual styling without relinking.

### v2.0.x Identifiers

<details>
<summary>Click to expand v2.0.x identifiers</summary>

| Version | Component | React | Box | Text | Wrapper |
|---------|-----------|-------|-----|------|---------|
| v2.0.74–75 | `co2` | `Vs` | `T` | `C` | `T$` |
| v2.0.73 | `Gt2` | `Rs` | `T` | `C` | `tE` |
| v2.0.72 | `ws2` | `zs` | `T` | `C` | `pF` |
| v2.0.71 | `mn2` | `nr` | `T` | `z` | `fE` |
| v2.0.69–70 | `Rq2` | `Ba` | `T` | `z` | `C$` |
| v2.0.61 | `Aw2` | `Da` | `T` | `z` | `L$` |

Earlier versions available in repository history.

</details>

---

## Why Patches Break

Each build minifies code with different short names:

```javascript
// v2.0.73
function Gt2({param:{thinking:A}...}) { ... Rs.default.createElement(...) }

// v2.0.74 (same logic, different names)
function co2({param:{thinking:A}...}) { ... Vs.default.createElement(...) }
```

Patches using exact string matching must be updated for each version.

---

## v2.1.332 (native installer / npm, binary)

**Rotated identifiers plus two structural changes since v2.1.318.** Same bytecode build and same pipeline, but the v2.1.318 patch set alone no longer shows thinking.

| Role | v2.1.318 | v2.1.332 |
|------|----------|----------|
| Setting gate | `iFn(){return gt()...}` | `yUr(){return Rt()...}` |
| Case guard (transcript / verbose) | `!F&&!C` | `!N&&!b` |
| Ordinary renderer | `dr` | `Ir` |
| Narration renderer / predicate | `Cl` / `Iat` | `zd` / `rPe` |
| Prose renderer | `Bl` | `Uc` |
| Box / jsxs | `s` / `r` | `g` / `o` |
| Content node variable | `H=` | `K=` |
| ∴ glyph variable | `Won` | `QQn` |
| Summary fold | (none) | `H8o` |

**1. Summary fold (new patch, all three variants).** Since v2.1.319 the transcript grouping folds each thinking message into a "Thought for Ns" summary row, so the renderer never receives it. `H8o(e)` picks the messages to fold and returns `{message, memo}`; it already returns `undefined` for blank thinking. Making that early return unconditional keeps every thinking block as its own row:

```js
// before
if(g.blank)return;return{message:e,memo:g}
// after (same length)
if(!0     )return;return{message:e,memo:g}
```

**2. Renderer layout (custom-peach).** `Ir` no longer builds its own label box. It hands `glyph`, `dimColor` and `aria-label` to a shared row component (`Hi`), with the glyph set by `j=QQn`. There is no label JSX left to shrink, so the 11 bytes for the emoji literal come from `let Z=c||f;`, which is unused once the compact branch is gone. Both edits are therefore one patch:

```js
// before
let Z=c||f;v=Hi;q=b;j=QQn;H=!0;V="thinking:";S=g;U="column";N=1;K=Z?e(Uc,{dimColor:!0,capProseWidth:!0,children:B.trim()}):e(n,{dimColor:!0,italic:!0,children:B.trim().replace(/\s+/g," ")})
// after (same length)
v=Hi;q=b;j="\uD83C\uDF51";H=!0;V="thinking:";S=g;U="column";N=1;K=e(g,{borderStyle:"round",borderColor:"#ffc27a",paddingX:1,children:e(Uc,{dimColor:!0,capProseWidth:!0,children:B.trim()})})
```

The `aria-label` stays, unlike v2.1.318 where it was dropped to make room.

Hit counts: 3666 `@bytecode` pragmas, 3663 of 3914 module records carry bytecode, 1 setting gate, 2 case guards, 1 summary fold, 1 renderer site. Verified with pty captures of the standard build (∴ row with the thinking text, no "Thought for" row) and the custom-peach build (🍑 label + round peach border), and a `--restore` round trip for each variant (byte-identical binary).

**Startup cost.** Clearing the bytecode makes Bun compile the bundle from source on every start. Measured on an i7-6600U laptop, `claude --help` takes 0.18 s unpatched and 1.1 s patched, and a full session start loads more modules than that. If scripts or other tools start `claude` often, keep the installed binary unpatched and run a patched copy for interactive use:

```bash
mkdir -p ~/.local/share/claude/patched
cp ~/.local/share/claude/versions/2.1.332 ~/.local/share/claude/patched/2.1.332-thinking
node patch-thinking-v2.1.332-custom-peach.js --target="$HOME/.local/share/claude/patched/2.1.332-thinking" --yes
alias claude="$HOME/.local/share/claude/patched/2.1.332-thinking"
```

## v2.1.318 (native installer / npm, binary)

**Identifier rotation of v2.1.302.** Same pipeline, same bytecode build, same patch set. All renames are same-length.

| Role | v2.1.302 | v2.1.318 |
|------|----------|----------|
| Setting gate | `edn(){return ut()...}` | `iFn(){return gt()...}` |
| Case guard (transcript / verbose) | `!W&&!M` | `!F&&!C` |
| Ordinary renderer | `Ds` | `dr` |
| Narration renderer / predicate | `ci` / `e4e` | `Cl` / `Iat` |
| Prose renderer | `Va` | `Bl` |
| Content node variable | `j=` | `H=` (new: the swap's left-hand side changed too) |
| ∴ glyph variable | `$1t` | `Won` |

Hit counts: 2873 `@bytecode` pragmas, 2869 of 3116 module records carry bytecode, 1 setting gate, 2 case guards, 1 content node, 1 label. Verified with a pty capture (🍑 label + round peach border) and a `--restore` round trip (byte-identical `__BUN`).

**Patching the running version.** The patcher rewrites the binary in place. When the target is the version your current session runs, patch a copy and move it over the original instead (`mv` gives a new inode, so running sessions keep the old mapping):

```bash
cp ~/.local/share/claude/versions/2.1.318 /tmp/claude-patch
node patch-thinking-v2.1.318-custom-peach.js --target=/tmp/claude-patch --yes
cp /tmp/claude-patch.bytecode-ptrs.json ~/.local/share/claude/versions/2.1.318.bytecode-ptrs.json
mv /tmp/claude-patch ~/.local/share/claude/versions/2.1.318
```

## v2.1.302 (native installer / npm, binary)

**Pure identifier rotation of v2.1.289.** Same two-renderer pipeline, same bytecode build, same patch set. Every rename is the same length, so the v2.1.302 triplet is the v2.1.289 triplet with substituted names.

| Role | v2.1.289 | v2.1.302 |
|------|----------|----------|
| Setting gate | `pCn(){return lt()...}` | `edn(){return ut()...}` |
| Case guard (transcript / verbose) | `!U&&!R` | `!W&&!M` |
| Ordinary renderer | `Ss` | `Ds` |
| Narration renderer / predicate | `Za` / `Tut` | `ci` / `e4e` |
| Prose renderer | `oa` | `Va` |
| Content variable in renderer | `z` | `q` |
| ∴ glyph variable | `nEt` | `$1t` |

Hit counts on v2.1.302: 2452 `@bytecode` pragmas, 2448 of 2705 module records carry bytecode, 1 setting gate, 2 case guards, 1 content node, 1 label. Verified with a pty capture (🍑 label + round peach border rendered) and a `--restore` round trip (byte-identical `__BUN` segment). The narration renderer now also takes a `messageId` prop and returns `null` on blank text; neither affects the patches.

## v2.1.289 (native installer / npm, binary)

**Two-renderer pipeline. Identifier rotation on top of the v2.1.204 architecture, plus a new ungated "narration" renderer.**

Install location changed for most users: the native installer (`curl | sh`, `claude update`) puts the Bun SEA binary at `~/.local/share/claude/versions/<version>` with `~/.local/bin/claude` symlinked to it. The npm `bin/claude.exe` layout still exists. Patchers now scan both. Bundle is single-copy; every fingerprint below has exactly one hit.

**BREAKING for byte patching: the binary ships precompiled JavaScriptCore bytecode.** Every module source starts with `// @bun @bytecode` and Bun's module-graph table (52-byte records before the `\n---- Bun! ----\n` trailer, Bun 1.4.3) carries a bytecode pointer per module. The source text is kept only for stack traces, so a same-length edit to the JS is **inert** — verified on the live binary with a pty capture: patched bytes on disk, `∴` and no border on screen. The patchers therefore do two extra things, both reversible with `--restore`:

1. blank the `@bytecode` pragma (`// @bun @bytecode\n` → `// @bun          \n`, same length, 2185 sites), and
2. zero the bytecode `StringPointer` in every module record (2181 of 2414 records), saving the originals to `<binary>.bytecode-ptrs.json` beside the binary.

Bun then compiles each chunk from its (patched) source. Measured startup on the JS path (`--help`) was unchanged (0.23s), since JSC compiles lazily anyway. A patcher for any later bytecode build must do the same, and the module-graph parser (`parseModuleGraph`) is the piece to reuse. (The duplicated-string-constant pattern that gives this away — e.g. `"Scanning local sessions"` appearing twice — is also present in v2.1.280, so the v2.1.204 patch may have been inert as well; untested.)

1. **Setting gate renamed.** `Smi()` → `pCn()`, settings accessor `Bn()` → `lt()`. Same shape: `return lt().showThinkingSummaries??!1`. The request code splices the `redact-thinking-2026-02-12` beta out of the betas list whenever a display mode is resolved, so `showThinkingSummaries: true` in settings.json is functionally identical to patch #1.
2. **New narration renderer `Za`.** `case"thinking"` first tests `Tut(l)` = non-empty text AND `jle(l)`, which decodes the block's signature and checks for the "narration" classifier marker. Those blocks render through `Za` (Claude dot + `oa` prose) with **no** transcript/verbose gate. Ordinary thinking falls through to the gated path.
3. **Ordinary renderer `Ss`.** Replaces `Rer`. Compiler-memoized (`w(27)` cache). Content node is `j = ee ? e(oa,{dimColor,capProseWidth,children:z.trim()}) : e(n,{dimColor,italic,children:z.trim().replace(/\s+/g," ")})` with `ee = isTranscriptMode||verbose`. Label is `e(n,{"aria-label":"thinking:",dimColor:!0,italic:!0,children:nEt})`, `nEt="∴"`.
4. **`--thinking-display` flag and `thinking_display` bridge field.** Choices `summarized | omitted | highlights`. `highlights` is accepted only from Anthropic-hosted sessions and falls back to `omitted` on rejection.
5. **Mods (v2.1.287+) cannot reach thinking.** `RenderComponent` in the bundle is exactly `AskUserQuestion, UserMessage, AssistantMessage, ToolUse, ToolResult, ToolGroup, ToolProgress, CommandOutput, Spinner, TurnDuration, InfoNotice, SessionMode, PromptHint, AbovePrompt, Pane`. `AssistantMessage` is text blocks only. A `turn.step` hook can rewrite `TurnStepThinkingChunk` text but cannot restyle the block.

**Request-side gate — `pCn()`:**
```javascript
function pCn(){return lt().showThinkingSummaries??!1}
function i8o(e){if(e!==void 0)return{display:e,source:"flag"};let n=lt().showThinkingSummaries;if(n===void 0)return;return{display:n?"summarized":"omitted",source:"setting"}}
// Standard patch flips `??!1` → `??!0` (44=44 bytes).
```

**Outer case gate:**
```javascript
case"redacted_thinking":{if(!U&&!R){return null}...e(ja,{addMargin:h})...}
case"thinking":{if(Tut(l)){...return e(Za,{param:l,model:p,addMargin:h,shouldShowDot:E})}
  if(!U&&!R){return null}...e(Ss,{param:l,addMargin:h,isTranscriptMode:U,verbose:R})...}
// U=isTranscriptMode, R=verbose. Patch `if(!U&&!R){return null}` → `if(!1&&!1){return null}` (23=23), 2 sites.
```

**Renderer — `Ss` (relevant fragments):**
```javascript
function Ss(m){let C=w(27),{param:l,addMargin:p,isTranscriptMode:h,verbose:M}=m,{thinking:y}=l,...
  let z=Jg(y);if(!z){E=null;break Y}      // empty → render nothing (left alone on purpose)
  let ee=h||M;
  q=e(s,{minWidth:2,children:e(n,{"aria-label":"thinking:",dimColor:!0,italic:!0,children:nEt})})
  _=s;F="column";U=1;
  j=ee?e(oa,{dimColor:!0,capProseWidth:!0,children:z.trim()}):e(n,{dimColor:!0,italic:!0,children:z.trim().replace(/\s+/g," ")})
  ...
  ie=e(_,{flexDirection:F,flexGrow:U,children:j})
  te=r(v,{flexDirection:"row",marginTop:W,width:H,children:[q,ie]})
```

**Custom Peach swaps (both inside `Ss`, 126=126 and 66=66 bytes):**
```javascript
// content: drop the dead compact branch (67 bytes) to pay for a round peach border
j=e(s,{borderStyle:"round",borderColor:"#ffc27a",paddingX:1,children:e(oa,{dimColor:!0,capProseWidth:!0,children:z.trim()}) })
// label: drop aria-label (25 bytes) to fit the surrogate-pair emoji escape, 14 spaces pad
e(n,{              dimColor:!0,italic:!0,children:"🍑"})
```

**Key identifiers:**
- Ordinary renderer: `Ss` | Narration renderer: `Za` | Narration predicate: `Tut` / `jle` | Setting gate: `pCn` | Settings: `lt`
- jsx: `e` | jsxs: `r` | Box: `s` | Text: `n` | Prose renderer: `oa` | Text cleaner: `Jg`
- Case guard vars: `U` (isTranscriptMode) | `R` (verbose) | Glyph var: `nEt="∴"` | Redact beta var: `Xzt`
- Display picker: `H9r` / `M9r` / `a8o` | Flag choices: `dWe=["summarized","omitted","highlights"]`

**Notable changes from v2.1.204:** the `if(!fco){return null}` hardening patch is dropped (its `Ss` equivalent `if(!z){E=null;break Y}` would render empty boxes for redacted blocks). Standard/Custom are 3 string patches (pragma + 2) plus the bytecode-pointer clear; Custom Peach is 5 string patches plus the clear. `--restore` reverses every swap and puts the bytecode pointers back from the sidecar; the `__BUN` segment is then byte-identical to the original.

## v2.1.204 (npm, binary)

**Architectural rewrite — thinking pipeline restructured around a new API opt-in.**

v2.1.204 is not a simple identifier rotation. Anthropic reworked how thinking blocks are requested, returned, and displayed:

1. **Server-side default flipped.** Claude Opus 4.7 (mid-2026) introduced a new `thinking.display` request parameter with values `"summarized"` or `"omitted"`. The **default is `"omitted"`** — the API returns thinking blocks with only a cryptographic signature and no text unless the client explicitly opts in.
2. **New client-side gate.** A single boolean setting `showThinkingSummaries` (in `~/.claude/settings.json`) drives both the outbound request (`display:"summarized"`) and whether the legacy `redact-thinking-2026-02-12` beta header is attached. Both mechanisms are now paired — flipping one implicitly disables the other.
3. **Renderer refactored.** The old `hideInTranscript` prop and the compact-vs-expanded internal split were removed. The new `Rer` component has one inner emptiness check and a single ternary that picks between multi-line (`Kf`) and whitespace-collapsed one-liner (`h`) based on `xtd = isTranscriptMode||verbose`.
4. **JSX runtime migration.** The bundle now uses `Ste.jsx(A, ...)` instead of `React.createElement(A, ...)`. Every render site is shorter, which tightens the byte budget for visual customization.
5. **Bundle no longer duplicated.** Inside the `__BUN` Mach-O segment, the JS bundle now appears **once** — the two byte-identical copies from v2.1.113–v2.1.145 are gone. `replaceAll` on binary substitution is still safe but no longer required.
6. **Inline label literal removed.** The `"∴ Thinking…"` string is gone from the bundle; only the glyph variable `OQo="∴"` remains. Downstream fingerprint-based detectors need new anchors.

**Request-side gate — `Smi()`:**
```javascript
function Smi(){return Bn().showThinkingSummaries??!1}
// Consumed at:
//   WGl(...)  — decides whether to send display:"summarized" (Opus 4.7+ path)
//   if(i&&_Ir(e)&&!Rn()&&!Smi()) t.push(Nwr)  — Nwr = "redact-thinking-2026-02-12"
// Standard patch flips `??!1` → `??!0` (44=44 bytes). This single edit does both
// jobs: enables summarized thinking on Opus 4.7+ AND skips the legacy redact header
// on older models.
```

**Display-value picker — `WGl` / `GGl`:**
```javascript
function WGl({explicitDisplay:e,isNonInteractive:t,outputFormat:r,verbose:n}){
  if(e) return e;
  if(!t) return Smi()?"summarized":void 0;
  if(r==="text"||r==="json"&&!n) return "omitted";
  return
}
function GGl(e,{...,sessionDisplayExplicit:i}){
  if(i||!o||t||r||n||e.type==="disabled"||e.display==="omitted") return e;
  return {...e,display:"omitted"}
}
```

**Outer case gate (equivalent of the old Le5/ni1 gate function):**
```javascript
case"redacted_thinking":{if(!cit&&!BY){return null}...}
case"thinking":{if(!cit&&!BY){return null}
  ...Kd.jsx(Rer,{addMargin:ej,param:XO,isTranscriptMode:cit,verbose:BY})...
}
// cit=isTranscriptMode, BY=verbose. Custom-peach patches `!cit&&!BY` → `!(1)&&!!0`
// (9=9 bytes). One search matches both cases — bundle is single-copy, so a single
// replace-all touches both sites.
```

**Renderer — `Rer`:**
```javascript
function Rer(mHC){
  let Itd=Htd.c(7),
      {param:hHC,addMargin:Mey,isTranscriptMode:gHC,verbose:yHC}=mHC,
      {thinking:fco}=hHC,
      _HC=Mey===void 0?!1:Mey;
  if(!fco){return null}                        // ← standard patch: `!fco` → `!(1)`
  let xtd=gHC||yHC;                            // isTranscriptMode || verbose
  const ktd=_HC?1:0;
  // Label:
  Ney = Ste.jsx(A,{minWidth:2,children:Ste.jsx(h,{"aria-label":"thinking:",dimColor:!0,italic:!0,children:OQo})})
  // Content ternary:
  tfs = Ste.jsx(A,{flexDirection:"column",flexGrow:1,
    children: xtd
      ? Ste.jsx(Kf,{dimColor:!0,children:fco.trim()})                              // multi-line
      : Ste.jsx(h,{dimColor:!0,italic:!0,children:fco.trim().replace(/\s+/g," ")}) // compact one-liner
  })
  // Assembly:
  Fey = Ste.jsxs(A,{flexDirection:"row",marginTop:ktd,width:"100%",children:[Ney,tfs]})
  return Fey
}
```

**Key identifiers:**
- Renderer: `Rer` | Setting-gate: `Smi` | Display-picker: `WGl` | Request normalizer: `GGl`
- JSX runtime: `Ste` (imports `jsx` + `jsxs`) | Box: `A` | Text: `h` | Multi-line Text: `Kf`
- Case-level guard vars: `cit` (isTranscriptMode) | `BY` (verbose) | `fco` (thinking content)
- Glyph var: `OQo="∴"` | Redact header var: `Nwr` = `"redact-thinking-2026-02-12"` (legacy path)

**Notable changes from v2.1.145:**
- Component: `NA6` → `Rer` (also role split — request-side setting gate is now `Smi`)
- React imports: `nJH.default.createElement(B,...)` → `Ste.jsx(A,...)` / `Ste.jsxs(A,...)`
- Box: `B` → `A` | Text: `V` → `h` | Multi-line Text: (new) `Kf`
- Gate function: `Le5` removed — case-level `!cit&&!BY` guard instead
- Redact-header condition: `if(O&&gD9(H)&&!R8()&&g8().showThinkingSummaries!==!0)` → `if(i&&_Ir(e)&&!Rn()&&!Smi())` — the compound `showThinkingSummaries!==!0` check collapsed into the single `!Smi()` call
- `hideInTranscript` prop **removed** from the renderer entirely
- `"∴ Thinking…"` inline literal replaced by glyph-only variable reference (`OQo`)
- `__BUN` bundle is single-copy (previously duplicated at offset 113,478,872)
- Cache-hook slot count reduced from 9 to 7 (`Htd.c(7)`)

**Patch set (5 same-length patches in the custom-peach variant, all byte-verified):**

| # | Purpose | Search → Replace | Bytes |
|---|---------|------------------|-------|
| 1 | Smi opt-in: request `display:"summarized"` + skip redact header | `Smi(){return Bn().showThinkingSummaries??!1}` → `??!0}` | 44=44 |
| 2 | Outer case guard bypass (thinking + redacted_thinking) | `!cit&&!BY` → `!(1)&&!!0` | 9=9 |
| 3 | Rer defensive: never null on empty content | `if(!fco){return null}` → `if(!(1)){return null}` | 21=21 |
| 4 | **Content Box: peach border + forced multi-line** (wide `tfs` swap) — outer content Box props swapped to `borderStyle:"single",borderColor:"#ffc27a",paddingX:1,flexGrow:1`, forces the `!!1` ternary, and reduces the dead compact branch to `null` (freed bytes exactly offset the border props) | see below | 184=184 |
| 5 | **Label: 🍑 peach emoji** — replaces the `∴` glyph reference (`children:OQo`) with a surrogate-pair escape (`"🍑"`); the `aria-label` prop is dropped to fit the byte budget (14 spaces of padding restore length parity) | see below | 72=72 |

Peach color: `#ffc27a` (hex sends the exact RGB triplet — no ANSI palette lookup, no theme remap). Named color like `"red"` renders gray on some terminal themes; hex bypasses that.

Patch 4 swap (both sides 184 bytes):

```javascript
// SEARCH:
tfs=Ste.jsx(A,{flexDirection:"column",flexGrow:1,children:xtd?Ste.jsx(Kf,{dimColor:!0,children:fco.trim()}):Ste.jsx(h,{dimColor:!0,italic:!0,children:fco.trim().replace(/\s+/g," ")})})

// REPLACE (39 trailing spaces before `})` for length parity):
tfs=Ste.jsx(A,{borderStyle:"single",borderColor:"#ffc27a",paddingX:1,flexGrow:1,children:!!1?Ste.jsx(Kf,{dimColor:!0,children:fco.trim()}):null                                       })
```

Patch 5 swap (both sides 72 bytes):

```javascript
// SEARCH:
Ste.jsx(h,{"aria-label":"thinking:",dimColor:!0,italic:!0,children:OQo})

// REPLACE (14 leading spaces after `{` for length parity):
Ste.jsx(h,{              dimColor:!0,italic:!0,children:"🍑"})
```

Standard variant = patches #1–#3. Custom variant = same as Standard (parity). Custom-peach = all five.

**Why not color the Kf content?** `Kf` is a syntax-highlighter wrapper (defined at ~156,145,000 in the `__BUN` segment as `Kf(XJu){...vJg=QJu.syntaxHighlightingDisabled?null:Vme()...Ste.jsx(gcs,{...XJu,highlight:vJg})}`). Passing `color:"red"` through the `...XJu` spread has no visible effect because the highlighter overrides child colors. The visual budget in v2.1.204 is best spent on the outer Ink Box (border, drawn by the Box itself) and the plain-Text label — both are independent of the highlighter.

---

## v2.1.145 (npm, binary)

**Standard identifier rotation — same Bun SEA architecture as v2.1.113/v2.1.116/v2.1.119/v2.1.121.**

v2.1.145 keeps the binary format. Notably, the `__BUN` segment in this build now contains a **single** copy of the JS bundle (earlier versions shipped two byte-identical copies). All six patches from v2.1.121's custom-peach variant port over one-to-one after identifier rotation — every search/replace pair retained the same byte length, so the same-length byte-patch + ad-hoc `codesign` workflow continues to work.

**Redact-thinking beta header:**
```javascript
// In beta header builder function:
if(O&&gD9(H)&&!R8()&&g8().showThinkingSummaries!==!0)_.push(x4_);
// x4_ = "redact-thinking-2026-02-12"
// ← Patch changes O to 0 (same length) so condition is always false
```

**Function signature:**
```javascript
function NA6(H){let _=lg7.c(9),{param:q,addMargin:K,isTranscriptMode:O,verbose:T,hideInTranscript:$}=H,{thinking:z}=q,A=K===void 0?!1:K,Y=$===void 0?!1:$;
  if(!z)return null;
  if(Y)return null;      // ← Patch changes Y -> 0 (same length) so always false
  if(!(O||T)){...}       // ← Patch changes (O||T) -> (1||1) so condition is always false
}
```

**Gate function (Le5):**
```javascript
case"redacted_thinking":{if(!D&&!$)return null;  // ← Custom-peach patch: !D&&!$ -> !1&&!1
case"thinking":{if(!D&&!$)return null;           // ← Custom-peach patch: same
```

**Key identifiers:**
- Component: `NA6` | React: `nJH` | Box: `B` | Text: `V` | ThinkingContent: `eA`
- Gate: `Le5` | Spinner sub-component: `IM` | Cache hook: `lg7.c(9)` (9 slots)
- Redact header var: `x4_` = `"redact-thinking-2026-02-12"`

**Notable changes from v2.1.121:**
- Component renamed: `K96` → `NA6`
- React import: `c$H` → `nJH`
- Box: `p` → `B`
- Text: `v` → `V`
- ThinkingContent: `fY` → `eA`
- Spinner: `Uf` → `IM`
- Cache: `VP7.c(9)` → `lg7.c(9)` (still 9 slots)
- Gate: `dW5` → `Le5`, conditional variables renamed (`!J&&!A` → `!D&&!$`)
- Redact header variable: `CI_` → `x4_`
- Redact conditional helpers: `e89` → `gD9`, `S8` → `R8`, `I8` → `g8`
- Destructuring swap inside NA6: `hideInTranscript:A,thinking:$` → `hideInTranscript:$,thinking:z` (mirrors the v2.1.119→v2.1.121 transition)
- Live-branch local vars: addMargin computed `z` → `A`; compact inner `P` → `X`; compact wrap `X` → `P`; expanded margin `D` → `j`; expanded header element `j` → `J`; thinking content element `J` → `D`; final element `f` unchanged
- Bundle no longer duplicated inside `__BUN` — only one match per pattern (previous versions had two)

**6th patch (custom-peach only) — force `thinking.display="summarized"`:**

Same mechanism as v2.1.121 — the server still defaults thinking display to `"omitted"` (empty thinking text) unless the client explicitly sets `display:"summarized"`. v2.1.145 renamed the locals controlling thinking-config:

```javascript
// Original (22 bytes):
x6=P6?q.display:void 0
// Patched (22 bytes, 7 trailing spaces for length parity):
x6="summarized"
```

`x6` feeds into both `E8={type:"adaptive",display:x6}` and the enabled path, so both thinking-config paths now request summarized output. Variable rename from v2.1.121: `$_` → `x6`, `U_` → `P6`.

---

## v2.1.121 (npm, binary)

**Standard identifier rotation — same Bun SEA architecture as v2.1.113/v2.1.116/v2.1.119.**

v2.1.121 keeps the binary format; the JS bundle still appears as two byte-identical copies inside the `__BUN` segment (offset 72,155,136 / +123,294,720 on the macOS arm64 build — slightly shifted from v2.1.119). All six patches from v2.1.119's custom-peach variant port over one-to-one after identifier rotation — every search/replace pair retained the same byte length, so the same-length byte-patch + ad-hoc `codesign` workflow continues to work.

**Redact-thinking beta header:**
```javascript
// In beta header builder function:
if(O&&e89(H)&&!S8()&&I8().showThinkingSummaries!==!0)_.push(CI_);
// CI_ = "redact-thinking-2026-02-12"
// ← Patch changes O to 0 (same length) so condition is always false
```

**Function signature:**
```javascript
function K96(H){let _=VP7.c(9),{param:q,addMargin:K,isTranscriptMode:O,verbose:T,hideInTranscript:A}=H,{thinking:$}=q,z=K===void 0?!1:K,Y=A===void 0?!1:A;
  if(!$)return null;
  if(Y)return null;      // ← Patch changes Y -> 0 (same length) so always false
  if(!(O||T)){...}       // ← Patch changes (O||T) -> (1||1) so condition is always false
}
```

**Gate function (dW5):**
```javascript
case"redacted_thinking":{if(!J&&!A)return null;  // ← Custom-peach patch: !J&&!A -> !1&&!1
case"thinking":{if(!J&&!A)return null;           // ← Custom-peach patch: same
```

**Key identifiers:**
- Component: `K96` | React: `c$H` | Box: `p` | Text: `v` | ThinkingContent: `fY`
- Gate: `dW5` | Spinner sub-component: `Uf` | Cache hook: `VP7.c(9)` (9 slots)
- Redact header var: `CI_` = `"redact-thinking-2026-02-12"`

**Notable changes from v2.1.119:**
- Component renamed: `_86` → `K96`
- React import: `j$H` → `c$H`
- Text: `k` → `v`
- ThinkingContent: `rz` → `fY`
- Spinner: `qj` → `Uf`
- Cache: `Ij7.c(9)` → `VP7.c(9)` (still 9 slots)
- Gate: `ZJ5` → `dW5`, conditional variables renamed (`!f&&!$` → `!J&&!A`)
- Redact header variable: `EE_` → `CI_`
- Redact conditional helpers: `K_9` → `e89`, `h8` → `S8`, `x8` → `I8`
- Destructuring swap inside K96: `hideInTranscript:$,thinking:A` → `hideInTranscript:A,thinking:$`
- Live-branch local vars: `M,D,j,J` → `M,D,j,J` for first-branch and dead-code, but in the live render path the thinking element variable is `J` (was `f`) and the final returned element is `f` (was `J`)
- Box (`p`) unchanged — first time Box has held its name for two consecutive releases since v2.1.116→v2.1.119

**6th patch (custom-peach only) — force `thinking.display="summarized"`:**

Same mechanism as v2.1.119 — the server still defaults thinking display to `"omitted"` (empty thinking text) unless the client explicitly sets `display:"summarized"`. v2.1.121 renamed the flow variable controlling thinking-config:

```javascript
// Original (22 bytes):
$_=U_?q.display:void 0
// Patched (22 bytes, 7 trailing spaces for length parity):
$_="summarized"
```

`$_` feeds into both `J_={type:"adaptive",display:$_}` and `J_={type:"enabled",...,display:$_}`, so both thinking-config paths now request summarized output. Variable rename from v2.1.119: `eH` → `U_`.

---

## v2.1.119 (npm, binary)

**Standard identifier rotation — same Bun SEA architecture as v2.1.113/v2.1.116.**

v2.1.119 keeps the binary format; the JS bundle still appears as two byte-identical copies inside the `__BUN` segment (offsets 72,204,288 / +120,951,224 on the macOS arm64 build). All six patches from v2.1.116's custom-peach variant port over one-to-one after identifier rotation — every search/replace pair retained the same byte length, so the same-length byte-patch + ad-hoc `codesign` workflow continues to work.

**Redact-thinking beta header:**
```javascript
// In beta header builder function:
if(O&&K_9(H)&&!h8()&&x8().showThinkingSummaries!==!0)_.push(EE_);
// EE_ = "redact-thinking-2026-02-12"
// ← Patch changes O to 0 (same length) so condition is always false
```

**Function signature:**
```javascript
function _86(H){let _=Ij7.c(9),{param:q,addMargin:K,isTranscriptMode:O,verbose:T,hideInTranscript:$}=H,{thinking:A}=q,z=K===void 0?!1:K,Y=$===void 0?!1:$;
  if(!A)return null;
  if(Y)return null;      // ← Patch changes Y -> 0 (same length) so always false
  if(!(O||T)){...}       // ← Patch changes (O||T) -> (1||1) so condition is always false
}
```

**Gate function (ZJ5):**
```javascript
case"redacted_thinking":{if(!f&&!$)return null;  // ← Custom-peach patch: !f&&!$ -> !1&&!1
case"thinking":{if(!f&&!$)return null;           // ← Custom-peach patch: same
```

**Key identifiers:**
- Component: `_86` | React: `j$H` | Box: `p` | Text: `k` | ThinkingContent: `rz`
- Gate: `ZJ5` | Spinner sub-component: `qj` | Cache hook: `Ij7.c(9)` (9 slots)
- Gate's cache: `N86.c(48)` (48 slots)
- Redact header var: `EE_` = `"redact-thinking-2026-02-12"`

**Notable changes from v2.1.116:**
- Component renamed: `Vi_` → `_86`
- React import: `L5H` → `j$H`
- Box: `m` → `p`
- Text: `L` → `k`
- ThinkingContent: `pA` → `rz`
- Spinner: `jY` → `qj`
- Cache: `u97.c(9)` → `Ij7.c(9)` (still 9 slots)
- Gate: `RH5` → `ZJ5`, conditional unchanged (`!f&&!$`)
- Gate's cache: `oi_.c(48)` → `N86.c(48)`
- Redact header variable: `fZ_` → `EE_`
- Redact conditional helpers: `zFq` → `K_9`, `S8` → `h8`, `y8` → `x8`
- Live-branch local vars: `J,j,D,M` → `M,D,j,J` (first-branch top local J→M; expanded-branch `z?1:0` var j→D and memoized elem D→j; final returned elem M→J)

**6th patch (custom-peach only) — force `thinking.display="summarized"`:**

Same mechanism as v2.1.116 — the server still defaults thinking display to `"omitted"` (empty thinking text) unless the client explicitly sets `display:"summarized"`. v2.1.119 renamed the flow variables:

```javascript
// Original (22 bytes):
$_=eH?q.display:void 0
// Patched (22 bytes, 7 trailing spaces for length parity):
$_="summarized"
```

`$_` feeds into both `J_={type:"adaptive",display:$_}` and `J_={type:"enabled",...,display:$_}`, so both thinking-config paths now request summarized output. The check `if(J_&&$_){let F_=lH.indexOf(EE_);if(F_!==-1)lH.splice(F_,1)}` even splices out the redact-thinking header automatically once `$_` is truthy, making this patch redundant with #1 in the normal case (both are kept for defence-in-depth).

---

## v2.1.116 (npm, binary)

**Standard identifier rotation — same Bun SEA architecture as v2.1.113.**

v2.1.116 keeps the binary format introduced in v2.1.113 (Mach-O with embedded
`__BUN` segment containing two byte-identical copies of the JS bundle). All
identifiers rotated, but every search/replace pair retained the same byte
length, so the same-length byte-patch + ad-hoc `codesign` workflow continues
to work cleanly. The custom-peach 5th patch (visual styling) was rebuilt with
v2.1.116's variable layout — note that the live and dead-code branches swapped
their local variable names (`f,j,D,M` → `j,D,f,M`) and the final `createElement`
argument order changed from `j,D` to `D,f`.

**Redact-thinking beta header:**
```javascript
// In beta header builder function:
if(O&&zFq(H)&&!S8()&&y8().showThinkingSummaries!==!0)_.push(fZ_);
// fZ_ = "redact-thinking-2026-02-12"
// ← Patch changes O to 0 (same length) so condition is always false
```

**Function signature:**
```javascript
function Vi_(H){let _=u97.c(9),{param:q,addMargin:K,isTranscriptMode:O,verbose:T,hideInTranscript:$}=H,{thinking:A}=q,z=K===void 0?!1:K,Y=$===void 0?!1:$;
  if(!A)return null;
  if(Y)return null;      // ← Patch changes Y -> 0 (same length) so always false
  if(!(O||T)){...}       // ← Patch changes (O||T) -> (1||1) so condition is always false
}
```

**Gate function (RH5):**
```javascript
case"redacted_thinking":{if(!f&&!$)return null;  // ← Custom-peach patch: !f&&!$ -> !1&&!1
case"thinking":{if(!f&&!$)return null;           // ← Custom-peach patch: same
```

**Key identifiers:**
- Component: `Vi_` | React: `L5H` | Box: `m` | Text: `L` | ThinkingContent: `pA`
- Gate: `RH5` | Spinner sub-component: `jY` | Cache hook: `u97.c(9)` (9 slots)
- Gate's React: `b1` | Gate's cache: `oi_.c(48)` | Redacted component: `_97`
- Redact header var: `fZ_` = `"redact-thinking-2026-02-12"`

**Notable changes from v2.1.113:**
- Component renamed: `Yl_` → `Vi_`
- React import: `g1H` → `L5H`
- ThinkingContent: `SA` → `pA`
- Spinner: `iz` → `jY`
- Cache: `R_7.c(9)` → `u97.c(9)` (still 9 slots)
- Gate: `ni1` → `RH5`, conditional variables renamed (`!D&&!$` → `!f&&!$`)
- Gate's React import: `S1` → `b1` | Gate's cache: `Cl_(48)` → `oi_.c(48)` | Redacted comp: `gH7` → `_97`
- Redact header variable: `v0_` → `fZ_`
- Redact conditional helpers: `Tmq` → `zFq`, `I8` → `S8`, `k8` → `y8`
- `hideInTranscript` local: `w` → `Y`
- Live-branch local vars: `f,j,D` → `j,D,f` (swapped roles), final `createElement` order `j,D` → `D,f`
- Box (`m`), Text (`L`) unchanged

**6th patch (custom-peach only) — force `thinking.display="summarized"`:**

v2.1.116 introduced a new API parameter `thinking.display` with values `"summarized"` or `"omitted"`. When the client omits this parameter, the server defaults to `"omitted"` — returning thinking blocks with only a cryptographic `signature` field and `thinking:""` (empty text). Without text content, the render component hits `if(!A)return null` and nothing displays, even with all prior gate patches applied. Session trajectories confirm this: every returned thinking block has empty content until `display` is set.

The CLI exposes `--thinking-display summarized` (hidden flag) to request summarized text, but there is no settings.json equivalent — the flag must be passed on every launch. The custom-peach patch instead forces the in-code flow variable `oH` to the literal `"summarized"`:

```javascript
// Original (22 bytes):
oH=LH?q.display:void 0
// Patched (22 bytes, 7 trailing spaces for length parity):
oH="summarized"
```

`oH` feeds into both thinking-config builders:
- Adaptive path: `__={type:"adaptive",display:oH}` (used for opus-4-7 because the `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING` env var only applies to opus-4-6/sonnet-4-6)
- Enabled-with-budget path: `__={budget_tokens:C_,type:"enabled",display:oH}` (used for older models)

Both paths now send `display:"summarized"` to the API, the server returns thinking text, and the patched `Vi_` renders it in the peach-bordered box.

---

## v2.1.113 (npm, binary)

**BREAKING: npm now ships a native Bun SEA binary instead of a `cli.js`.**

The package installs a ~200 MB Mach-O binary (`bin/claude.exe`) containing a
bundled JS source inside a `__BUN` segment. The JS bundle is duplicated inside
the segment (two byte-identical copies offset 113,478,872 apart), so every
patch must be applied to all occurrences. Patches use **same-length byte
substitutions only** — any length change shifts Mach-O offsets and corrupts
the binary. On macOS the binary must be re-signed with an ad-hoc signature
(`codesign --force --sign -`) after patching or the loader rejects it.

**Redact-thinking beta header:**
```javascript
// In beta header builder function:
if(O&&Tmq(H)&&!I8()&&k8().showThinkingSummaries!==!0)_.push(v0_);
// v0_ = "redact-thinking-2026-02-12"
// ← Patch changes O to 0 (same length) so condition is always false
```

**Function signature:**
```javascript
function Yl_(H){let _=R_7.c(9),{param:q,addMargin:K,isTranscriptMode:O,verbose:T,hideInTranscript:$}=H,{thinking:A}=q,z=K===void 0?!1:K,w=$===void 0?!1:$;
  if(!A)return null;
  if(w)return null;      // ← Patch changes w -> 0 (same length) so always false
  if(!(O||T)){...}       // ← Patch changes (O||T) -> (1||1) so condition is always false
}
```

**Gate function (ni1):**
```javascript
case"redacted_thinking":{if(!D&&!$)return null;  // ← Custom-peach patch: !D&&!$ -> !1&&!1
case"thinking":{if(!D&&!$)return null;           // ← Custom-peach patch: same
```

**Key identifiers:**
- Component: `Yl_` | React: `g1H` | Box: `m` | Text: `L` | ThinkingContent: `SA`
- Gate: `ni1` | Spinner sub-component: `iz` | Cache hook: `R_7(9)` (9 slots)
- Gate's React: `S1` | Gate's cache: `Cl_(48)` | Redacted component: `gH7`
- Redact header var: `v0_` = `"redact-thinking-2026-02-12"`

**Notable changes from v2.1.112:**
- **Format**: `cli.js` (plaintext JS) → Mach-O binary (Bun SEA with embedded JS bundle)
- Install path: `~/.claude/local/.../cli.js` → `<npm-root>/@anthropic-ai/claude-code/bin/claude.exe`
- Component renamed: `cg8` → `Yl_`
- React import: `R96` → `g1H`
- Box: `u` → `m` | Text: `T` → `L` | ThinkingContent: `xw` → `SA`
- Gate: `wKY` → `ni1`, conditional variables renamed (`!M&&!O` → `!D&&!$`)
- Cache hook: `s(17)` → `R_7.c(9)` — inner component slots back down to 9
- Spinner sub-component: `U2` → `iz`
- Redact header variable: `pZ8` → `v0_`
- Redact conditional helpers: `ggq` → `Tmq`, `I7` → `I8`, `v7` → `k8`
- Patching technique: string replace in `.js` → same-length byte substitution in binary + `codesign`

---

## v2.1.112 (npm)

**Pure identifier rotation — no structural changes from v2.1.109.**

v2.1.112 preserves the v2.1.109 architecture exactly: 17-slot memo cache, same gate
conditional pattern (`if(!M&&!O)`), same redact-thinking header logic. Only the
minified short names changed.

**Function signature:**
```javascript
function cg8(q){let K=s(17),{param:_,addMargin:z,isTranscriptMode:Y,verbose:A,hideInTranscript:O}=q,{thinking:w}=_,...
  if(!w)return null;
  if(j)return null;      // ← Patch changes to if(!1)
  if(!(Y||A)){...}       // ← Patch changes to if(!1)
}
```

**Gate function (wKY):**
```javascript
case"thinking":{if(!M&&!O)return null;  // ← Custom-peach patch changes to if(!1)
case"redacted_thinking":{if(!M&&!O)return null;  // ← Same
```

**Key identifiers:**
- Component: `cg8` | React: `R96` | Box: `u` | Text: `T` | ThinkingContent: `xw`
- Gate: `wKY` | Spinner sub-component: `U2` | Cache hook: `s(17)`
- Redact header: `pZ8` = `"redact-thinking-2026-02-12"`

**Notable changes from v2.1.109:**
- Component renamed: `oF8` → `cg8`
- React import: `i36` → `R96`
- ThinkingContent: `kw` → `xw`
- Gate function: `m7Y` → `wKY`
- Spinner sub-component: `C2` → `U2`
- Redact header constant: `OZ8` → `pZ8`
- Redact conditional helpers: `rpq` → `ggq`, `m7` → `I7`, `D7` → `v7`
- Box (`u`), Text (`T`), cache hook (`s(17)`) unchanged
- Gate conditional pattern unchanged: `if(!M&&!O)return null`

---

## v2.1.109 (npm)

**Standard identifier rotation with cache slot expansion.**

v2.1.109 keeps the same architecture as v2.1.107 but grows the memo cache from 9 to 17 slots,
shifting the thinking component's slot indices from `K[0..8]` to `K[8..16]`. Gate conditional,
redact header, and overall function shape are unchanged.

**Function signature:**
```javascript
function oF8(q){let K=s(17),{param:_,addMargin:z,isTranscriptMode:Y,verbose:A,hideInTranscript:O}=q,{thinking:w}=_,...
  if(!w)return null;
  if(j)return null;      // ← Patch changes to if(!1)
  if(!(Y||A)){...}       // ← Patch changes to if(!1)
}
```

**Gate function (m7Y):**
```javascript
case"thinking":{if(!M&&!O)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `oF8` | React: `i36` | Box: `u` | Text: `T` | ThinkingContent: `kw`
- Gate: `m7Y` | Keybind: `C2` (sub-component) | Hook: `s`
- Redact header: `OZ8` = `"redact-thinking-2026-02-12"`

**Notable changes from v2.1.107:**
- Component renamed: `qU8` → `oF8`
- React import: `V96` → `i36`
- Text: `v` → `T` (uppercase again)
- ThinkingContent: `Ew` → `kw`
- Gate function: `d9Y` → `m7Y`
- Cache hook: `e(9)` → `s(17)` — slots doubled; indices shifted to 8–16
- Keybind sub-component: `I2` → `C2`
- Redact header constant: `nZ8` → `OZ8`
- Redact conditional helpers: `npq` → `rpq`, `b7` → `m7`, `X7` → `D7`
- Box (`u`) unchanged
- Gate conditional pattern unchanged: `if(!M&&!O)return null`

---

## v2.1.107 (npm)

**Standard identifier rotation — no structural changes from v2.1.104.**

v2.1.107 continues the same architecture: keybind display in a separate sub-component,
9 cache slots, and server-side thinking redaction that must be disabled.
Gate function uses numeric prefix (`d9Y`). Notable: Text component is now lowercase `v`
(was uppercase `V`), and cache hook simplified from `_6` to just `e`.

**Redact-thinking beta header:**
```javascript
// In beta header builder function:
if(Y&&npq(q)&&!b7()&&X7().showThinkingSummaries!==!0)K.push(nZ8);
// nZ8 = "redact-thinking-2026-02-12"
// ← Patch changes condition to if(!1) to prevent redaction
```

**Function signature:**
```javascript
function qU8(q){let K=e(9),{param:_,addMargin:z,isTranscriptMode:Y,verbose:A,hideInTranscript:O}=q,{thinking:w}=_,...
  if(!w)return null;
  if(j)return null;      // ← Patch changes to if(!1)
  if(!(Y||A)){...}       // ← Patch changes to if(!1)
}
```

**Gate function (d9Y):**
```javascript
case"thinking":{if(!M&&!O)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `qU8` | React: `V96` | Box: `u` | Text: `v` | ThinkingContent: `Ew`
- Gate: `d9Y` | Keybind: `I2` (sub-component) | Hook: `e`
- Redact header: `nZ8` = `"redact-thinking-2026-02-12"`

**Notable changes from v2.1.104:**
- Component renamed: `Ng8` → `qU8`
- React import: `O96` → `V96`
- Text changed: `V` → `v` (now lowercase)
- ThinkingContent: `S2` → `Ew`
- Gate function: `eOY` → `d9Y` (numeric prefix style)
- Cache hook: `_6(9)` → `e(9)` — same 9 slots
- Keybind sub-component: `Uw` → `I2`
- Redact header constant: `ID8` → `nZ8`
- Redact conditional changed: `OFq` → `npq`, `c7` → `b7`
- Box (`u`) unchanged
- Gate conditional pattern unchanged: `if(!M&&!O)return null`

---

## v2.1.104 (npm)

**Standard identifier rotation — no structural changes from v2.1.90.**

v2.1.104 continues the same architecture: keybind display in a separate sub-component,
9 cache slots, and server-side thinking redaction that must be disabled.
Gate function returns to ending in `Y` (`eOY`). Notable variable name swaps inside the
component: `verbose` is now `A` (was `$`), `thinking` is now `w` (was `A`), and header/content
local vars swapped (`X`=header, `M`=content instead of `M`=header, `X`=content).

**Redact-thinking beta header:**
```javascript
// In beta header builder function:
if(Y&&OFq(q)&&!c7()&&X7().showThinkingSummaries!==!0)K.push(ID8);
// ID8 = "redact-thinking-2026-02-12"
// ← Patch changes condition to if(!1) to prevent redaction
```

**Function signature:**
```javascript
function Ng8(q){let K=_6(9),{param:_,addMargin:z,isTranscriptMode:Y,verbose:A,hideInTranscript:O}=q,{thinking:w}=_,...
  if(!w)return null;
  if(j)return null;      // ← Patch changes to if(!1)
  if(!(Y||A)){...}       // ← Patch changes to if(!1)
}
```

**Gate function (eOY):**
```javascript
case"thinking":{if(!M&&!O)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `Ng8` | React: `O96` | Box: `u` | Text: `V` | ThinkingContent: `S2`
- Gate: `eOY` | Keybind: `Uw` (sub-component) | Hook: `_6`
- Redact header: `ID8` = `"redact-thinking-2026-02-12"`

**Notable changes from v2.1.90:**
- Component renamed: `AI8` → `Ng8`
- React import: `bK6` → `O96`
- Text changed: `T` → `V`
- ThinkingContent: `DA` → `S2`
- Gate function: `Udz` → `eOY` (back to ending in `Y`), conditional uses `if(!M&&!O)`
- Cache hook: `Y6(9)` → `_6(9)` — same 9 slots
- Keybind sub-component: `X2` → `Uw`
- Redact header constant: `sM8` → `ID8`
- Redact conditional changed: `Qbq` → `OFq`, `F7` → `c7`, `T7` → `X7`
- Box (`u`) unchanged
- Internal variable swaps: `verbose:$` → `verbose:A`, `thinking:A` → `thinking:w`

---

## v2.1.90 (npm)

**Standard identifier rotation — no structural changes from v2.1.89.**

v2.1.90 continues the same architecture: keybind display in a separate sub-component,
9 cache slots, and server-side thinking redaction that must be disabled.
Gate function variables unchanged from v2.1.89 (`if(!X&&!O)`).

**Redact-thinking beta header:**
```javascript
// In beta header builder function:
if(Y&&Qbq(q)&&!F7()&&T7().showThinkingSummaries!==!0)K.push(sM8);
// sM8 = "redact-thinking-2026-02-12"
// ← Patch changes condition to if(!1) to prevent redaction
```

**Function signature:**
```javascript
function AI8(q){let K=Y6(9),{param:_,addMargin:z,isTranscriptMode:Y,verbose:$,hideInTranscript:O}=q,{thinking:A}=_,...
  if(!A)return null;
  if(j)return null;      // ← Patch changes to if(!1)
  if(!(Y||$)){...}       // ← Patch changes to if(!1)
}
```

**Gate function (Udz):**
```javascript
case"thinking":{if(!X&&!O)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `AI8` | React: `bK6` | Box: `u` | Text: `T` | ThinkingContent: `DA`
- Gate: `Udz` | Keybind: `X2` (sub-component) | Hook: `Y6`
- Redact header: `sM8` = `"redact-thinking-2026-02-12"`

**Notable changes from v2.1.89:**
- Component renamed: `Wx8` → `AI8`
- React import: `DK6` → `bK6`
- Box changed: `m` → `u`
- ThinkingContent: `HA` → `DA`
- Gate function: `EQz` → `Udz`, conditional unchanged `if(!X&&!O)`
- Cache hook: `$6(9)` → `Y6(9)` — same 9 slots
- Keybind sub-component: `z2` → `X2`
- Redact header constant: `WM8` → `sM8`
- Redact conditional changed: `iCq` → `Qbq`, `g7` → `F7`, `Z7` → `T7`
- Text (`T`) unchanged

---

## v2.1.89 (npm)

**Standard identifier rotation — no structural changes from v2.1.85.**

v2.1.89 continues the same architecture: keybind display in a separate sub-component,
9 cache slots, and server-side thinking redaction that must be disabled.
Notable: the redact-thinking conditional dropped the `tengu_quiet_hollow` feature flag check.
Gate function no longer ends in `Y`.

**Redact-thinking beta header:**
```javascript
// In beta header builder function:
if(Y&&iCq(q)&&!g7()&&Z7().showThinkingSummaries!==!0)K.push(WM8);
// WM8 = "redact-thinking-2026-02-12"
// ← Patch changes condition to if(!1) to prevent redaction
```

**Function signature:**
```javascript
function Wx8(q){let K=$6(9),{param:_,addMargin:z,isTranscriptMode:Y,verbose:$,hideInTranscript:O}=q,{thinking:A}=_,...
  if(!A)return null;
  if(j)return null;      // ← Patch changes to if(!1)
  if(!(Y||$)){...}       // ← Patch changes to if(!1)
}
```

**Gate function (EQz):**
```javascript
case"thinking":{if(!X&&!O)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `Wx8` | React: `DK6` | Box: `m` | Text: `T` | ThinkingContent: `HA`
- Gate: `EQz` | Keybind: `z2` (sub-component) | Hook: `$6`
- Redact header: `WM8` = `"redact-thinking-2026-02-12"`

**Notable changes from v2.1.85:**
- Component renamed: `Xb8` → `Wx8`
- React import: `Zq6` → `DK6`
- ThinkingContent: `Q$` → `HA`
- Gate function: `Tpz` → `EQz` (no longer ends in `Y`), conditional uses `if(!X&&!O)`
- Cache hook: `A6(9)` → `$6(9)` — same 9 slots
- Keybind sub-component: `vj` → `z2`
- Box changed: `B` → `m` | Text (`T`) unchanged
- Redact-thinking: dropped `&&g8("tengu_quiet_hollow",!1)` check

---

## v2.1.85 (npm)

**Standard identifier rotation — no structural changes from v2.1.81.**

v2.1.85 continues the same architecture as v2.1.81: keybind display in a separate sub-component,
9 cache slots, and server-side thinking redaction that must be disabled.

**Redact-thinking beta header:**
```javascript
// In beta header builder function:
if(Y&&eF4(q)&&!p7()&&W7().showThinkingSummaries!==!0&&g8("tengu_quiet_hollow",!1))K.push(kU7);
// kU7 = "redact-thinking-2026-02-12"
// ← Patch changes condition to if(!1) to prevent redaction
```

**Function signature:**
```javascript
function Xb8(q){let K=A6(9),{param:_,addMargin:z,isTranscriptMode:Y,verbose:$,hideInTranscript:A}=q,{thinking:O}=_,...
  if(!O)return null;
  if(j)return null;      // ← Patch changes to if(!1)
  if(!(Y||$)){...}       // ← Patch changes to if(!1)
}
```

**Gate function (Tpz):**
```javascript
case"thinking":{if(!M&&!A)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `Xb8` | React: `Zq6` | Box: `B` | Text: `T` | ThinkingContent: `Q$`
- Gate: `Tpz` | Keybind: `vj` (sub-component) | Hook: `A6`
- Redact header: `kU7` = `"redact-thinking-2026-02-12"`

**Notable changes from v2.1.81:**
- Component renamed: `rE8` → `Xb8`
- React import: `A16` → `Zq6`
- ThinkingContent: `zw` → `Q$`
- Gate function: `ty_` → `Tpz`, conditional uses `if(!M&&!A)` (different var names)
- Cache hook: `z6(9)` → `A6(9)` — same 9 slots
- Keybind sub-component: `E$` → `vj`
- Box (`B`) and Text (`T`) unchanged

---

## v2.1.81 (npm)

**Structural change: keybind display extracted to sub-component.**

v2.1.81 refactored the thinking component — the keybind helper (`SK` / `"app:toggleTranscript"`)
has been moved to a separate `E$` sub-component, reducing cache slots from 11 to 9.
Server-side thinking redaction (introduced in v2.1.76) is still present and must be disabled.

**Redact-thinking beta header:**
```javascript
// In beta header builder function:
if(Y&&RC7(A)&&!K7()&&kA().showThinkingSummaries!==!0&&l8("tengu_quiet_hollow",!1))q.push(nIA);
// nIA = "redact-thinking-2026-02-12"
// ← Patch changes condition to if(!1) to prevent redaction
```

**Function signature:**
```javascript
function rE8(A){let q=z6(9),{param:K,addMargin:_,isTranscriptMode:Y,verbose:z,hideInTranscript:w}=A,{thinking:O}=K,...
  if(!O)return null;
  if(H)return null;      // ← Patch changes to if(!1)
  if(!(Y||z)){...}       // ← Patch changes to if(!1)
}
```

**Gate function (ty_):**
```javascript
case"thinking":{if(!X&&!w)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `rE8` | React: `A16` | Box: `B` | Text: `T` | ThinkingContent: `zw`
- Gate: `ty_` | Keybind: `SK` (in `E$`) | Hook: `z6`
- Redact header: `nIA` = `"redact-thinking-2026-02-12"`

**Notable changes from v2.1.76:**
- Component renamed: `_N1` → `rE8`
- React import: `lY6` → `A16`
- Box: `m` → `B`
- ThinkingContent: `U_` → `zw`
- Gate function: `oTY` → `ty_`, conditional uses `if(!X&&!w)` (different var names)
- Cache hook: `A6(11)` → `z6(9)` — reduced from 11 to 9 slots
- Keybind helper: `Rq` → `SK`, moved to separate `E$` sub-component
- Text (`T`) unchanged

---

## v2.1.76 (npm)

**BREAKING: Server-side thinking redaction introduced.**

v2.1.76 added a new `"redact-thinking-2026-02-12"` API beta header that tells the server
to return `redacted_thinking` blocks (empty) instead of `thinking` blocks (with content).
This header is sent by default unless `showThinkingSummaries` is `true` in settings.
**All patches must now disable this header** in addition to the rendering fixes, or thinking
content will never be received from the API.

**Redact-thinking beta header:**
```javascript
// In beta header builder function (memoized via e1):
if(z&&Bvq(A)&&!q7()&&mA().showThinkingSummaries!==!0&&w8("tengu_quiet_hollow",!1))q.push(wLA);
// wLA = "redact-thinking-2026-02-12"
// ← Patch changes condition to if(!1) to prevent redaction
```

**Function signature:**
```javascript
function _N1(A){let q=A6(11),{param:K,addMargin:Y,isTranscriptMode:z,verbose:_,hideInTranscript:w}=A,{thinking:O}=K,...
  if(!O)return null;
  if(H)return null;      // ← Patch changes to if(!1)
  if(!(z||_)){...}       // ← Patch changes to if(!1)
}
```

**Gate function (oTY):**
```javascript
case"thinking":{if(!D&&!w)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `_N1` | React: `lY6` | Box: `m` | Text: `T` | ThinkingContent: `U_`
- Gate: `oTY` | Keybind: `Rq` | Hook: `A6`
- Redact header: `wLA` = `"redact-thinking-2026-02-12"`

**Notable changes from v2.1.74:**
- **NEW**: Server-side thinking redaction via `"redact-thinking-2026-02-12"` beta header
- Component renamed: `kv1` → `_N1`
- React import: `NY6` → `lY6`
- ThinkingContent: `d_` → `U_`
- Gate function: `TGY` → `oTY`, conditional uses `if(!D&&!w)` (same 2-var pattern)
- Keybind helper: `yq` → `Rq`
- Local vars inside collapsed block shuffled: `f,Z,G` → `Z,G,f`
- Box (`m`), Text (`T`), Cache (`A6`) unchanged

---

## v2.1.74 (npm)

**Function signature:**
```javascript
function kv1(A){let q=A6(11),{param:K,addMargin:Y,isTranscriptMode:z,verbose:_,hideInTranscript:w}=A,{thinking:O}=K,...
  if(!O)return null;
  if(H)return null;      // ← Patch changes to if(!1)
  if(!(z||_)){...}       // ← Patch changes to if(!1)
}
```

**Gate function (TGY):**
```javascript
case"thinking":{if(!D&&!w)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `kv1` | React: `NY6` | Box: `m` | Text: `T` | ThinkingContent: `d_`
- Gate: `TGY` | Keybind: `yq` | Hook: `A6`

**Notable changes from v2.1.69:**
- Component renamed: `LN1` → `kv1`
- React import: `Ww6` → `NY6`
- Box component: `B` → `m`
- ThinkingContent: `zO` → `d_`
- Gate function: `TcY` → `TGY`, conditional uses `if(!D&&!w)` (same 2-var pattern)
- Internal variables shuffled: verbose/hideInTranscript swapped `w`/`_`

---

## v2.1.69 (npm)

**Function signature:**
```javascript
function LN1(A){let q=K6(11),{param:K,addMargin:Y,isTranscriptMode:z,verbose:w,hideInTranscript:_}=A,{thinking:$}=K,...
  if(!$)return null;
  if(H)return null;      // ← Patch changes to if(!1)
  if(!(z||w)){...}       // ← Patch changes to if(!1)
}
```

**Gate function (TcY):**
```javascript
case"thinking":{if(!D&&!_)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `LN1` | React: `Ww6` | Box: `B` | Text: `T` | ThinkingContent: `zO`
- Gate: `TcY` | Keybind: `YK` | Hook: `K6`

**Notable changes from v2.1.63:**
- Component renamed: `qN1` → `LN1`
- React import: `$z6` → `Ww6`
- Box component: `m` → `B`
- ThinkingContent: `GH` → `zO`
- Gate function: `ZgY` → `TcY`, conditional uses `if(!D&&!_)` (same 2-var pattern)

---

## v2.1.63 (npm)

**Function signature:**
```javascript
function qN1(A){let q=w6(11),{param:K,addMargin:Y,isTranscriptMode:z,verbose:w,hideInTranscript:_}=A,{thinking:$}=K,...
  if(!$)return null;
  if(H)return null;      // ← Patch changes to if(!1)
  if(!(z||w)){...}       // ← Patch changes to if(!1)
}
```

**Gate function (ZgY):**
```javascript
case"thinking":{if(!X&&!_)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `qN1` | React: `$z6` | Box: `m` | Text: `T` | ThinkingContent: `GH`
- Gate: `ZgY` | Keybind: `MK` | Hook: `w6`

**Notable changes from v2.1.50:**
- Component function restructured: cache size reduced from 16 to 11
- Visibility check inlined: `if(!(z||w))` instead of `let X=z||w; if(!X)`
- Gate condition simplified: `if(!X&&!_)` (2 vars) instead of `if(!X&&!T&&!_)` (3 vars)

---

## v2.1.44 (npm)

**Function signature:**
```javascript
function dW6(A){let q=e(17),{param:K,addMargin:Y,isTranscriptMode:z,hideInTranscript:w}=A,{thinking:H}=K,...
  if(!H&&!J)return null;
  if(O)return null;  // ← Patch changes to if(!1)
  let j=z;
  if(!j){...}        // ← Patch changes to if(!1)
}
```

**Gate function (fyY):**
```javascript
case"thinking":{if(!D&&!Z)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `dW6` | React: `O91` | Box: `I` | Text: `f` | ThinkingContent: `SJ`
- Gate: `fyY` | Keybind: `fK` | Hook: `e`

---

## v2.1.37 (npm)

**Function signature:**
```javascript
function Mj6(A){let q=A1(17),{param:K,addMargin:Y,isTranscriptMode:z,hideInTranscript:w}=A,{thinking:H}=K,...
  if(!H&&!J)return null;
  if(O)return null;  // ← Patch changes to if(!1)
  let D=z;
  if(!D){...}        // ← Patch changes to if(!1)
}
```

**Gate function (iGY):**
```javascript
case"thinking":{if(!j&&!Z)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `Mj6` | React: `y31` | Box: `I` | Text: `f` | ThinkingContent: `MJ`
- Gate: `iGY` | Keybind: `LK` | Hook: `A1`

---

## v2.1.32 (npm)

**Function signature:**
```javascript
function Cj6(A){let q=A1(17),{param:K,addMargin:Y,isTranscriptMode:z,hideInTranscript:w}=A,{thinking:H}=K,...
  if(!H&&!J)return null;
  if($)return null;  // ← Patch changes to if(!1)
  let D=z;
  if(!D){...}        // ← Patch changes to if(!1)
}
```

**Gate function (EPY):**
```javascript
case"thinking":{if(!j&&!Z)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `Cj6` | React: `L31` | Box: `I` | Text: `f` | ThinkingContent: `$J`
- Gate: `EPY` | Keybind: `kK` | Hook: `A1`

---

## v2.1.30 (npm)

**Function signature:**
```javascript
function FD6(A){let q=t(17),{param:K,addMargin:Y,isTranscriptMode:z,hideInTranscript:w}=A,{thinking:H}=K,...
  if($)return null;  // ← Patch changes to if(!1)
  if(!D){...}        // ← Patch changes to if(!1)
}
```

**Gate function (IMY):**
```javascript
case"thinking":{if(!j&&!V)return null;  // ← Custom-peach patch changes to if(!1)
```

**Key identifiers:**
- Component: `FD6` | React: `A31` | Box: `h` | Text: `f` | ThinkingContent: `DJ`
- Gate: `IMY` | Keybind: `pq`

---

## v2.1.19 (npm)

**Function signature:**
```javascript
function oG1(A){let K=a(17),{param:q,addMargin:Y,isTranscriptMode:z,verbose:w,hideInTranscript:H}=A,{thinking:J}=q,...
  if(!J&&!_)return null;
  if(O)return null;  // ← Patch changes to if(!1)
  let G=z||w;
  if(!G){...}        // ← Patch changes to if(!1)
}
```

**Key identifiers:**
- Component: `oG1` | React: `VqA` | Box: `I` | Text: `f` | ThinkingContent: `qO`

---

## v2.1.4–v2.1.12 (legacy)

**Function signature:**
```javascript
function WkA({param:{thinking:A},addMargin:Q=!1,isTranscriptMode:B,verbose:G,hideInTranscript:Z=!1}){
  if(!A)return null;
  if(Z)return null;     // ← Patch changes to if(!1)
  if(!(B||G))return...; // ← Patch changes to if(!1)
}
```

**Key identifiers:**
- Component: `WkA` | React: `z9A` | Box: `j` | Text: `$` | Wrapper: `$D`

---

## Pattern Detection

Run the detector script:

```bash
node detect-identifiers.js
```

Or search manually:

```bash
# v2.1.x pattern
grep -o 'function [A-Za-z0-9_]*({param:{thinking:A},addMargin:[^}]*hideInTranscript' cli.js

# Find by distinctive strings
grep '"∴ Thinking"' cli.js
grep 'hideInTranscript' cli.js
```

---

## Version History

| Date | Version | Notes |
|------|---------|-------|
| 2026-11-29 | **v2.1.332** | Rotated identifiers (`yUr`/`Rt`/`Ir`/`zd`/`Uc`/`QQn`, case guard `!N&&!b`, content node `K=`) plus a new summary-fold bypass (`H8o`) in all variants; custom-peach is one combined renderer patch because the glyph moved to a shared row component. Verified by pty capture (standard and custom-peach) and `--restore` round trip |
| 2026-11-05 | v2.1.318 | Identifier rotation of v2.1.302 (`iFn`/`gt`/`dr`/`Cl`/`Bl`/`Won`, case guard `!F&&!C`, content node `H=`). Same bytecode-aware patch set; verified by pty capture and `--restore` round trip |
| 2026-10-16 | v2.1.302 | Pure identifier rotation of v2.1.289 (`edn`/`ut`/`Ds`/`ci`/`Va`/`$1t`, case guard `!W&&!M`). Same bytecode-aware patch set; verified by pty capture and `--restore` round trip |
| 2026-10-04 | v2.1.289 | **Two-renderer pipeline**: `Ss` (ordinary thinking, gated by `!U&&!R`) and new `Za` (narration summaries, ungated). Setting gate renamed `Smi`→`pCn`, settings accessor `Bn`→`lt`, glyph `OQo`→`nEt`. Standard/Custom apply 2 patches (the old `if(!fco)` hardening is dropped since empty blocks would render as empty boxes); Custom Peach adds a round peach (`#ffc27a`) border + paddingX around the `oa` prose renderer and the 🍑 label (4 total). Patchers now detect the native installer at `~/.local/share/claude/versions/`. **Binary ships JSC bytecode**: source edits are inert until the `@bytecode` pragma is blanked and the module-graph bytecode pointers are zeroed (sidecar JSON backup, `--restore` reverts). Mods (v2.1.287+) have no thinking render site, so the byte patch remains the only way to restyle |
| 2026-07-08 | v2.1.204 | **Architectural rewrite**: new `Smi`/`WGl`/`GGl` request-side pipeline, `Rer` renderer, JSX-runtime (`Ste.jsx`), case-level guard replaces gate function, single-copy `__BUN` bundle, `hideInTranscript` removed. Standard/Custom apply 3 patches; Custom Peach adds a real single-line peach (`#ffc27a`) border box + 🍑 emoji label + forced multi-line (5 total). Uses hex color (not named "red") because some terminal themes remap named ANSI colors. `Kf` is a syntax-highlighter wrapper — content color inside is dominated by the highlighter, so the visual budget goes on the outer Box border |
| 2026-04-28 | v2.1.121 | New identifiers (K96/c$H/dW5), pure rotation, gate fix, peach styling, force `thinking.display="summarized"` |
| 2026-04-24 | v2.1.119 | New identifiers (_86/j$H/ZJ5), pure rotation, gate fix, peach styling, force `thinking.display="summarized"` |
| 2026-04-20 | v2.1.116 | New identifiers (Vi_/L5H/RH5), pure rotation, gate fix, peach styling, force `thinking.display="summarized"` (6th patch) so API returns text instead of empty signature-only blocks |
| 2026-04-17 | v2.1.113 | **BREAKING: binary format (Bun SEA)**. New identifiers (Yl_/g1H/ni1), byte-patch + codesign |
| 2026-04-16 | v2.1.112 | New identifiers (cg8/R96/wKY), pure rotation, gate fix |
| 2026-04-14 | v2.1.109 | New identifiers (oF8/i36/m7Y), 17-slot cache, gate fix |
| 2026-04-13 | v2.1.107 | New identifiers (qU8/V96/d9Y), gate fix |
| 2026-04-12 | v2.1.104 | New identifiers (Ng8/O96/eOY), gate fix |
| 2026-04-02 | v2.1.90 | New identifiers (AI8/bK6/Udz), gate fix |
| 2026-03-14 | v2.1.76 | New identifiers (_N1/lY6/oTY), gate fix |
| 2026-03-12 | v2.1.74 | New identifiers (kv1/NY6/TGY), gate fix |
| 2026-03-04 | v2.1.69 | New identifiers (LN1/Ww6/TcY), gate fix |
| 2026-02-27 | v2.1.63 | New identifiers (qN1/$z6/ZgY), restructured component, gate fix |
| 2026-02-16 | v2.1.44 | New identifiers (dW6/O91/fyY), gate fix |
| 2026-02-07 | v2.1.37 | New identifiers (Mj6/y31/iGY), gate fix |
| 2026-02-05 | v2.1.32 | New identifiers (Cj6/L31/EPY), gate fix |
| 2026-02-03 | v2.1.30 | IMY gate fix, theme colors |
| 2026-01-26 | v2.1.19 | npm install support |
| 2026-01-17 | v2.1.12 | Multi-installation support |
| 2025-12-xx | v2.0.75 | Last v2.0.x release |
| 2024-12-14 | v2.0.11 | Initial release |

---

**Maintained by:** [@biostochastics](https://github.com/biostochastics)
