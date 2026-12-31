# CLAUDE.md

Statický web potápěčské školy SEAL Plzeň. Jeden soubor `index.html`, obrázky v `img/`.

## Pravidla

- Žádný build, framework ani JavaScript. Úpravy dělej přímo v `index.html`.
- CSS je v `<style>` blocích vždy těsně před sekcí, které se týká; společné věci jsou v `<head>`.
- Jen světlý vzhled, bez přepínání světlý/tmavý (`color-scheme:light`).
- Barvy přes proměnné v `:root`: `--navy #04225c`, `--blue #0b57b7`, `--sky #1c9ae6`, `--pale #dcf0fd`.
  Stránka směrem dolů tmavne (bílá → světle modrá → modrá → tmavě modrá).
- Písmo Alegreya Sans; nadpisy tučnou kurzívou 800.
- Minimalistický styl: žádné další sekce, tlačítka ani texty bez zadání.
- Texty česky, věcně. Nitrox vždy s velkým N. U AOWD nezmiňovat JOWD.
- Ceny nevymýšlet. Dokud je majitel nedodá, zůstává otazník.
- Údaje (kontakt, DiMaS číslo, certifikace) neměnit bez zadání; nic si nedomýšlet.
- Musí fungovat od šířky 360 px bez vodorovného posuvu.
- Logo SEAL je vložené jako SVG `<defs>` (`#helm`, `#txt`) na začátku `<body>`; kopie je v `img/logo-seal.svg`.
- Obrázky ukládej do `img/` jako WebP/PNG/SVG, šířka nejvýš 900 px.

## Kontrola po úpravě

Otevři `index.html` v prohlížeči (nebo `python3 -m http.server`) a zkontroluj šířku 390 px a 1200 px.
