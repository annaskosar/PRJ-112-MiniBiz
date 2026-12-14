---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-14T21:57:08.223447+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "76239c44-4b57-4452-b4da-defa682f5cfa"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "Goals & Expectations"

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

# Goals & Expectations

Biznisové ciele produktu **MiniBiz** (Goal) a výstupy, ktoré ich napĺňajú (Objective).

```mermaid
flowchart LR
  G1["«Goal»<br/>Naučiť deti hospodáriť s peniazmi"]
  G2["«Goal»<br/>Prvá skúsenosť s podnikaním"]
  G3["«Goal»<br/>Cenovo dostupný produkt pre rodiny a školy"]
  G4["«Goal»<br/>Bezpečný a odolný produkt pre deti"]
  O1["📄 «Objective»<br/>Funkčný prototyp MiniBiz"]
  O2["📄 «Objective»<br/>Predajný denník"]
  O3["📄 «Objective»<br/>Cenová kalkulácia"]
  O4["📄 «Objective»<br/>Pilotný test s deťmi"]
  O5["📄 «Objective»<br/>Biznis model"]
  O1 -.->|"«realize»"| G1
  O1 -.->|"«realize»"| G2
  O2 -.->|"«realize»"| G2
  O3 -.->|"«realize»"| G3
  O4 -.->|"«realize»"| G1
  O4 -.->|"«realize»"| G2
  O4 -.->|"«realize»"| G4
  O5 -.->|"«realize»"| G3
```

## Ciele

| | Cieľ | Popis |
|---|---|---|
| **G1** | Naučiť deti hospodáriť s peniazmi | Dieťa si cez nákup za vlastné vreckové osvojí hodnotu peňazí a zodpovedné rozhodovanie o výdavkoch. |
| **G2** | Dať deťom prvú skúsenosť s podnikaním | V režime Malý podnikateľ dieťa nakupuje tovar, dopĺňa ho, rozhoduje o cenách a počíta zisk. |
| **G3** | Cenovo dostupný produkt pre rodiny a školy | Lacnejšia alternatíva k drahým vzdelávacím pomôckam, postavená z bežne dostupných súčiastok. |
| **G4** | Bezpečný a odolný produkt pre deti | Krytá elektronika a mechanika, stabilná konštrukcia, napájanie z adaptéra. |

## Výstupy

| | Výstup | Popis | Napĺňa |
|---|---|---|---|
| **O1** | Funkčný prototyp MiniBiz | Automat so 4 produktmi, platbou mincami a výdavkom. | G1, G2 |
| **O2** | Predajný denník | Tabuľka pre dieťa: nákupná cena, predajná cena, tržba, zisk. | G2 |
| **O3** | Cenová kalkulácia | Náklady na výrobu jedného kusu a návrh predajnej ceny. | G3 |
| **O4** | Pilotný test s deťmi | Overenie oboch režimov s 2–3 deťmi a zber spätnej väzby. | G1, G2, G4 |
| **O5** | Biznis model | Komu a ako predávať: rodiny (B2C), školy a centrá (B2B). | G3 |

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
