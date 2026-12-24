# bs-quest-mod-maker (Beat Saber Quest mod maker)

*In English: [README.md](README.md)*

Claude plugin tapasztalati jegyzetekkel **a Beat Saber játék Questes moddjaihoz** (C++, ModsBeforeFriday `.qmod`, játékverzió 1.40.x) írásához, portolásához és hibakereséséhez.

> **BS = Beat Saber.** Ez a plugin a *Beat Saber* játék modolásáról szól. Nem a Quest headset saját rendszerszoftverének modolásáról.

## Mi van benne

Egy skill, a `beat-saber-quest-mod-maker`:
- hogyan épül fel egy Quest mod repó és melyik fájl mire való,
- indulás a [váz repóból](https://github.com/fecikes/BS-Quest-mod-skeleton) (először hello-world, aztán funkciók fázisonként),
- a GitHub Actions workflow (nem kell helyi NDK build) és a buktatói,
- mod publikálása (tiszta repó, release, mods.bsquest.xyz),
- il2cpp / cordl / hook buktatók, BSML UI jegyzetek, az 1.40.8-on ellenőrzött játék-API tények,
- hibakeresés a headseten.

## Átláthatóság

- **Csak szöveg.** A pluginban nincs szkript, hook vagy MCP szerver. Telepítés előtt olvasd el a `skills/beat-saber-quest-mod-maker/SKILL.md` fájlt, mert az a teljes plugin.
- **MI-segítséggel készült.** A jegyzetek Claude-dal készültek valódi mod projektekből, a modokat CI-ben építettük és Questen teszteltük.
- **Nem hivatalos.** Tapasztalati jegyzetek. A tények megnevezik, melyik játékverzión ellenőriztük őket, a nem megerősített dolgok UNVERIFIED jelölést kaptak. Ha a játék frissült, ellenőrizd újra a tényeket.

## Mit futtat

Maga a plugin semmit nem futtat, nem küld el és nem tölt le: sima szöveg. A skill jegyzetei viszont azt mondják Claude-nak, hogy ha egy modon dolgozol vele, olyan eszközöket használjon, amik már megvannak neked: `git`, a GitHub CLI (`gh`) a CI eredmények olvasásához, GitHub Actions a buildhez, és a te ModsBeforeFriday / ADB logjaid. Claude szokásos engedélykérései érvényesek. Nincs benne hitelesítő adat, és a skillben megnevezett dokumentációs, sablon- és listaoldalakon kívül más link sincs.

## Adatvédelem

A plugin nem gyűjt, nem tárol és nem küld el semmilyen adatot. Sima szöveg, és magától semmit nem futtat. A Claude-dal folytatott beszélgetéseidet az Anthropic saját feltételei és adatvédelmi szabályzata kezeli, nem ez a plugin.

## Nem hivatalos

Nem hivatalos közösségi projekt. A Beat Saber, a Meta Quest és a többi említett név a saját tulajdonosaik védjegye. A plugin nem áll kapcsolatban a Beat Games-szel, a Metával vagy az Anthropickal, és nem is támogatják.

## Telepítés

```
/plugin marketplace add fecikes/BS-Quest-mod-maker
/plugin install bs-quest-mod-maker@bs-quest-mod-maker
```

## Köszönet és kapcsolódó projektek

Ez a plugin a Quest modding közösség munkájára épül. Nézd meg az ő munkájukat is:

- [Lauriethefish/quest-mod-template](https://github.com/Lauriethefish/quest-mod-template): a közösség általános mod sablonja (a BSMG wiki Quest modolós bevezetője is ezt használja). Lauriethefish írta a [ModsBeforeFriday](https://github.com/Lauriethefish/ModsBeforeFriday)-t is, azt a telepítőt, amelyre ezek a modok készülnek.
- [Metalit/quest-mod-template](https://github.com/Metalit/quest-mod-template): újabb sablon 1.44.3+ játékverziókhoz, a korábbira építve.

A skill alternatív kiindulópontként hivatkozik rájuk. Hogy melyik fordul le az 1.40.8-as játékverzióra, azt itt nem ellenőriztük (a skillben UNVERIFIED jelöléssel szerepel).

## Licenc

MIT, lásd [LICENSE](LICENSE).
