---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-14T21:57:08.225626+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "28352ae6-b1e5-41b2-a5ed-9d6966bfa0ff"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "Stakeholder Analysis"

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

# Stakeholder Analysis

```mermaid
flowchart LR
    D["Dieťa (6–12 r.)"]
    R["Rodič"]
    S["Škola / učiteľ"]
    C["Voľnočasové centrum"]
    M(["MiniBiz"])
    T["Tím MiniBiz"]
    DS["Dodávatelia súčiastok"]

    DS -- súčiastky --> T
    T -- produkt --> M
    R -- peniaze --> T
    S -- peniaze --> T
    C -- peniaze --> T
    M -- hra a učenie --> D
    D -- spätná väzba --> T
    R -- vreckové --> D
```

| Stakeholder | Rola | Čo od MiniBiz očakáva | Vplyv | Záujem |
|---|---|---|---|---|
| **Dieťa (6–12 rokov)** | používateľ – Nakupujúci a Malý podnikateľ | zábavu, jednoduché ovládanie, vlastné zárobky | nízky | vysoký |
| **Rodič** | kupujúci (B2C) | bezpečnosť, rozumnú cenu, výchovný prínos | vysoký | vysoký |
| **Škola, učiteľ** | kupujúci (B2B) | pomôcku do vyučovania, odolnosť, viac detí naraz | vysoký | stredný |
| **Voľnočasové centrum** | kupujúci (B2B) | atrakciu a aktivitu pre deti | stredný | stredný |
| **Tím MiniBiz** | výrobca a predajca | predajný a udržateľný produkt | vysoký | vysoký |
| **Dodávatelia súčiastok** | dodávateľ | odbyt súčiastok | nízky | nízky |
| **Konkurencia** | vzdelávacie hračky a aplikácie | – (ovplyvňuje cenu a záujem) | stredný | nízky |

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
