# Lab figure studio — instructions for coding agents (Codex, Claude Code, …)

This repo is a single-page, layer-based editor for scientific schematic figures (`index.html`, no build step).
People open it in a browser (GitHub Pages) and edit every element as its own layer.

Your usual job here: **turn a figure request into a figure file** under `figures/`, which the user then opens
in the editor with **열기 (Open)** and edits by hand. Do not edit `index.html` unless asked to change the editor itself.

## Workflow

1. Write `figures/<short-name>.json` following the schema below. Validate that it is valid JSON.
2. Tell the user to open the page, click **열기**, and pick the file. Everything stays editable.
3. To revise a figure, edit that JSON file in place (keep layer `id`s stable if they exist).

## File format

```json
{ "w": 1200, "h": 540, "bg": "#ffffff", "layers": [ ...back to front... ] }
```

`"theme"`: `"paper"` (saturated colours of the Nature 2026 paper) or `"pastel"` (softer set, same roles). Set it, and use **only** that theme's colours below, so every figure in one paper matches; the editor's 색 조합 menu converts a figure between themes.

| role | `paper` | `pastel` |
|---|---|---|
| AGO N | `#e8364e` | `#f2a7b5` |
| PAZ | `#f4a174` | `#f9c89b` |
| L1 linker | `#f2b630` | `#f6df8f` |
| MID | `#ec5ca8` | `#c3b1e1` |
| PIWI | `#f39af0` | `#a7cfe8` |
| L2 linker | `#9b7fe0` | `#d8bfa6` |
| HSP90 protomer I / II | `#2f86dc` / `#86def5` | `#88c9bf` / `#cbe9e2` |
| p23 | `#45d14f` | `#b8dca0` |
| guide | `#aee9cc` | `#e8888c` |
| passenger / target | `#4766c9` | `#6f8fc4` |
| HSP70 | `#f0a21e` | `#dba65c` |
| ribosome | `#bdbdbd` | `#d6d0ca` |
| outline, text, arrows | `#1f1f1f` | `#3b3a3c` |
| label tints (N, PAZ, L1, MID, PIWI) | `#fbd0d6` `#fde0cf` `#fbe8b8` `#fbd3e7` `#fbe3f6` | `#fbe3e8` `#fdeedd` `#fcf3d2` `#ece5f6` `#e3f0f8` |

Canvas units are px, origin top-left, y down. Layers (all optional fields have sensible defaults).
Any layer may carry `"grp": "G1"` (any short id): layers with the same `grp` are one group in the editor — selected and moved together. Keep group members next to each other in the list.

| type | fields | notes |
|---|---|---|
| `icon` | `key`, `x`, `y`, `w`, `h`, `fill`, `rot`, `lump`, `ink`, `shade`, `lw`, `name` | `x,y` = top-left. Keep the icon's aspect ratio (table below). `fill` recolours it. `lump` 0–150 sets how wavy the outline is (default 0 for `amc_*`, 30 for the rest; 0 = smooth). `ink` = outline: default `"#1f1f1f"` (clean, consistent black contour), or `"auto"` (thin darker shade of the fill). `lw` 0.2–3 (default 1) = outline weight. `shade` (default `true`) = subtle internal colour transition, lighter in the centre. |
| `text` | `text`, `x`, `y`, `size`, `color`, `weight` (400/700), `align` (`start`/`middle`/`end`), `italic`, `box`, `name` | `y` = top of the text. `x` = left edge for `start`, **centre** for `middle`, right edge for `end`. `\n` breaks lines. `box: "#hex"` draws a rounded pill label behind the text (use for protein / gene names). A 1-letter pill `"P"` with `box: "#ffffff"`, size 12–14, is a phosphorylation badge. Italicise gene names. |
| `rect`, `ellipse` | `x`, `y`, `w`, `h`, `fill`, `stroke`, `sw`, `rx`, `dash`, `op`, `name` | panels, compartments, cell outlines. `"none"` disables fill/stroke. |
| `arrow` | `x1`, `y1`, `x2`, `y2`, `color`, `sw`, `head`, `tail`, `curve`, `dash`, `name` | `head`/`tail`: `arrow`, `bar` (inhibition ⊣), `dot`, `ring` (white ring for callout leader lines), `none`. `curve` = signed bow in px (0 = straight). |
| `parts` | `x`, `y`, `w`, `h`, `name`, `parts:[…]` | Custom object drawn in the library style, for anything no icon covers. See below. |
| `image` | `href` (`data:image/png;base64,…`), `x`, `y`, `w`, `h` | e.g. a ChimeraX render. |

`parts` items live in a 100×100 box (y down, ~4 unit margin), back to front:

- `{"name","shape":"poly","points":[[x,y],…],"color","organic":true|false}` — closed outline, 5–24 points; corners are rounded automatically. `organic:true` adds gentle protein-surface lumps (biomolecules, cells, organelles); `false` keeps it clean (hardware, glass, symbols).
- `{"name","shape":"ellipse","cx","cy","rx","ry","rot","color","organic"}`
- `{"name","shape":"line","points":[[x,y],…],"width","color"}` — open smooth stroke (strands, stalks, legs).

Split domains / subunits into separate parts so they can be moved independently (the editor's
**부분별 레이어로 나누기** splits a parts layer into one layer per part).

## Style (match it — the lab's target is the Lee / Roh lab paper, *Nature* 655, 1339 (2026), Fig. 5a and Fig. 1a,d)

Overall look: a publication-quality molecular mechanism schematic, as in a professionally illustrated journal figure —
flat 2D vector-like cartoon, smooth organic irregular protein silhouettes, clean consistent black outlines, vivid flat colours
(cyan, sky blue, magenta, pink, green, orange, yellow), domains as clearly distinguishable regions, RNA as smooth intertwined strands,
binding sites as simple precise geometric features, high contrast, white background, consistent proportions and line weight.
Avoid photorealism, childish or cute cartoons, random clusters of spheres, gloss, excessive gradients, textures, sketchy lines and embellishment.

The editor draws every icon and every `parts` shape with the clean black contour and a subtle internal colour transition
automatically, so you only choose shapes and colours.

- **Prefer the `amc_*` icons**: smooth, slightly asymmetric domain blobs (not perfect ellipses).
- **Domain colours**: AGO N `#e8364e`, PAZ `#f4a174`, L1 linker `#f2b630`, MID `#ec5ca8`, PIWI `#f39af0`, L2 `#9b7fe0`;
  HSP90 protomer I `#2f86dc`, protomer II `#86def5`; p23 `#45d14f`; guide RNA `#aee9cc`, passenger RNA `#4766c9`; HSP70 `#f0a21e`; ribosome `#bdbdbd`.
  Other proteins: pick clear saturated hues of similar lightness.
- **Text and arrows**: black `#1f1f1f`, Arial/Helvetica; arrows `sw` 2–2.5, small heads; curved arrows for release / ejection.
- **Domain callouts**: small rounded label (`box` = pale tint of the domain colour, e.g. `#fde0cf`, `#fbd3e7`, `#fbd0d6`, `#fbe8b8`),
  joined to the domain by a thin black `arrow` with `head: "ring"`.
- **Processes**: states left to right, a short caption centred under each state, a label above or below each arrow.
  Use `amc_wiggle` beside domains that are flexible.
- **Experimental workflows**: light grey rounded panels (`rect`, fill `#ececec`, `rx` 16), with icons stacked top to bottom and joined by short black arrows.
- **Layout**: 40 px outer margin; nothing outside the canvas; labels never overlap icons or each other.
- Give every layer a short descriptive `name` — it shows in the layer panel.
- Be scientifically accurate; when unsure, keep depictions generic rather than inventing details.
- Write visible text in the language the user asked in.

## Icon keys

| key | aspect w:h | name | what it is | default fill |
|---|---|---|---|---|
| `pago_apo` | 100:90 | Long-A pAgo (apo) | long-A prokaryotic Argonaute, classic bilobed layout: PAZ (orange) on top, N (red) upper right, MID (magenta) lower left, PIWI (fill) along the bottom, L1/L2 linkers; empty MID and PAZ pockets; channel opens to the right | `#f39af0` |
| `pago_guide` | 100:90 | Long-A pAgo + 가이드 | binary complex: guide (mint) from the MID pocket (5′, P badge) through the channel to the PAZ pocket (3′) | `#f39af0` |
| `pago_ternary` | 100:90 | Long-A pAgo + 가이드·타겟 | ternary complex: guide–target (blue) duplex in the channel, guide 5′ in MID (P badge, g1 unpaired), guide 3′ released from PAZ, target leaving to the right. No scissors: add them only for a pAgo with a verified DEDX tetrad | `#f39af0` |
| `amc_risc` | 100:100 | 성숙 RISC | mature RISC: closed AGO as four smooth domain blobs (N, PIWI = fill, MID, PAZ) holding a mint guide strand | `#f39af0` |
| `amc_ago_open` | 100:100 | AGO 도메인 (분리된 열린형) | open AGO in the maturation complex: separate N, PAZ, PIWI (fill), MID blobs joined by a yellow L1 linker | `#f39af0` |
| `amc_hsp90` | 80:100 | HSP90 이량체 (X자 교차) | closed HSP90 dimer: two long protomers crossing in an X, I (fill) top-right→bottom-left behind, II light cyan top-left→bottom-right in front | `#2f86dc` |
| `amc_domainmap` | 200:24 | AGO 도메인 지도 | linear domain organisation (Fig. 1l): black backbone with N, L1, PAZ, L2, MID, PIWI boxes; add labels and residue numbers as text | `#f39af0` |
| `amc_hsp90_free` | 100:60 | HSP90 (열린형) | free open HSP90 dimer, two boomerang protomers | `#2f86dc` |
| `amc_p23` | 100:100 | p23 | green globule with a long C-terminal tail | `#45d14f` |
| `amc_hsp70` | 100:70 | HSP70 | one smooth orange ellipse | `#f0a21e` |
| `amc_ribosome` | 100:100 | 리보솜 | large-subunit dome on a smaller small subunit | `#bdbdbd` |
| `amc_unfolded` | 100:100 | 번역된 AGO | thin pink tangled scribble (unfolded chain) | `#ec8fe6` |
| `amc_complex` | 100:100 | AMC (간단) | compact AMC: pale pink AGO lobe, blue and cyan HSP90 lobes, green p23 dot | `#fbe3f6` |
| `amc_duplex` | 200:60 | RNA 이중가닥 (꼬인) | two twisted ribbons: passenger blue (fill), guide mint | `#4766c9` |
| `amc_ladder` | 200:50 | RNA 이중가닥 (사다리) | mint guide bar with 2-nt overhang, blue passenger bar, black rungs | `#4766c9` |
| `amc_ssrna` | 100:60 | 단일가닥 RNA | wavy single strand (e.g. ejected passenger) | `#4766c9` |
| `amc_tube` | 100:100 | 튜브 (선) | line-art tube with blue and white beads | `#4f8fe0` |
| `amc_column` | 40:100 | SEC 컬럼 | white column with red caps | `#d9455a` |
| `amc_plasmid` | 100:100 | 플라스미드 (선) | grey ring with coloured insert | `#e8364e` |
| `amc_wiggle` | 100:60 | 유연성 표시 | (( )) motion marks for a flexible domain | `#1f1f1f` |
| `ago` | 100:100 | Argonaute (도메인) | closed Argonaute, lumpy globule split into N, PAZ, MID and PIWI domains by thin white lines | `#26346e` |
| `ago_open` | 100:100 | Argonaute (열린 C형) | open, crescent / C-shaped Argonaute with exposed guide-binding cleft (opening to the upper right) | `#26346e` |
| `ago_domains` | 100:100 | Argonaute (도메인 색 구분) | Argonaute drawn as separate pastel domain lobes: N (blue), PAZ (salmon), L1 (grey), MID (green), PIWI (purple, the fill colour) | `#c39be0` |
| `receptor` | 60:100 | 막관통 수용체 (RTK) | receptor tyrosine kinase dimer spanning the membrane: ligand caps on top, extracellular domains, membrane band, intracellular kinase domains below | `#8fb3cf` |
| `hexreceptor` | 100:100 | 육각 수용체 (핵수용체 등) | hexagon-shaped receptor or binding protein, e.g. a nuclear receptor (AR); put a pill label on it | `#8fb3cf` |
| `droplets` | 100:100 | 지질 방울 | cluster of lipid droplets | `#f5b971` |
| `burst` | 100:100 | 병변·손상 (별 모양) | irregular starburst for a lesion, damage or toxic effect | `#f3a9a4` |
| `bilobed` | 100:100 | 이엽 단백질 | bilobed protein with a central channel between two lumpy lobes | `#26346e` |
| `protein` | 100:100 | 단백질 | generic globular protein with lumpy surface | `#5f86b8` |
| `hsp90` | 100:100 | Hsp90/HtpG (V형 이량체) | V-shaped chaperone dimer (Hsp90 / HtpG): two long arms joined at the bottom, open at the top | `#b4b8be` |
| `hsp70` | 100:100 | Hsp70/DnaK | Hsp70 / DnaK chaperone: large nucleotide-binding lobe with a smaller substrate-binding domain and lid | `#b4b8be` |
| `enzyme` | 100:100 | 효소 | enzyme with active-site cleft (open mouth shape) | `#e0b44c` |
| `chaperone` | 100:100 | 샤페론 고리 (GroEL류) | barrel-shaped chaperonin, two stacked rings with lid, GroEL/GroES-like | `#5f9c90` |
| `ribosome` | 100:100 | 리보솜 | ribosome with large and small subunit on mRNA | `#c9a07a` |
| `unfolded` | 100:100 | 풀린 단백질 | unfolded / misfolded polypeptide chain | `#5f86b8` |
| `cell` | 100:100 | 세포 | eukaryotic cell with nucleus | `#cdebea` |
| `bacterium` | 100:60 | 세균 | rod-shaped bacterium with flagella (e.g. E. coli) | `#a8d39a` |
| `phage` | 100:100 | 박테리오파지 | tailed bacteriophage (icosahedral head, tail, legs) | `#a99bd6` |
| `virus` | 100:100 | 바이러스 | enveloped spherical virus with spike proteins | `#eaa070` |
| `nucleus` | 100:100 | 핵 | cell nucleus with dashed (porous) envelope and nucleolus | `#dccdf0` |
| `mito` | 100:60 | 미토콘드리아 | mitochondrion with cristae | `#e8957f` |
| `membrane` | 200:60 | 세포막 (지질 이중층) | lipid bilayer membrane segment (wide, horizontal) | `#e7c35a` |
| `memprotein` | 100:100 | 막단백질 | transmembrane protein (helix bundle) in a membrane band | `#8f86c9` |
| `dna` | 200:60 | DNA 이중나선 | double-stranded DNA helix with base-pair rungs (wide, horizontal) | `#3b4a6b` |
| `rna` | 200:40 | RNA 가닥 | single-stranded RNA / guide strand with bases (wide, horizontal) | `#d9584a` |
| `plasmid` | 100:100 | 플라스미드 | circular plasmid with gene arrows | `#d9584a` |
| `antibody` | 100:100 | 항체 | Y-shaped antibody (IgG) | `#5f86b8` |
| `molecule` | 100:100 | 저분자 화합물 | small molecule / ligand, ball-and-stick | `#6b7680` |
| `sphere` | 100:100 | 구 (분자·입자) | simple round particle for ions, particles, generic molecules | `#5f86b8` |
| `tube` | 100:100 | 마이크로튜브 | microcentrifuge (Eppendorf) tube with coloured sample | `#d9584a` |
| `petri` | 100:100 | 페트리 접시 | petri dish with bacterial colonies | `#e7c35a` |
| `flask` | 100:100 | 삼각 플라스크 | Erlenmeyer flask with culture | `#8cc084` |
| `pipette` | 100:100 | 피펫 | micropipette | `#5f86b8` |
| `gel` | 80:100 | 겔 (SDS-PAGE) | electrophoresis gel with lanes and bands | `#3b4a6b` |
| `microscope` | 100:100 | 현미경 | light microscope | `#6b7680` |
| `grid` | 100:100 | Cryo-EM 그리드 | cryo-EM / cryo-ET grid with square mesh | `#c9a24e` |
| `flame` | 100:100 | 열 (스트레스) | flame symbol for heat / heat stress | `#e5603f` |
| `scissors` | 100:100 | 가위 (절단) | scissors symbol for cleavage / cutting | `#d9584a` |
| `mouse` | 100:100 | 실험쥐 | laboratory mouse | `#c9c9c9` |

## Example

- `figures/example-pago-states.json` — long-A pAgo: apo, guide-bound, guide–target.

This repo is public. Put unpublished figures in `figures/private/` (git-ignored), never in `figures/`.
