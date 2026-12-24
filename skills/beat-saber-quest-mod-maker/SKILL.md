---
name: beat-saber-quest-mod-maker
description: "Use when writing, porting or debugging Beat Saber Quest (1.40.x, ModsBeforeFriday) C++ mods: il2cpp hooks, BSML UI, CI builds via GitHub Actions, headset testing workflow."
---

# Beat Saber Quest mod maker (1.40.x, ModsBeforeFriday)

General field notes for writing, porting and debugging C++ mods for Beat Saber on Quest, installed as `.qmod` through ModsBeforeFriday (MBF). These are experience notes, not official documentation: API facts were checked against game version **1.40.8** and the cordl headers named next to them. A note counts as confirmed only if a green CI build AND a test on a real headset backed it; anything else is marked UNVERIFIED. When the game or the headers are newer, re-check a fact before relying on it. Each note says what to do and why. For project documentation (what changed, where, why) use the `project-docs` skill if it is available.

## How a mod repo is put together (what each file is for)
- `CMakeLists.txt`: the project name here becomes the shared library name; it must match `qpm.json`.
- `qpm.json`: the mod's package definition: `id`, version, dependencies, `overrideSoName` (`lib<id>.so`) and `qmodOutput`. `qpm.shared.json` is the resolved/locked dependency list; keep both in sync.
- `mod.template.json`: the metadata that becomes `mod.json` inside the `.qmod` (id, name, author, version, cover image, description). A syntax error here (for example a double comma) fails CI with "Deserializing package failed".
- `.github/workflows/build-ndk.yml`: the CI that builds the `.qmod` (there is no local NDK build). It holds `module_id` and `qmod_name`.
- `src/main.cpp` (and other `src/`, `include/`): the mod itself: hooks, UI, config. The logger context name (PaperLogger) lives here too.
- `.vscode/` (`MOD_ID`), `README`, `LICENSE`: tooling, docs and the legal side.
- Version bumps go in `mod.template.json`, `qpm.json` and `qpm.shared.json` together. Validate the JSON with python afterwards.

## Starting a new mod: the skeleton repo
- Never start from an empty folder. Start from the skeleton repo: a minimal, working hello-world mod with the CI already set up: https://github.com/fecikes/BS-Quest-mod-skeleton (a GitHub template repo for the "Use this template" button, set up for game version 1.40.8; its README has the rename table). Its CI build passes (the `.qmod` artifact is produced); UNVERIFIED: that the hello line shows up in the log on a headset, so confirm that on the first install. If the skeleton does not fit the target game version, ask the user which working mod repo to copy instead.
- Copy it into a new repo and rename it everywhere (see "Renaming a mod" below).
- Community templates exist too, made by well-known members of the Quest modding community, and they are a fine start (credit where it is due):
  - `Lauriethefish/quest-mod-template`: the one the BSMG wiki's Quest modding intro uses, generated with `qpm templatr --git https://github.com/Lauriethefish/quest-mod-template.git <destination>`. Lauriethefish is also the author of ModsBeforeFriday, the installer these mods target.
  - `Metalit/quest-mod-template`: a newer template, described as a 1.44.3+ template, built on Lauriethefish's earlier work.
  - UNVERIFIED: which of them builds cleanly for 1.40.8 today. A skeleton that is known to build for the target game version is the safer start; check a community template's dependency versions (`beatsaber-hook`, `bs-cordl`) against the game version before relying on it.
- The first build is a "hello world" phase: the mod only logs one line. Install it, confirm the line shows up in the log, and only then add features phase by phase. Why: it proves the toolchain, the CI and the install path before any real code can hide the problem.
- Real open-source mods are good to read for patterns (link only, do not copy their code without checking the license): `bsq-ports/BetterSongSearchQuest` (lists, settings UI), `vcmikuu/TrickSaber-Lite` (pause-menu UI, reportedly a button), the Red-bar mod (HUD colour/text), and other mods by RainzDev and vcmikuu.
- Look up real member and method names in the cordl headers (`bs-cordl`, `include/GlobalNamespace/zzzz__*_def.hpp`). Never guess member names: a wrong name is a compile error at best and a crash at worst.

### Renaming a mod
Change: CMakeLists project, `qpm.json` / `qpm.shared.json` (id + `overrideSoName` + `qmodOutput`), the workflow's `module_id` / `qmod_name`, `.vscode` `MOD_ID`, the PaperLogger name, `mod.template.json`. Miss one and the build or the mod breaks.

## Workflow that works
1. Write code, push to a branch the workflow triggers on, read the CI result, fix, repeat. Why: no local NDK build is needed, and the CI result is the single source of truth.
2. Download the artifact from Actions, install it through MBF, test on the headset, and report with screenshots or an MBF ADB log.
3. Only merge to `main` after it works on the headset, so `main` always holds a tested version.
4. Experimental / diagnostic builds (timing logs and the like) go in a SEPARATE repo, never into the main mod repo's history, which stays clean for publishing.

## CI details
- The workflow triggers only on pushes to `main`/`master`/`dev` and `feat/*`, `fix/*` style branches, tags, and `workflow_dispatch`. A branch named `feature/x` or `feature-x` silently does not build. Use `feat/<name>`. Check the triggers before naming a branch: some repos use `branches: "*"`, which skips names containing `/`.
- The workflow has `paths-ignore` for `**.yml` and `**.json`, with exceptions for `build-ndk.yml`, `qpm.json`, `qpm.shared.json` and `mod.template.json`. A push that only touches other yml/json files (or only docs) may not trigger a build. Use `workflow_dispatch` (`gh workflow run <workflow id> -R <repo> --ref <branch>`) if nothing started.
- Read failures with `gh run view <id> --log-failed`. Transient qpackages download failures: just rerun.

## Publishing a mod
- Go public via a NEW repo with one clean commit. Why: old history can hold session links, personal names and keys. Add LICENSE and credits; only publish forks whose upstream has a license. Check the code for anything personal, traceable or secret before it goes public.
- With `permissions: contents: write` and `draft: false` in the workflow, a GitHub Release (tag on `main`) gets the `.qmod` attached automatically.
- To list a mod on mods.bsquest.xyz use https://mods.bsquest.xyz/generator/ (it opens a PR to `QuestPackageManager/bsqmods`). Set AI Usage honestly (`fully-vibed` when an AI wrote the code). Check `dependencies`: an empty `[]` is not auto-filled, copy them from the qmod's `mod.json`. Links 404 while the repo is private. Maintainer acceptance: UNVERIFIED.

## C++ / cordl gotchas
- Unity references: use `UnityW<T> x = obj->get_rectTransform();` NOT `auto*` (compile error: incompatible with `UnityW`). Check `if (x)` for destroyed objects.
- cordl getters are not const: take structs such as `BeatmapKey` BY VALUE, not `const BeatmapKey&`.
- Pass struct args by reference with `ByRef<T>(lvalue)`.
- Wrap all UI/record logic in hooks with try/catch (`std::exception` and `...`). Why: an exception inside a hook would otherwise crash the whole game.
- Hooks: `MAKE_HOOK_MATCH(Name, &Class::Method, ret, Class* self, ...)` + `INSTALL_HOOK(PaperLogger, Name)`.

## Game API facts (checked on 1.40.8)
- High score data: `PlayerData::TryGetPlayerLevelStatsData(ByRef<BeatmapKey>)` -> `PlayerLevelStatsData` (`get_highScore`, `get_maxRank`). It stores NO miss / bad cut counts. The stored score is the modified score (No Fail etc. lower accuracy). Rank enum E=0..SSS=7.
- Max score of the running map: `ScoreModel::ComputeMaxMultipliedScoreForBeatmap(IReadonlyBeatmapData*)`, data from `GameSongController->_beatmapCallbacksController->_beatmapData`. Accuracy = score / max.
- Singletons are found with `UnityEngine::Resources::FindObjectsOfTypeAll<T*>()` (used for `PlayerDataModel`, `GameSongController`, `PauseMenuManager`); check size and null before using `[0]`.
- Running level key: `PauseMenuManager->_initData` (beatmapKey, showLevelBar) exists from level start (find via `Resources::FindObjectsOfTypeAll<PauseMenuManager*>`).
- Pause menu text: hook `PauseMenuManager::ShowMenu`, child of `_levelBar`.
- Live HUD: `ScoreUIController::Start` (`_scoreText`), `ScoreController::Start/OnDestroy/DespawnScoringElement`.
- `NoteData.ScoringType` (checked in bs-cordl 4008.0.0 headers): Ignore -1, NoScore 0, Normal 1, ArcHead 2, ArcTail 3, ChainHead 4, ChainLink 5, ArcHeadArcTail 6, ChainHeadArcTail 7, ChainLinkArcHead 8. Value 6 is a NORMAL note; do not skip it.
- Chain links advance the game's combo multiplier. Never re-simulate the multiplier for graphs or percentages: use the game's own `ScoringElement` values (`cutScore * multiplier` over `maxPossibleCutScore * maxMultiplier`). Re-simulating without links gave a graph above 100% (reproduced natively; headset test of the fix UNVERIFIED).
- Counting notes: skip bombs (colorType -1) and chain links (scoringType 5 and 8); count `BadCutScoringElement` / `MissScoringElement` via `il2cpp_utils::try_cast`. Read the element in the hook BEFORE calling the original `DespawnScoringElement` (the original returns it to the pool and clears it). Flush pending elements at `ScoreController::OnDestroy`.
- Level finished (solo): hook `SoloFreePlayFlowCoordinator::ProcessLevelCompletionResultsAfterLevelDidFinish(self, LevelCompletionResults*, IReadonlyBeatmapData*, BeatmapKey, BeatmapLevel*, GameplayModifiers*, bool practice)`. Read the previous best BEFORE calling the original (it updates the game's save). Cleared = `levelEndStateType.value__ == 1`.
- Own persistent data: key=value config in `/sdcard/ModData/com.beatgames.beatsaber/Configs/<Mod>.cfg`, data files under `/sdcard/ModData/com.beatgames.beatsaber/Data/<Mod>/`. Validate stored records against the game's own value (a record is valid only if `record.score == game highScore`) to avoid showing stale numbers.

## BSML / UI
- Settings menu: `BSML::Register::RegisterSettingsMenu(name, callback, false)`, `BSML::Lite::CreateScrollableSettingsContainer`, `CreateToggle`, `CreateSliderSetting`.
- BUG LEARNED: the scroll container's VerticalLayoutGroup has `childControlHeight = false`, so a child's height is its own RectTransform height. `BSML::Lite::CreateText` leaves it at 0, so section headers overlap the next row. Fix: `rect->set_sizeDelta({0, 7})` (a LayoutElement alone does not help).
- In-game labels: create `BSML::Lite::CreateText` as a child of an existing HUD element (level bar, `_scoreText`) and anchor/pivot relative to it with offset sliders. The exact HUD layout is not known without seeing it, so make offsets configurable and let the user tune by screenshot. Keep the shipped defaults equal to what the user tuned.
- LESSON: a label parented under `ImmediateRankUIPanel::_relativeScoreText` (hook `ImmediateRankUIPanel::RefreshUI`) showed up in the wrong place (far from the rating, off to the side) in the real HUD; the cause was never found (possibly the panel is re-laid-out or the parent moves). Prefer parents that were verified in screenshots (the pause `LevelBar` and `_scoreText` worked).

## Performance notes
- A ~2 s freeze at the first song selection after launch is the game's own first `DidActivate` + first render (it also happens with the mod off). Do not blame the mod or add pre-warming without evidence; measure with timing logs in a separate diagnostics repo.

## Debugging on the headset
- MBF "ADB log": Start Logging, keep the headset plugged in, play, click again to download the log. Paper2 log files only exist if the logger context is registered for file output. For the first hello-world phase the log file in the Quest's `ModData` log folder can also be read from the PC.
- Ask for screenshots of the exact UI instead of guessing the layout.

## Only when working inside Claude's sandbox
These limits came from one environment and may not apply elsewhere:
- The sandbox proxy blocks downloading Actions artifact blobs, so the user downloads the `.qmod` themselves.
- `gh` GraphQL is unavailable: use REST (`gh api`).
- Remote branch deletion via `git push` gave 403; force-push needs an explicit `--force-with-lease=main:<sha>`.
- A tag push gave 403: the user creates the GitHub Release (tag on `main`).

## Things not done / UNVERIFIED
- BeatSaver voting (`POST /api/vote` with a Quest auth token) was dropped; unknown whether BeatSaver accepts Quest tokens.
- Porting mods to game version 1.45.x and a BeatmapScanner port were postponed (each mod needs its hooks re-checked against the new headers).
