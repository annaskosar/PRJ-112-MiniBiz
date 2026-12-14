---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-14T21:57:08.219385+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "496d68b8-3663-4dba-b6c7-25a3ea520806"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "Decisions"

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

# Decisions

Kľúčové rozhodnutia o riešení MiniBiz.

| | Rozhodnutie | Dôvod |
|---|---|---|
| **DEC1** | Konštrukcia: drevo, sololit, plexisklo | jednoduché a lacné |
| **DEC2** | Riadenie: RobotDyn Mega 2560 | dosť pinov, lacnejší ako originál |
| **DEC3** | Výdaj tovaru: kontinuálne servá MG995 | špirála sa točí bez zarážky |
| **DEC4** | Výdaj mincí: servá SG90 | na vysunutie mince stačí výkyv |
| **DEC5** | Mincovník: 3D tlač | triedenie podľa priemeru cez 4 otvory |
| **DEC6** | Snímanie: 10× IR snímač FC-51 | 4 pod produktmi, 3 na vhodené a 3 na vydané mince |
| **DEC7** | Napájanie: adaptér 12 V / 3 A + step-down na 5 V | oddelené vetvy pre Arduino, LED a 5 V periférie |
| **DEC8** | Evidencia mimo automatu | ceny a tržbu vedie dieťa na papieri. Dieťa sa naučí viac, keď počíta samo, a produkt ostáva lacnejší, lebo netreba drahší displej ani úpravu softvéru. |

**Podstránky:** [Principles](./01.Principles/index.md) · [Rules](./02.Rules/index.md) · [SWOT](./03.SWOT/index.md) · [Risks](./04.Risks/index.md) · [Measures](./05.Measures/index.md)

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../../index.md)
