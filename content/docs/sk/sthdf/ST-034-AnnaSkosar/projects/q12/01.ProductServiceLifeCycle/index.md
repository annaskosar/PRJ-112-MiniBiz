---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-14T21:57:08.204893+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "c8c19be7-ae78-4277-a5d9-cf14b309f260"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "01. Product/Service Life Cycle"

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

# 01. Product/Service Life Cycle

Životný cyklus produktu **MiniBiz** – od marketingu cez vývoj a predaj až po údržbu. Pre každú oblasť uvádzame procesy, systémy a technológie.

| | **Procesy** | **Systémy** | **Technológie** |
|---|---|---|---|
| **Marketing** | prieskum záujmu rodičov a škôl · ukážky v škole a centre · videá detí, ktoré podnikajú · spolupráca s učiteľmi | web MiniBiz · sociálne siete a rodičovské skupiny · e-mailové ponuky školám | Google Forms · Canva · video z mobilu |
| **Vývoj a dizajn** | návrh a modely · stavba kostry · 3D tlač mincovníka · zapojenie elektroniky · testovanie · pilotný test | GitHub repozitár · model v Enterprise Architect · KNIFE dokumentácia | Arduino Mega 2560 + C/C++ · Autodesk Inventor + 3D tlač · servá, IR snímače, LCD · drevo, sololit, plexisklo |
| **Predaj** | B2C – darček pre rodiny · B2B – cenová ponuka pre školy a centrá · odovzdanie s návodom a denníkom | objednávkový formulár · evidencia objednávok · fakturácia | online platba / prevod · tabuľka objednávok (Google Sheets) |
| **Údržba** | dopĺňanie tovaru a mincí · servis (servo, snímače) · dotlač denníkov · zber spätnej väzby | návod a riešenie problémov (D7) · servisné požiadavky e-mailom · denníky na stiahnutie | náhradné servá a snímače · 3D tlač náhradných dielov · nahratie programu cez USB |

## Vrstvy

- [01. Marketing](./01.Marketing/index.md)
- [02. Development & Design](./02.DevelopmentDesign/index.md)
- [03. Sales](./03.Sales/index.md)
- [04. Maintenance](./04.Maintenance/index.md)

## Navigácia

- [↩️ Späť](../index.md)
