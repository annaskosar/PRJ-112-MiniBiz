---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-14T21:57:08.245272+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "e67a173f-107b-46db-9bc9-7d2367ab3956"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "Project Outcomes"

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

# 📦 Project Outcomes

## 🔖 Stav projektu

Automat **MiniBiz** je postavený a funguje – prijíma mince 0,50 €, 1 € a 2 €, vydáva výdavok aj tovar zo všetkých 4 pozícií. K automatu patrí predajný denník a návod pre dve roly dieťaťa (Nakupujúci a Malý podnikateľ). Výsledky pilotného testu s deťmi sú zatiaľ predpoklad; ošetrenie prázdnej pozície je naplánované ako ďalšie vylepšenie.

## 🧩 Výstupy podľa SDLC / V-modelu

| # | Fáza | Čo sme dodali | Kde |
|---|---|---|---|
| 1 | Business požiadavky | biznisové ciele G1–G4, user stories, nefunkčné požiadavky | [D1 Goals](../../projects/7ds/01.D1-Management/01.Goals-Expectation/index.md) · [SDLC 01](../../projects/sdlc/01-Requirements/index.md) |
| 2 | Top Level Architecture | produkt (automat + denník + návod), podnikateľský cyklus, matica Q12 | [D4](../../projects/7ds/04.D4-Design/index.md) · [Q12](../../projects/q12/01.ProductServiceLifeCycle/index.md) |
| 3 | Solution Architecture | bloková schéma automatu, technické riešenie | [SDLC 03 Architecture](../../projects/sdlc/03-Design/architecture-diagram.md) · [D4](../../projects/7ds/04.D4-Design/index.md) |
| 4 | Analysis | prípady použitia, požiadavky P1–P6, konkurencia, uskutočniteľnosť | [D3](../../projects/7ds/03.D3-Analysis/index.md) · [SDLC 02](../../projects/sdlc/02-Analysis/index.md) |
| 5 | Design | dátový model denníka, obrazovky displeja, návrh denníka | [SDLC 03](../../projects/sdlc/03-Design/index.md) · [D4](../../projects/7ds/04.D4-Design/index.md) |
| 6 | Implementation | stavba, fotodokumentácia, štruktúra programu, piny | [D5](../../projects/7ds/05.D5-Implementation/index.md) · [SDLC 04](../../projects/sdlc/04-Implementation/index.md) |
| 7 | Verification & Testing | testy T1–T7, problémy a riešenia, pilotný test | [D6](../../projects/7ds/06.D6-Verification-Testing/index.md) · [SDLC 05](../../projects/sdlc/05-Testing/index.md) |
| 8 | Operation | postup odovzdania, údržba, návod, riešenie problémov | [SDLC 06](../../projects/sdlc/06-Deployment/index.md) · [07](../../projects/sdlc/07-Maintenance/index.md) · [08](../../projects/sdlc/08-Documentation/index.md) · [D7](../../projects/7ds/07.D7-LessonLearned/index.md) |

## 🏆 Finálny produkt

**Čo sme dodali:** funkčný automat MiniBiz, predajný denník, návod pre rodiča a dieťa a kompletnú dokumentáciu (7Ds, SDLC, Q12, KNIFE článok).

![Hotový automat MiniBiz](../../projects/sdlc/04-Implementation/img/automat-minibiz.jpg)

*Hotový automat MiniBiz*

<video controls width="100%" src={require('../../projects/sdlc/06-Deployment/video/minibiz-video.mp4').default}></video>

*Video – MiniBiz v prevádzke*

**Repozitár:** [github.com/annaskosar/PRJ-112-MiniBiz](https://github.com/annaskosar/PRJ-112-MiniBiz)

## 🧭 Porovnanie s Project Summary

| Plánovaný výstup | Dodané | Stav |
|---|---|---|
| O1 Funkčný prototyp | automat MiniBiz | ✅ |
| O2 Predajný denník | návrh denníka so vzorcom zisku | ✅ |
| O3 Cenová kalkulácia | náklady cca 116 € na kus; predajná cena sa ešte určí | ⚠️ čiastočne |
| O4 Pilotný test s deťmi | scenár a predpokladané výsledky | 🔮 predpoklad |
| O5 Biznis model | B2C rodiny, B2B školy, matica Q12 | ✅ |
| *navyše* | KNIFE článok o finančnej gramotnosti, video | ➕ |

## Navigácia
- [↩️ Späť](../index.md)
