---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-14T21:57:08.236835+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "af375419-9207-4edc-8403-13a89569a49f"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "04 Implementation"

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

# 04 Implementation

Stavba automatu **MiniBiz** – postup a fotodokumentácia. Podrobný opis krokov je v [7Ds → D5 Implementation](../../7ds/05.D5-Implementation/index.md).

## 1. Kostra

| | |
|---|---|
| ![Kostra z drevených hranolov](./img/kostra.jpg) | ![Vnútorná stavba – zásobníky a priestor pre mincovník](./img/vnutorna-stavba.jpg) |
| *Kostra z drevených hranolov* | *Vnútorná stavba – zásobníky a priestor pre mincovník* |

## 2. Zásobníky

![Výdajná pružina](./img/vydajna-pruzina.jpg)

*Výdajná pružina*

## 3. Mincovník

![Náčrt mincovníka](./img/nacrt-mincovnik.png)

*Náčrt – prvý návrh mincovníka: triediace otvory podľa veľkosti mince, 3 zásobníky so snímačmi na vstupe aj na výstupe*

| | |
|---|---|
| ![3D model mincovníka](./img/mincovnik-3d-model.jpg) | ![Osadený mincovník so servami](./img/mincovnik-osadeny.jpg) |
| *3D model mincovníka* | *Osadený mincovník so servami* |

| | |
|---|---|
| ![Triediace otvory a IR snímače](./img/mincovnik-snimace.jpg) | ![Šikmá plošina na výdaj mincí](./img/plosina-mince.jpg) |
| *Triediace otvory a IR snímače* | *Šikmá plošina na výdaj mincí* |

![Triedenie mince](./img/ea-triedenie-mince.png)

*Diagram z modelu v Enterprise Architect – Triedenie mince*

## 4. Elektronika

| | |
|---|---|
| ![Zadná časť – Arduino, servá a kabeláž](./img/zadna-cast.jpg) | ![Zapojenie mincovníka v skrinke](./img/mincovnik-zapojenie.jpg) |
| *Zadná časť – Arduino, servá a kabeláž* | *Zapojenie mincovníka v skrinke* |

## 5. Napájanie

![Menič, svorky a DC konektory](./img/napajanie.jpg)

*Menič, svorky a DC konektory*

![Schéma napájania](./img/schema-napajania.png)

*Bloková schéma napájania*

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../index.md)
