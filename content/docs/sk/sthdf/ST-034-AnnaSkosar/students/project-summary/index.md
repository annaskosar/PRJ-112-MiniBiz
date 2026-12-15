---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-14T21:57:08.243455+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "1e348491-67dc-4fae-bc7c-c03c2ee7683c"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "Project Summary"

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

# Project Summary

## 🔖 Identifikácia

### 1️⃣ Názov projektu

**Názov projektu:** PRJ_112_MiniBiz_ST034_ST060

**MiniBiz – prvý obchod v detskej izbe**

**Stručný popis:**
MiniBiz je predajný automat, ktorý sa mení na vzdelávaciu pomôcku pre deti. Dieťa si pri ňom vyskúša dve roly – ako zákazník míňa vlastné vreckové a ako malý podnikateľ nakupuje tovar, určuje ceny, predáva a počíta zisk. Produkt je určený pre rodiny, školy a voľnočasové centrá a učí finančnú gramotnosť hrou, so skutočnými mincami a skutočným tovarom.

### 2️⃣ Členovia tímu

| ST ID | Meno | Rola v tíme | Kompetencie |
|---|---|---|---|
| ST034 | Anna Skosar | systémové modelovanie a biznis | biznis analýza, Enterprise Architect, prípady použitia, návrhové rozhodnutia, SWOT, AI nástroje |
| ST060 | Adam Jurčišin | technická analýza a dokumentácia | Arduino, elektronika, konštrukcia, KNIFE dokumentácia |

### 3️⃣ Motivácia tímu

**Prečo sme si vybrali tento projekt:**
Projekt spája techniku, ktorú vieme postaviť, s biznisom, ktorý dáva technike zmysel. Nechceli sme len zostrojiť ďalší automat – chceli sme nájsť, komu a prečo by mohol pomôcť. Odpoveď sme našli v deťoch: technika, ktorá je pre dospelých obyčajná, je pre dieťa fascinujúca – a to sa dá využiť na učenie.

**Osobný a profesný zmysel:**
Pre Annu je projekt príležitosťou vyskúšať si biznis analýzu na reálnom produkte – od cieľov a stakeholderov po biznis model a systémové modely. Pre Adama je to možnosť uplatniť skúsenosti s Arduinom a elektronikou na produkte, ktorý má jasného zákazníka.

**Prečo je projekt dôležitý:**
Finančná gramotnosť je na Slovensku povinnou súčasťou vzdelávania, no deti ju spoznávajú najmä teoreticky. Podľa OECD PISA 2022 dosahujú lepšie výsledky žiaci, ktorí sa o peniazoch rozprávajú s rodičmi – MiniBiz prináša práve takúto spoločnú skúsenosť dieťaťa a rodiča.

**Aký problém rieši:**
Deti dnes vidia najmä platby kartou a mobilom – peniaze strácajú hmatateľnosť. Dieťa nevie, koľko veci stoja, ako sa peniaze zarábajú, ani aký je rozdiel medzi tržbou a ziskom.

![Problém](../../projects/7ds/04.D4-Design/img/koncept-problem.jpg)

*Náčrt – dieťa nevie, ako s peniazmi hospodáriť*

### 4️⃣ Cieľ a pridaná hodnota projektu

**Finálny cieľ:**
Funkčný produkt MiniBiz – automat, predajný denník a návod –, ktorý dieťa naučí hospodáriť s peniazmi a dá mu prvú skúsenosť s podnikaním, spolu s overeným biznis modelom pre rodiny (B2C) a školy (B2B).

**Pridaná hodnota:**
Na rozdiel od aplikácií, kníh či hracích peňazí spája MiniBiz **skutočné peniaze, skutočný tovar a obe roly** – zákazníka aj predajcu. Dieťa sa neučí čítaním, ale vlastnou skúsenosťou.

**Ako spoznáme, že projekt je úspešný:**

- aspoň 90 % nákupov prebehne bez zaseknutia,
- dieťa samo správne vypočíta zisk v predajnom denníku,
- spokojnosť detí aspoň 4 z 5,
- náklady na výrobu najviac 120 € na kus,
- záujem prejavia aspoň 3 z 5 oslovených rodičov a 1 škola.

### 5️⃣ Popis riešenia

MiniBiz tvoria tri časti:

| Časť | Čo rieši |
|---|---|
| **Automat MiniBiz** | 4 pozície na tovar (1–2 za 1 €, 3–4 za 0,50 €), mincovník na 0,50 €, 1 € a 2 € s výdavkom, displej s cenou a kreditom |
| **Predajný denník** | pracovný list, do ktorého dieťa zapisuje nákupy, predaje, tržbu a zisk |
| **Návod** | ako hrať v oboch režimoch a ako bezpečne dopĺňať automat |

![Dve roly dieťaťa](../../projects/7ds/04.D4-Design/img/koncept-dve-roly.jpg)

*Náčrt – dve roly dieťaťa pri automate MiniBiz*

**Technológie:** Arduino Mega 2560 (C/C++), servá MG995 a SG90, IR snímače FC-51, LCD 20×4, mincovník z 3D tlače (Autodesk Inventor), konštrukcia z dreva, sololitu a plexiskla, napájanie 12 V.

**Nástroje:** Enterprise Architect (modely), GitHub + Docusaurus (dokumentácia a web), KNIFE (zdieľanie poznatkov).

### 6️⃣ Projektový plán

**Odhadovaný čas na prácu:** 3–4 hodiny týždenne na člena tímu

**Predpokladaný stav v čase prezentácie:** funkčný prototyp + kompletná dokumentácia

**Hlavné míľniky:**

- ✅ **Príprava** – koncept MiniBiz, ciele, stakeholderi, rozhodnutia
- ✅ **Implementácia** – stavba automatu, predajný denník, návod
- ✅ **Testovanie** – testy automatu, scenár pilotného testu s deťmi
- ⬜ **Prezentácia** – pitch a finálna prezentácia

### 📅 Míľniky a výstupy

| # | Míľnik | Termín |
|---|---|---|
| 1 | Funkčný prototyp MiniBiz | 1. 11. – 15. 11. 2026 |
| 2 | Predajný denník | 16. 11. – 22. 11. 2026 |
| 3 | Cenová kalkulácia | 23. 11. – 29. 11. 2026 |
| 4 | Pilotný test s deťmi | 30. 11. – 7. 12. 2026 |
| 5 | Biznis model (B2C, B2B) | 8. 12. – 14. 12. 2026 |

**Do januára dodáme:**

- ✅ prototyp
- ⬜ prezentáciu
- ✅ dokumentáciu

### 7️⃣ Zákazník a hodnoty

| Zákazník | Čo mu MiniBiz prinesie |
|---|---|
| **Dieťa (6–12 rokov)** | zábavu, vlastné zárobky, pochopenie hodnoty peňazí |
| **Rodič (B2C)** | jednoduchý a bezpečný spôsob, ako dieťa učiť o peniazoch doma |
| **Škola, učiteľ (B2B)** | praktickú pomôcku na hodiny finančnej gramotnosti |
| **Voľnočasové centrum (B2B)** | atrakciu a dlhodobú aktivitu pre deti |

### 8️⃣ Očakávané výstupy

**Dokumentácia:**

- web projektu v Docusauruse – 7Ds, SDLC, Q12
- KNIFE článok [Ako naučiť deti hodnotu peňazí cez hru na obchod](../knowledge-contribution/index.md)
- [návod pre rodiča a dieťa](../../projects/sdlc/08-Documentation/user-guide.md)
- modely v Enterprise Architect

**Artefakty:**

- funkčný automat MiniBiz
- predajný denník
- program pre Arduino
- [fotodokumentácia](../../projects/sdlc/04-Implementation/index.md) a [video](../../projects/sdlc/06-Deployment/demo-links.md)
- pitch a finálna prezentácia

## 📚 Kontext

- **KNIFE:** náš článok *Ako naučiť deti hodnotu peňazí cez hru na obchod*; technický KNIFE o konštrukcii automatu
- **Literatúra a zdroje:** [Národný štandard finančnej gramotnosti (MŠVVaŠ SR)](https://www.minedu.sk/financna-gramotnost/), [OECD PISA 2022 – Financial Literacy](https://www.oecd.org/en/topics/sub-issues/student-financial-literacy.html), [Junior Achievement Slovensko](https://www.jaslovensko.sk/), [ECB – finančná gramotnosť](https://www.ecb.europa.eu/ecb-and-you/financial_literacy_europe/html/index.sk.html)
- **Inšpirácie:** detská hra na obchod, školské obchodíky

## 🧭 Riziká a závislosti

**Riziká projektu:**

| Riziko | Opatrenie |
|---|---|
| Deti stratia záujem po pár dňoch | striedať tovar, pridávať výzvy |
| Rodičia nebudú ochotní zaplatiť cenu | cenová kalkulácia, lacné súčiastky, ponuka pre školy |
| Prázdna pozícia zasekne automat | dieťa ako podnikateľ kontroluje zásoby; neskôr časový limit |
| Bezpečnosť pre deti | krytá elektronika, žiadne malé diely, napájanie z adaptéra |
| Málo mincí na výdavok | dieťa dopĺňa mince do zásobníka |

**Na čom projekt závisí:**

- spoľahlivosť mincovníka a snímačov,
- ochota rodín a škôl zapojiť sa do pilotného testu,
- dostupnosť a cena súčiastok,
- spolupráca rodiča pri dopĺňaní a vyúčtovaní.

## 9️⃣ Reflexia a ďalšie kroky

**Čo očakávame, že sa naučíme:**

- ako z technického riešenia urobiť produkt s jasným zákazníkom a hodnotou,
- systémové myslenie – ako súvisia ciele, stakeholderi, rozhodnutia a riziká,
- prácu s Gitom, Docusaurusom, Enterprise Architectom a KNIFE,
- tímovú spoluprácu a zdieľanie poznatkov.

**Ako by sa projekt mohol rozvíjať ďalej:**

- displej s cenami, ktoré si nastaví samo dieťa,
- aplikácia pre rodiča – prehľad výdavkov a zárobkov dieťaťa,
- bezhotovostná „detská karta“ ako ďalší krok po minciach,
- stavebnica – dieťa si automat zloží samo,
- ponuka pre školy ako súčasť hodín finančnej gramotnosti.

## Navigácia
- [↩️ Späť](../index.md)
