---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-14T21:57:08.223797+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "705748bf-53b7-438e-86f1-27b8fcaa005d"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "D5 – Implementation"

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

# D5 – Implementation

## 1. Postup stavby automatu

```mermaid
flowchart LR
    A["Kostra"] --> B["Zásobníky<br/>s pružinami"]
    B --> C["Mincovník"]
    C --> D["Elektronika<br/>a napájanie"]
    D --> E["Program"]
    E --> F["Skúšobný nákup"]
```

| Krok | Ako sme to spravili |
|---|---|
| **Kostra** | drevené hranoly, zakryté sololitom a plexisklom, aby bolo vidieť tovar |
| **Zásobníky** | vľavo 4 pozície s pružinami, každú otáča vlastné servo |
| **Mincovník** | navrhnutý v Autodesk Inventor, vytlačený na 3D tlačiarni; plastové pásiky zlepšujú kĺzanie mincí a spomaľujú ich, aby ich snímače zachytili |
| **Elektronika** | Arduino, servá, snímače a displej – za dvojitou zadnou stenou, mimo dosahu dieťaťa |
| **Napájanie** | adaptér 12 V rozdelený na 3 vetvy: Arduino, LED osvetlenie, servá a snímače (cez menič na 5 V) |
| **Program** | Arduino C/C++ – čaká na výber tovaru, počíta kredit z mincí, vydá výdavok a potom tovar |

## 2. Ako sú v produkte zrealizované dve roly

| Režim | Realizácia |
|---|---|
| **Nakupujúci** | dieťa používa automat bežne – tlačidlo, mince, tovar |
| **Malý podnikateľ** | s dospelým otvorí automat, doplní tovar a mince, vyberie tržbu; ceny určuje tým, na ktorú pozíciu tovar dá (1 € / 0,50 €), a všetko zapíše do predajného denníka |

Na dve roly netreba meniť program – stačí automat a denník (rozhodnutie DEC8 v D1).

## 3. Sprievodné materiály

| Materiál | Forma |
|---|---|
| **Predajný denník** | tlačiteľný pracovný list A4 podľa návrhu v D4 |
| **Návod** | 1 strana A4 – ako nakupovať, ako podnikať, bezpečnostné pravidlá |

## 4. Fotodokumentácia

![Hotový automat MiniBiz](../../sdlc/04-Implementation/img/automat-minibiz.jpg)

*Hotový automat MiniBiz*

<video controls width="100%" src={require('../../sdlc/06-Deployment/video/minibiz-video.mp4').default}></video>

*Video – MiniBiz v prevádzke*

Fotodokumentácia stavby → [SDLC 04 Implementation](../../sdlc/04-Implementation/index.md)

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../index.md)
