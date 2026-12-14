---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-14T21:57:08.226496+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "a12f3507-763d-4250-a8bc-290a3ecd238a"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "D3 – Analysis"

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

# D3 – Analysis

## Prípady použitia – dve roly dieťaťa

```mermaid
flowchart LR
    N["🧒 Nakupujúci"]
    P["🧑‍💼 Malý podnikateľ"]
    subgraph MB["MiniBiz"]
        U1(["Vybrať tovar"])
        U2(["Vhodiť mince"])
        U3(["Prevziať tovar a výdavok"])
        U4(["Nakúpiť a doplniť tovar"])
        U5(["Rozhodnúť o cene – pozícia 1 € / 0,50 €"])
        U6(["Vybrať tržbu"])
        U7(["Zapísať do denníka a spočítať zisk"])
    end
    N --- U1
    N --- U2
    N --- U3
    P --- U4
    P --- U5
    P --- U6
    P --- U7
```

| Rola | Čo robí s MiniBiz |
|---|---|
| **Nakupujúci** | vyberie tovar tlačidlom 1–4, vhodí mince (0,50 €, 1 €, 2 €), dostane tovar a výdavok |
| **Malý podnikateľ** | nakúpi tovar, rozhodne, čo dá na pozície za 1 € a čo za 0,50 €, doplní automat, vyberie tržbu, zapíše ju do predajného denníka a spočíta zisk |

## Požiadavky na produkt

| # | Požiadavka | Typ |
|---|---|---|
| P1 | Automat predá tovar za mince 0,50 €, 1 € a 2 € a vydá výdavok | funkčná |
| P2 | Dieťa automat ovláda samo, bez pomoci dospelého | použiteľnosť |
| P3 | Tovar a mince sa dajú jednoducho doplniť | funkčná |
| P4 | Ku každému automatu patrí predajný denník | biznisová |
| P5 | Žiadne ostré hrany, malé diely ani odkrytá elektronika | bezpečnosť |
| P6 | Náklady najviac 120 € na kus | biznisová |

## Analýza trhu a konkurencie

| Alternatíva | Výhoda | Nevýhoda oproti MiniBiz |
|---|---|---|
| Detská pokladňa / hra na obchod | lacná | hracie peniaze, nič sa naozaj nepredá |
| Aplikácie na vreckové | prehľad pre rodiča | len čísla na obrazovke, dieťa nedrží peniaze v ruke |
| Spoločenské hry o peniazoch | zábava v rodine | len hra, nie skutočný nákup a predaj |
| Klasická pokladnička | učí sporiť | neučí míňať, predávať ani počítať zisk |

**Záver:** MiniBiz ako jediný spája skutočné peniaze, skutočný tovar a obe roly – zákazníka aj predajcu.

## Obsah

| Stránka | Obsah |
|---|---|
| [Resources](./01.Resources/index.md) | ľudia, čas, financie a nástroje |

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../index.md)
