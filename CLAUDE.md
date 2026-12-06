# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projekt

Osobní prezentační web **papirnikova.cz** (Helena Papírníková). Čistě statický web bez build kroku, bez `package.json`, bez testů a linteru – co je v `public/`, to se 1:1 nasazuje.

## Hosting a nasazení

- Hostováno na **Firebase Hosting**, projekt `papirnikova-cz` (`.firebaserc`). Konfigurace v `firebase.json` (veřejný adresář `public/`, redirect `/favicon.ico` → `/assets/favicon.svg`). Přesměrování, hlavičky apod. se řeší tam, ne v HTML.
- Repozitář je na GitHubu (`papirnikova/papirnikova-cz`), deploy zajišťují GitHub Actions (`.github/workflows/`):
  - push do `main` → nasazení na produkci (kanál `live`),
  - pull request (jen z větví téhož repozitáře, ne z forků) → nasazení na dočasný preview kanál; URL preview přidá akce jako komentář do PR.
- Změny proto směřuj přes PR, ať se dají ověřit na preview před mergem.

## Lokální ladění

Pro lokální ladění spusť **Firebase Emulator** (respektuje `firebase.json`, tj. redirecty a 404 stránku stejně jako produkce – na rozdíl od obyčejného statického serveru):

```bash
firebase emulators:start --only hosting
```

Web pak běží na `http://localhost:5000`. Dokumentace: https://firebase.google.com/docs/hosting/test-preview-deploy

## Struktura a non-obvious věci

- **Žádné šablonování** – hlavička (`<head>`, fonty, CSS) i patička jsou v každé HTML stránce zkopírované ručně. Při změně společných částí (patička, odkaz na zásady ochrany osobních údajů, copyright) uprav všechny stránky v `public/*.html`. Rok v copyrightu doplňuje inline skript, statická hodnota je jen fallback.
- `public/404.html` je samostatná stránka (vlastní inline styly), nevyužívá sdílené CSS.
- **CSS:** `css/styles.css` je vendorovaný Start Bootstrap „Freelancer“ (Bootstrap 5.1.3) s upravenými barvami – needituj ho, vlastní úpravy patří do `css/style_override.css`, který se načítá po něm. Bootstrap JS se načítá z CDN (jsDelivr).
- **Kontaktní formulář** (`index.html` + `js/scripts.js`) odesílá přes službu **Web3Forms** (`api.web3forms.com`). `access_key` ve skrytém poli formuláře je veřejný klíč Web3Forms, který tam být musí – nejde o únik tajemství. Skript počítá s elementy `#contact-form` a `#result` a přidává třídy `text-green-500`/`text-red-500`, které ve stylech definované nejsou.
- Obsah webu je v češtině.

## Rozšíření možností projektu

Pokud by bylo potřeba víc, než statický hosting umí (serverová logika, zpracování dat apod.), přichází v úvahu:

- převod na **Cloudflare Workers**, které nabízí statický hosting analogický k Firebase Hosting a k tomu serverový kód,
- převod na **PHP** – k dispozici je hosting Apache + PHP 8.6.

Takovou změnu sám neprováděj: založ v repozitáři issue s popisem požadavku a označ v ní `@jakubboucek`.
