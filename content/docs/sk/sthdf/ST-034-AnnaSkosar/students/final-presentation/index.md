---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-14T21:57:08.244198+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "66a8d151-a2ee-48de-b794-59cf573e9a9f"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "Final Presentation"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "{{DESCRIPTION}}"


# 👥 AUTHORSHIP ------------------------------------------------------

# Hlavný autor – z globálneho configu
author: "Anna Skosar"

# Zoznam autorov – generuje skript
authors:
  - "Anna Skosar"


# 🗂 CLASSIFICATION ---------------------------------------------------

# Nadradená kategória – môže doplniť používateľ
category: ""

# Typ dokumentu (guide, case, tutorial...) – používateľ (voliteľné)
type: ""

# Priorita (low/medium/high) – voliteľné
priority: ""

# Tagy – odporúča sa 2–6 tagov.
# Typy tagov:
#   - rámce: knife, 7ds, sdlc, q12
#   - účel: tutorial, guide, pattern, case-study
#   - téma: git, backup, ai, communication
#   - úroveň: beginner, intermediate, advanced
tags: []


# 🌍 LOCALIZATION -----------------------------------------------------

# Jazyk dokumentu – doplní skript podľa štruktúry
locale: "sk"


# 🕒 LIFECYCLE --------------------------------------------------------

# Dátum vytvorenia – generuje skript
created: "2026-12-14 22:57"

# Dátum poslednej úpravy – dopĺňa človek
modified: "2026-12-14 22:57"

# Stav dokumentu – default "backlog"
status: "backlog"

# Viditeľnosť – default "public"
privacy: "public"


# ⚖ INTELLECTUAL PROPERTY -------------------------------------------

# Držiteľ práv k obsahu – dopĺňa skript
rights_holder_content: "Anna Skosar"

# Systémový vlastník práv
rights_holder_system: "CAA / KNIFE / LetItGrow"

# Licencia
license: "CC-BY-NC-SA-4.0"

# Disclaimer
disclaimer: "Use at your own risk. Methods provided as-is; participation is voluntary and context-aware."

# Copyright
copyright: "© 2026 Anna Skosar"


# 🔗 ORIGIN / PROVENANCE ---------------------------------------------

# Repozitár pôvodu
origin_repo: ""

# URL pôvodného repozitára
origin_repo_url: ""

# Commit pôvodu
origin_commit: ""

# Branch pôvodu
origin_branch: ""

# Systém pôvodu (CAA/KNIFE/STHDF…)
origin_system: "CAA"

# Pôvodný autor
origin_author: "Anna Skosar"

# Importovaný zdroj
origin_imported_from: ""

# Dátum importu
origin_import_date: ""


# 🧱 RESERVED ---------------------------------------------------------

fm_reserved1: ""
fm_reserved2: ""
---

<!-- SDLC_INSTANCE_ID: ST-034-AnnaSkosar -->

# 🎬 Final Presentation

📥 **[Stiahnuť prezentáciu (PowerPoint)](./MiniBiz-Final.pptx)** – 13 snímok, cca 11:45 minúty

## 🔖 Stav projektu

Automat **MiniBiz** je postavený a funguje – prijíma mince 0,50 €, 1 € a 2 €, vydáva výdavok aj tovar zo všetkých 4 pozícií. K automatu sme dodali predajný denník a návod pre dve roly dieťaťa. Pilotný test s deťmi máme naplánovaný, výsledky sú zatiaľ predpoklad. Ošetrenie prázdnej pozície je ďalšie plánované vylepšenie.

> *Čo povedať:* „Z nápadu sme spravili produkt – automat, ktorý dieťa naučí rozdiel medzi tržbou a ziskom.“

## 🧩 Výstupy podľa SDLC / V-modelu

| # | Fáza | Čo ukážeme | Hlavná myšlienka |
|---|---|---|---|
| 1 | [Business požiadavky](../../projects/7ds/01.D1-Management/01.Goals-Expectation/index.md) | ciele G1–G4, user stories | učiť deti hospodáriť a podnikať |
| 2 | [Top Level Architecture](../../projects/7ds/04.D4-Design/index.md) | automat + denník + návod, podnikateľský cyklus | produkt nie je len automat |
| 3 | [Solution Architecture](../../projects/sdlc/03-Design/architecture-diagram.md) | bloková schéma | Arduino riadi mince, displej a výdaj |
| 4 | [Analysis](../../projects/7ds/03.D3-Analysis/index.md) | prípady použitia, konkurencia | jediný produkt so skutočnými peniazmi a oboma rolami |
| 5 | [Design](../../projects/sdlc/03-Design/index.md) | predajný denník, obrazovky displeja | Zisk = Tržba − Náklady |
| 6 | [Implementation](../../projects/sdlc/04-Implementation/index.md) | fotky stavby | kostra, 3D mincovník, elektronika |
| 7 | [Verification & Testing](../../projects/7ds/06.D6-Verification-Testing/index.md) | testy T1–T7, vyriešené problémy | mince sa zasekávali – vyriešili sme to |
| 8 | [Operation](../../projects/sdlc/08-Documentation/user-guide.md) | návod, údržba, odovzdanie | dieťa s rodičom zvládne prevádzku samo |

## 🏆 Finálny produkt

**Čo sme dodali:** funkčný automat MiniBiz, predajný denník, návod a kompletnú dokumentáciu (7Ds, SDLC, Q12, KNIFE článok).

![Hotový automat MiniBiz](../../projects/sdlc/04-Implementation/img/automat-minibiz.jpg)

*Hotový automat MiniBiz*

<video controls width="100%" src={require('../../projects/sdlc/06-Deployment/video/minibiz-video.mp4').default}></video>

*Video – MiniBiz v prevádzke*

**Repozitár:** [github.com/annaskosar/PRJ-112-MiniBiz](https://github.com/annaskosar/PRJ-112-MiniBiz)

> *Na prezentácii:* pustiť video (1:25), prípadne živé demo s automatom.

## 🧭 Porovnanie s Project Summary

| Plánovali sme | Dodali sme | Stav |
|---|---|---|
| O1 Funkčný prototyp | automat MiniBiz | ✅ |
| O2 Predajný denník | návrh denníka so vzorcom zisku | ✅ |
| O3 Cenová kalkulácia | náklady cca 116 € na kus | ⚠️ čiastočne |
| O4 Pilotný test s deťmi | scenár a predpokladané výsledky | 🔮 predpoklad |
| O5 Biznis model | B2C rodiny, B2B školy, matica Q12 | ✅ |
| *navyše* | KNIFE článok, video | ➕ |

## 📊 Plán slajdov (10)

| # | Slajd | Čas |
|---|---|---|
| 1 | Úvod – MiniBiz, tím | 0:30 |
| 2 | Problém a riešenie | 1:00 |
| 3 | Biznis požiadavky a zákazníci | 1:00 |
| 4 | Architektúra produktu a automatu | 1:00 |
| 5 | Analýza a dizajn – dve roly, predajný denník | 1:30 |
| 6 | Implementácia – fotky stavby | 1:00 |
| 7 | Video / demo | 1:30 |
| 8 | Testovanie – čo funguje, čo sme vyriešili | 1:30 |
| 9 | Plán vs. realita | 1:00 |
| 10 | Ďalšie kroky a poučenia | 1:00 |
| | **Spolu** | **11:00** |

## ❓ Príprava na otázky

- **Koľko bude stáť?** Náklady cca 116 € na kus, predajnú cenu určí cenová kalkulácia. Cieľ do 120 € nákladov.
- **Prečo nie aplikácia?** Dieťa potrebuje držať peniaze v ruke – aplikácia ukazuje len čísla.
- **Je to bezpečné?** Elektronika je za zadnou stenou, žiadne malé diely, napájanie z adaptéra.
- **Čo ak sa minie tovar?** Kontrola zásob je súčasťou hry podnikateľa; časový limit pri výdaji je ďalšie vylepšenie.
- **Ako dieťa mení ceny?** Tým, na ktorú pozíciu dá tovar – 1 € alebo 0,50 €.

## ⏱️ Časovanie
- 10–12 minút prezentácia + Q&A

## Navigácia
- [↩️ Späť](../index.md)
