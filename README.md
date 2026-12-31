# Potápěčská škola SEAL Plzeň – web

Statická jednostránková prezentace potápěčské školy a servisu SEAL Plzeň (Ilja Michal, trenér IDDA).
Žádný build, žádné závislosti: čisté HTML + CSS v jednom souboru.

## Struktura

```
index.html          celý web (HTML, CSS i vložené SVG logo)
img/
  logo-seal.svg     logo SEAL jako samostatný soubor (v index.html je vložené přímo)
  favicon.svg       ikona stránky (přilba z loga)
  owd.webp          obrázek kurzu IDDA Open Water Diver
  aowd.webp         obrázek kurzu IDDA Advanced Open Water Diver
  nitrox.webp       obrázek kurzu IDDA Nitrox Diver
  idda.webp         logo IDDA / RSTC Europe
  apeks.png         logo Apeks
CLAUDE.md           pokyny pro úpravy pomocí Claude Code
```

## Náhled lokálně

Stačí otevřít `index.html` v prohlížeči, nebo:

```
python3 -m http.server 8080
```

a otevřít http://localhost:8080.

## Nasazení

Nahrát obsah složky (`index.html` + `img/`) na libovolný statický hosting. Příklady:

- nginx: zkopírovat do `/var/www/seal` a nasměrovat `root` na tuto složku
- Docker: `docker run -d -p 8080:80 -v "$PWD":/usr/share/nginx/html:ro nginx:alpine`
- GitHub Pages / Cloudflare Pages: publikovat kořen repozitáře

Písmo Alegreya Sans se načítá z Google Fonts; bez připojení se použije záložní systémové písmo.

## Zbývá doplnit

- [ ] ceny kurzů (v `index.html` jsou místo nich otazníky, hledat `<span>?</span>` a `<b>?</b>`)
- [ ] potvrdit seznam „Další kurzy“ – nechat jen ty, které Ilja opravdu učí
- [ ] případně nahradit `img/logo-seal.svg` a vložené logo originálem (současné je překreslené z novoročního přání)
- [ ] doména a hosting

## Zdroje údajů

- kontakt, adresa, IČO: záznam SEAL na Firmy.cz
- popisy kurzů: 4dive.cz
- údaje trenéra (DiMaS N° 25435, certifikace): IDDA

## Práva k obrázkům

Loga a obrázky kurzů IDDA a logo Apeks patří jejich vlastníkům a jsou použity
v rámci partnerství (trenér IDDA, servis Apeks). Mimo tento web je dál nešiřte.
