# bs-quest-mod-maker (Beat Saber Quest mod maker)

*Magyarul: [README.hu.md](README.hu.md)*

A Claude plugin with field notes for writing, porting and debugging **mods for the game Beat Saber on Quest** (C++, ModsBeforeFriday `.qmod`, game version 1.40.x).

> **BS = Beat Saber.** This plugin is about modding the game *Beat Saber*. It is not about modding the Quest headset's own system software.

## What it contains

One skill, `beat-saber-quest-mod-maker`:
- how a Quest mod repo is put together and what each file is for,
- starting from the [skeleton repo](https://github.com/fecikes/BS-Quest-mod-skeleton) (hello-world first, then features phase by phase),
- the GitHub Actions workflow (no local NDK build needed) and its gotchas,
- publishing a mod (clean repo, release, mods.bsquest.xyz),
- il2cpp / cordl / hook gotchas, BSML UI notes, game API facts checked on 1.40.8,
- debugging on the headset.

## Transparency

- **Text only.** The plugin has no scripts, no hooks and no MCP servers. Read `skills/beat-saber-quest-mod-maker/SKILL.md` before you install it; it is the whole plugin.
- **Made with AI help.** The notes were written with Claude from real mod projects and checked by building the mods in CI and testing them on a Quest.
- **Not official.** These are experience notes. Facts name the game version they were checked on; items that were not confirmed are marked UNVERIFIED. Re-check a fact if the game has been updated.

## What it runs

The plugin itself runs nothing, sends nothing and fetches nothing: it is plain text. The skill's notes do tell Claude, when you ask it to work on a mod, to use tools you already have: `git`, the GitHub CLI (`gh`) to read CI results, GitHub Actions to build, and the ModsBeforeFriday / ADB logs you provide. Claude's normal permission prompts apply. It contains no credentials and no links other than the documentation, template and listing pages named in the skill.

## Privacy

The plugin collects, stores and sends no data. It is plain text, and nothing in it runs by itself. Your conversations with Claude are handled under Anthropic's own terms and privacy policy, not by this plugin.

## Not affiliated

Unofficial community project. Beat Saber, Meta Quest and the other names mentioned are trademarks of their respective owners. This plugin is not affiliated with, endorsed by or sponsored by Beat Games, Meta or Anthropic.

## Install

```
/plugin marketplace add fecikes/BS-Quest-mod-maker
/plugin install bs-quest-mod-maker@bs-quest-mod-maker
```

## Credits and related projects

This plugin stands on the shoulders of the Quest modding community. Go and look at their work:

- [Lauriethefish/quest-mod-template](https://github.com/Lauriethefish/quest-mod-template): the community's standard mod template (the BSMG wiki's Quest modding intro uses it). Lauriethefish also wrote [ModsBeforeFriday](https://github.com/Lauriethefish/ModsBeforeFriday), the installer these mods target.
- [Metalit/quest-mod-template](https://github.com/Metalit/quest-mod-template): a newer template for 1.44.3+ game versions, built on the earlier one.

The skill points to these as alternative starting points. Which of them builds for game version 1.40.8 has not been checked here (marked UNVERIFIED in the skill).

## License

MIT, see [LICENSE](LICENSE).
