---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-14T21:57:08.226018+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "25486506-4e72-4cc0-ac65-6141a329158f"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "D6 – Verification & Testing"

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

# D6 – Verification & Testing

## 1. Testy automatu

| # | Test | Očakávaný výsledok | Požiadavka | Výsledok |
|---|---|---|---|---|
| T1 | Nákup za presnú sumu (1 €, pozícia 1) | vydá tovar, žiadny výdavok | P1 | ✅ funguje |
| T2 | Nákup s výdavkom (2 €, pozícia 3) | vydá tovar a 1,50 € | P1 | ✅ funguje – vydá výdavok, potom tovar |
| T3 | Minca vhodená pred výberom tovaru | automat mincu vráti | P1 | ✅ funguje |
| T4 | Málo mincí na výdavok | vydá tovar a ponúkne ďalší nákup za zvyšný kredit | P1 | ✅ funguje – hláška na displeji |
| T5 | Prázdna pozícia | automat sa nezasekne | P3 | ⚠️ neošetrené – pružina sa točí, kým snímač nezachytí tovar (riziko R1) |
| T6 | 20 nákupov za sebou | aspoň 18 bez zaseknutia | P1 | 🔮 18 z 20 (1× nezapočítaná minca, 1× zaseknutý tovar) |
| T7 | Kontrola bezpečnosti – hrany, káble, prístup k elektronike | nič nie je v dosahu dieťaťa | P5 | 🔮 elektronika mimo dosahu; treba zabrúsiť hrany a zaistiť zadnú stenu zámkom |

![Testy a požiadavky](./img/ea-testy.png)

*Diagram z modelu v Enterprise Architect – Testy a požiadavky, ktoré overujú*

## 2. Problémy nájdené pri skúšaní a ich riešenie

| Problém | Riešenie |
|---|---|
| Mince sa zasekávali na šikmej plošine | nalepený plastový pásik – lepšie kĺzanie |
| Mince sa triedili nesprávne | otvory elipsovitého tvaru |
| Mince padali príliš rýchlo, snímače ich nezachytili | plastové pásiky spomaľujú pád |
| Tovar príliš vzadu v pružine | pružina sa točí, kým snímač nezaznamená vypadnutý tovar |
| Slabé osvetlenie tovaru | LED pásik |

**Záver:** automat prijíma a vydáva mince 0,50 €, 1 € a 2 € a vydáva tovar zo všetkých 4 pozícií.

## 3. Pilotný test s deťmi

| | 🔮 Predpoklad |
|---|---|
| **Kto** | 3 deti (6, 8 a 11 rokov) s rodičmi |
| **Nakupujúci** | všetky deti nakúpia samy; najmladšie si pletie hodnotu mincí |
| **Malý podnikateľ** | staršie deti vypočítajú zisk samy, najmladšie s pomocou rodiča |
| **Spätná väzba** | deti baví najmä vyberanie tržby; chceli by si nastaviť vlastné ceny – potvrdzuje roadmapu v D1 |

## 4. Vyhodnotenie podľa ukazovateľov (Measures v D1)

| Ukazovateľ | Cieľ | 🔮 Predpoklad | Splnené |
|---|---|---|---|
| Úspešné nákupy | aspoň 90 % | 90 % | ✅ |
| Dieťa vypočíta zisk samo | áno | 2 z 3 detí | ⚠️ čiastočne |
| Spokojnosť dieťaťa | aspoň 4 z 5 | 4,3 | ✅ |
| Záujem rodičov a škôl | 3 z 5 rodičov, 1 škola | 3 z 5 rodičov, škola zatiaľ neoslovená | ⚠️ čiastočne |

*🔮 = predpokladaný výsledok, overíme pilotným testom.*

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../index.md)
