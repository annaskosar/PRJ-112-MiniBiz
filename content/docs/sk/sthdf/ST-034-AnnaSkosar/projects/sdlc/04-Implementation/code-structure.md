---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-14T21:57:08.237206+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "69503bed-34e9-4d86-8d49-32a316397ced"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "Code Structure"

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

# Code Structure

## Funkcie programu (Arduino C/C++)

| Funkcia | Úloha |
|---|---|
| `setup()` | nastaví piny, servá, prerušenia a displej |
| `loop()` | výber tovaru → príjem mincí → výdavok → výdaj tovaru → poďakovanie |
| `drop()` | vysunie jednu mincu (0,50 €, 1 € alebo 2 €) |
| `drop50()`, `drop100()`, `drop200()` | prerušenia – odpočítajú vydanú mincu z výdavku |
| `food()` | točí pružinou, kým snímač nezachytí vypadnutý tovar |

## Piny

| Časť | Piny |
|---|---|
| Tlačidlá pozícií 1–4 | 22, 23, 24, 25 |
| Snímače výdaja tovaru 1–4 | 30, 31, 32, 33 |
| Servá výdaja tovaru 1–4 (MG995) | 3, 4, 5, 6 |
| Snímače prijatých mincí 0,50 € / 1 € / 2 € | 40, 42, 41 |
| Snímače vydaných mincí 0,50 € / 1 € / 2 € | 19, 18, 2 |
| Servá výdaja mincí 0,50 € / 1 € / 2 € (SG90) | 9, 8, 10 |
| Displej LCD (I2C, adresa 0x27) | SDA 20, SCL 21 |

**Navigation:** [⬆️ Up](./index.md) · [🏠 Home](../index.md)
