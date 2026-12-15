---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-14T21:57:08.244910+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "2898dd7a-016a-485e-939a-befc4942bebc"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "Pitch Presentation"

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

# 🎤 Pitch Presentation

📥 **[Stiahnuť prezentáciu (PowerPoint)](./MiniBiz-Pitch.pptx)** – 6 snímok, cca 6,5 minúty

## 1. Problém

Deti dnes vidia, ako rodičia platia kartou, mobilom alebo hodinkami. Peniaze sa pre ne stali neviditeľnými – nevidia, ako ubúdajú, ani odkiaľ sa berú. Nevedia, koľko veci stoja, a nechápu rozdiel medzi tržbou a ziskom. Finančná gramotnosť je na Slovensku povinná, no v škole sa učí najmä teoreticky.

![Problém](../../projects/7ds/04.D4-Design/img/koncept-problem.jpg)

*Dieťa nevie, ako s peniazmi hospodáriť*

> *Čo povedať:* „Kto z vás vie, koľko stojí rožok? A vie to aj vaše 8-ročné dieťa, keď všetko platíte mobilom?“

## 2. Riešenie

**MiniBiz** – predajný automat, pri ktorom si dieťa vyskúša skutočný obchod:

- **režim Nakupujúci** – míňa vlastné vreckové a rozhoduje sa, čo si kúpi,
- **režim Malý podnikateľ** – nakúpi tovar, určí cenu (pozícia za 1 € alebo 0,50 €), predáva a do predajného denníka zapíše tržbu a zisk.

Automat prijíma mince 0,50 €, 1 € a 2 € a vydá výdavok. K nemu patrí predajný denník a návod.

![Riešenie](../../projects/7ds/04.D4-Design/img/koncept-dve-roly.jpg)

*Dve roly dieťaťa pri automate MiniBiz*

> *Demo:* krátke [video automatu v prevádzke](../../projects/sdlc/06-Deployment/demo-links.md) (1:25).

## 3. Hodnota

| Kto | Čo získa |
|---|---|
| **Dieťa** | zábavu, vlastné zárobky, pochopenie hodnoty peňazí |
| **Rodič** | jednoduchý spôsob, ako dieťa učiť o peniazoch doma |
| **Škola** | praktickú pomôcku na hodiny finančnej gramotnosti |

Na rozdiel od aplikácií a hracích peňazí spája MiniBiz **skutočné peniaze, skutočný tovar a obe roly**. Podľa OECD PISA 2022 majú lepšie výsledky deti, ktoré sa o peniazoch rozprávajú s rodičmi – MiniBiz takýto rozhovor prirodzene vytvára.

## 4. Biznis model

- **B2C – rodiny:** predaj automatu ako darček (Vianoce, narodeniny).
- **B2B – školy a voľnočasové centrá:** cenová ponuka spolu s pracovnými listami pre triedu.
- **Doplnkový príjem:** predajné denníky a pracovné listy.
- **Náklady:** cca 116 € na kus; predajnú cenu určí cenová kalkulácia.

## 5. Tím

| | Rola | Prečo práve my |
|---|---|---|
| **Anna Skosar (ST034)** | biznis a systémové modelovanie | biznis analýza a AI nástroje v praxi |
| **Adam Jurčišin (ST060)** | technika a dokumentácia | Arduino, elektronika, konštrukcia |

Spolu pokrývame produkt od nápadu po funkčný prototyp. Automat sme postavili sami – vieme, koľko stojí a ako funguje.

## 6. Call to action

Potrebujeme:

- **rodiny a školy** na pilotný test (2–3 deti, 1 trieda),
- **spätnú väzbu** k cene – koľko by ste za MiniBiz zaplatili?
- **kontakty na učiteľov** finančnej gramotnosti.

## 📊 Slajdy (5)

1. **Problém** – fotka platby mobilom + otázka „Koľko stojí rožok?“
2. **Riešenie** – fotka automatu MiniBiz + dve roly
3. **Demo a hodnota** – video + tabuľka, kto čo získa
4. **Biznis model** – B2C / B2B, náklady 116 €
5. **Tím a výzva** – Anna a Adam + čo potrebujeme

## 🛠️ Štruktúra pitchu
1. **Problém** – aký problém riešime?
2. **Riešenie** – čo sme vyvinuli?
3. **Trh / Kontext** – pre koho to je, aký má dopad?
4. **Tím** – kto sme, aké máme roly?
5. **Výzva** – čo potrebujeme (čas, ľudí, investíciu)?

## ⏱️ Časovanie
- **5–7 minút prezentácia** – cca 1 minúta na slajd + 1,5 minúty video
- **2–3 minúty Q&A**

## 🧭 Tipy
- Menej textu, viac vizualizácií
- Jedna hlavná myšlienka na slide

## Navigácia
- [↩️ Späť](../index.md)
