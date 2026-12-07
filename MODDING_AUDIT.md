# MODDING_AUDIT.md — Full Install Audit (from filelist.txt)

Source: `filelist.txt` (59,935 lines, 58,679 files) — full Brave New World / AoH2 install.
Our repo (`TEST`) currently covers only `game/generals/` (TNO port, flattened to root).
This audit maps every value-editable file so the Moe Order submod can go beyond generals.

## 0. Totals

| Type | Count | Moddable? |
|------|-------|-----------|
| Images (.png/.jpg) | 32,118 | Yes — replace files |
| Extensionless (civ/leader/map data) | 24,633 | Mostly no (binary, needs editor) |
| Audio (.ogg/.wav) | 1,258 | Yes — replace files |
| Text/JSON/INI/properties | 488 | **Yes — change values directly** |
| Fonts (.fnt/.ttf/.otf) | 107 | Yes — replace |
| Binary (.dll/.jar/.bin/.pak/.pma/.db) | ~60 | No |

Top-level: `game/` 28,957 · `map/` 16,066 · `gfx/` 6,866 · `events/` 1,252 · `icons/` 1,034 · `sounds/` 918 · `music/` 79.

## 1. Tier 1 — Direct value edits (txt/json/ini/properties, 488 files)

### 1a. Generals (our current work — 322 files under `game/generals/tfr/`)
- `game/generals/tfr/index.txt` — tag→country→count map (our repo's `index.txt`).
- `game/generals/tfr/[TAG]/generals.txt` + `names.txt` — per-tag rosters (our repo, flattened). **Already converting.**
- `game/generals/civ_map.txt` — civ↔general mapping. **Check next:** may control which roster loads per civ.
- `game/generals/traits.txt` — trait definitions (names, descriptions, effects). **Can rebalance trait values / add anime traits.**
- `game/generals/trait_tree.json` — trait tree structure (prerequisites, tiers). **Can restructure.**
- `game/generals/trait_icons/index.txt` + `portraits.txt` — trait icon/portrait mapping. **Can add anime trait icons.**

### 1b. Leaders (political leaders — SKIP: already animefied, names linked to images)
- `game/leaders/` (2,297 extensionless files, numeric IDs) — leader data (likely binary; needs editor).
- `game/leadersIMG/` (1,473 `.png`) — leader portraits. **Already animefied; do NOT rename** (game pulls image from name — renaming breaks loading).
- `game/languages/leaders/Bundle.properties` — leader names. **Do NOT change** (same reason).

### 1c. Politics / TNO systems (JSON/properties — change values)
- `game/tno/politics.json`, `game/tno/advisors.json`, `game/tno/national_modifiers.json`, `game/tno/national_custom.properties` — TNO politics, advisors, national modifiers. **Can add anime advisors, rename policies, tweak modifiers.**
- `gfx/politics/advisors.json`, `gfx/politics/laws.json`, `gfx/politics/personnel_tfr.json`, `gfx/politics/startup_policies_tfr.json` — politics UI data. **Can add anime laws/advisors.**
- `gfx/decisions/decisions.json` — decisions. **Can rename/revalue decisions to anime-flavored.**
- `gfx/diplomacy/diplomacy.json` — diplomacy values.
- `gfx/focus_trees.json` + `gfx/focustree/icons/focus_trees.json` — focus trees. **Can rename focuses.**
- `gfx/topbar/topbar.json`, `gfx/shared/tno_components.json`, `gfx/shared/tno_layout.json` — UI layout/values.
- `gfx/mainmenu_config/loading.json`, `gfx/mainmenu_config/menu.json` — main menu text/values.
- `gfx/gacha/gacha.txt`, `gfx/battleplan/index.txt` — gacha/battleplan values.
- `gfx/nuclear/nuclear_sounds.txt`, `sounds/sounds_alert/index.txt`, `sounds/sounds_alert/unit_sound_assignments.txt`, `sounds/event_sounds/config.txt` — sound assignments (map SFX to units/events).

### 1d. Game rules (JSON — change values)
- `game/Ages.json`, `game/Governments.json`, `game/GovernmentsPC.json` — ages, governments. **Can rebalance.** (`game/Diseases.json` — deactivated, skip. `game/alliance_names/` — random alliance names only, skip.)
- `game/Governments.json` (288 entries) vs `game/GovernmentsPC.json` (276) — government definitions (taxation, research, upkeep, admin, move/recruit costs, defense bonus, AI type, RGB color). **Can rename to anime governments + tweak values/colors; edit both files to stay in sync.**
- `game/flags_editor/divisions.json`, `game/flags_editor/overlays.json` — flag editor.
- `game/fonts/fonts.txt` — font config.
- `map/Age_of_Civilizations.json`, `map/TeL/config.json`, `map/TeL/updatePB/config.json`, `map/TeL/updatePB/wonders.json` — map/wonders config.
- `map/TeL/cities/cities*.json`, `map/TeL/cities/mountains.json`, `map/cities/*` — city/mountain values.
- `map/TeL/scenarios/*_INFO.json`, `map/TeL/scenarios/theneworder/startup_advisors.json` — scenario setup (starting advisors, metadata).
- `event_templates/news/components.json`, `event_templates/normal/components.json` — event templates.
- `config.ini` (root) — engine config.

### 1e. Localization (properties — change all text)
- `game/languages/Bundle*.properties` (40+ languages) + `game/languages/civilizations/Bundle*.properties` (40+) + `game/languages/advisors/`, `alert_quotes/`, `alliances/`, `anarchy/`, `chiefs/`, `decisions/`, `economic_type/`, `focustree/`, `leaders/`, `loading/`, `policies/` — **every UI string, country name, leader name, decision/focus text**. **Can anime-fy all text here.**
- `game/languages/battleplan_overrides.txt` — battleplan text overrides.

## 2. Tier 2 — Image replacements (32,118 files — replace files, no value edits)

- `game/generals/tfr/*/*.jpg` (2,195) — general portraits. **Done for Batch 1 (36).**
- `game/leadersIMG/*.png` (1,473) — leader portraits. **Next priority.**
- `game/flags/*.png` (7,968) + `game/flagsH/*.png` (7,809) — flags. **Can anime-fy flags (optional).**
- `game/civilizations_editor/*` (672: `_FD`, `_FL.png`, `_FLH.png`, `_NM` per civ) — editor previews.
- `gfx/politics/*.png` (2,999) — politics icons/portraits (advisors, laws, factions). **Anime icons possible.**
- `gfx/decisions/*.png` (1,490) — decision icons. **Anime icons possible.**
- `gfx/gacha/*.png` (1,208) — gacha art. **Anime gacha art possible.**
- `gfx/achievements/` (297), `gfx/diplomacy/` (231), `gfx/battleplan/` (197), `gfx/focustree/` (103), `gfx/topbar/` (63), `gfx/designer/` (50), `gfx/recruit/` (45), `gfx/construction/` (39), `gfx/alliance/` (33), `gfx/shared/` (25), `gfx/nuclear/` (17), `gfx/menu/` (13), `gfx/divisions/` (11), `gfx/loading/` (11), `gfx/economy/` (10), `gfx/spirits/` (8), `gfx/popups/` (7) — UI art.
- `events/*.png` (626 + 626 `.png.ogg` voice pairs) — event pictures. **Anime event art + voices possible.**
- `icons/` (1,034), `crowns/` (460), `H/`/`XH/`/`XXH/`/`XXXH/` (crown variants, ~2,800), `buttons/`, `bg/`, `main_menu/`, `loading/`, `dialog/`, `bot/`, `bottom/`, `picker/`, `flags/`, `graph/`, `difficulty/`, `editor/`, `new_game/`, `terrain/`, `lines/`, `sr/` — UI chrome.
- `map/TeL/` (15,931, mostly `.png` map tiles + binary) — map art (needs map editor for geometry, but tiles replaceable).
- `game/fonts/` (206 `.fnt`/`.png`), `game/service_ribbons/` (45), `game/pallets_of_civs_colors/` (970), `game/terrain_types/` (17), `game/religions/` (14), `game/lines/` (25), `game/diplomacy_colors/` (6), `game/shader/` (6 `.glsl`) — cosmetics.
- `game/tno/union*.png` (8) — union icons.

## 3. Tier 3 — Audio replacements (1,258 files)

- `music/*.ogg` (79) — background music. **Anime OPs/EDs possible.**
- `sounds/*.ogg`/`*.wav` (918) — SFX. **Anime SFX/voices possible.**
- `event_audio_cache/` (10 `.ogg`) — event audio.
- `events/*.png.ogg` (626) — event voiceovers (paired with event pictures).

## 4. Tier 4 — Binary / opaque (NOT value-editable without editor)

- `aoh2native.dll`, `Brave New World.jar` — engine code. **Do not touch.**
- `map/TeL/data/*.bin` (5: congo, look, relief, rivers, terrain) + `map/TeL/data/provinces/*.pak`/`*.pma` (12) — map geometry. **Needs map editor; not simple value edits.**
- `game/civilizations/*` (4,823 extensionless) — civ data (likely binary). **Needs civ editor.**
- `game/leaders/*` (2,297 extensionless) — leader data (likely binary). **Needs leader editor to change values; portraits (Tier 2) + names (Tier 1e) are editable now.**
- `game/civilizations_editor/*` (672) — editor data.
- `*.db` (`Thumbs.db`, 40+) — Windows cache. **Ignore.**
- `saves/games/*` (44) — save files. **Editable but not a mod.**

## 5. What our repo covers vs. full game

- Our repo = `game/generals/` flattened (229 TNO tags + SAB root). Filelist shows `game/generals/tfr/` (TFR tags) — same structure, different tag set (version difference). Our pipeline (generals.txt/names.txt + 300×400 portraits) ports directly.
- **Not yet covered but high-value for Moe Order:** `game/leadersIMG/` (1,473 portraits), `game/languages/*` (all text), `game/tno/*` + `gfx/politics/*` (advisors/laws), `events/` (1,252 pictures+voices), `music/` (79 tracks), `game/generals/traits.txt` (trait rebalance).
- **Needs editor (defer):** `game/civilizations/`, `game/leaders/` (values), `map/TeL/data/` (geometry).

## 6. Recommended Moe Order order (beyond generals)

1. **Traits** (`game/generals/traits.txt` + `trait_tree.json`) — rebalance/add anime traits.
2. **Advisors/Politics** (`game/tno/advisors.json` + `gfx/politics/advisors.json`) — anime advisors.
3. **Localization** (`game/languages/`) — anime country/decision names (NOT leaders — names linked to images).
4. **Events** (`events/` + `event_templates/`) — anime event art.
5. **Music/SFX** (`music/` + `sounds/`) — anime audio.
6. **Flags/UI** (`game/flags/`, `gfx/`) — cosmetic anime pass.
7. **Governments** (`game/Governments*.json`) — anime government names/values/colors.

## 7. Uploaded files check (9 files)

- `civ_map.txt` (1,004 mappings: 622 TNO-only, 180 TFR-only, 201 both) — `BNW civID;TNO tag;TFR tag # Country`. **Missing from repo** (repo has no `civ_map.txt`). 28 TNO tags have NO civ_map entry (AUS, BKF, BRD, BRG, CDL, CHD, DRL, FPG, GNS, GUC, ILG, IME, KAL, MST, POR, RPP, SAA, SAB, SHO, SHX, SLG, SPS, SWZ, TBA, UPO, USC, VOL, ZAR) — their rosters never load. Batch 1 tags all covered (ALB 7 civs, SCO 5, JAP 5, MAN 5). **Action: add `civ_map.txt` to repo + add 28 missing mappings.**
- `advisors.json` (5 example advisors: hog/eco/sec/for/army_chief, `pic` = `tno:idea_*.png`, `mods` = 11 values, `traits` = []). Template only. **Can add anime advisors** (anime pics + mods + traits).
- `national_custom.properties` (Game Editor export) — `type.new_economic_type` (Bandit 'Economy') + `spirit.new_national_spirit`. **Can add anime spirits/economic types** (pairs with `national_modifiers.json`).
- `national_modifiers.json` (v1, 11 stats: Pop/Econ growth, Tax/Prod income, Admin, Research, Upkeep, Attack/Defense, Move, Command power) — `spirit:new_national_spirit` + `type:new_economic_type` values. **Can add anime spirits with balanced mods.**
- `policies.json` (test: `research test` / `womp womp`) — custom policy template (`tno.add.*.button/name/desc/mod`). **Can add anime policies.**
- `politics.json` (v3, 1 civ: `italb` = Regno d'Albania, party `Partia Fashiste e Shqipërisë`, pop 78.24, mods 11 values) — per-civ parties. **Can anime-fy party names + tweak mods.** Note: keyed by BNW civ ID (`italb`), not TNO tag (`ALB`); `civ_map.txt` links them.
- `Governments.json` (288) + `GovernmentsPC.json` (276) — government definitions (see 1d). **Can rename/revalue.**
- `startup_advisors.json` (TNO scenario, 1 civ example: `1586918373363mvttfsvw_n` → `GER_Martin_Bormann_hog`, `GER_Albert_Speer_eco`, `FUK_Taras_Bulba_Borovets_sec`, `ENG_Roland_Ian_Kerr_Ritchie_for`) — starting advisors per civ (`TAG_Name_slot`). **Can replace with anime advisors** (must exist in `advisors.json`).

## 8. Batch 1 conflicts vs PORTRAIT_REPLACEMENTS.md reservations

`PORTRAIT_REPLACEMENTS.md:36` reserves **Esdeath + Erika Itsumi for GER, Anchovy for Italy, Tanya for Amur's leader**. Batch 1 conflicts:
- **Anchovy → ALB** (reserved for Italy/ITA). ALB is Italian puppet, but reservation says Italy. Needs user call: keep in ALB or move to ITA?
- **Erika Itsumi → JAP** (reserved for GER). Needs user call: keep in JAP or move to GER?
- **Tanya → MAN** (reserved for Amur/AMR leader). Needs user call: keep in MAN or move to AMR?
- **Maho → JAP** duplicates **AGS Maho** (`AGS/HWL_Maho_Nishizumi.jpg`). **Viktoriya → MAN** duplicates **AMR Viktoriya** (`AMR/AMR_Viktoriya_Serebryakov.jpg`). Controlled duplication needs lore justification or replacement.
- **Stats:** Batch 1 preserved original stats; `STAT_REBALANCE.md` scale is 1–2 inexperienced, 3 competent, 4 elite, 5 exceptional, 6–7 extraordinary. Batch 1 undervalues legends (e.g., Artoria 2/2/2/2/1, Miho 2/2/1/2/2, Scathach 3/2/3/2/3). **Recommend rebalance pass per STAT_REBALANCE scale.**
