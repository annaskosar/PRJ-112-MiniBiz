---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-12-14T21:57:08.224720+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "7e4ec901-43a7-4d2e-ba94-03e06d60ae1a"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "sthdf"

# Názov zápisu – dopĺňa používateľ
title: "D4 – Design"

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

# D4 – Design

## 1. Čo zákazník dostane

| Časť | Popis |
|---|---|
| **Automat MiniBiz** | 4 pozície na tovar, mincovník, displej a 4 tlačidlá; 40 × 33 × 45 cm |
| **Predajný denník** | pracovné listy na zapisovanie nákupov, predajov a zisku |
| **Návod pre rodiča a dieťa** | ako hrať v oboch režimoch a ako bezpečne dopĺňať automat |

## 2. Podnikateľský cyklus dieťaťa

```mermaid
flowchart LR
    A["Nakúpim tovar"] --> B["Rozhodnem o cene<br/>1 € / 0,50 €"]
    B --> C["Doplním automat"]
    C --> D["Predávam"]
    D --> E["Vyberiem tržbu"]
    E --> F["Zapíšem do denníka"]
    F --> G["Spočítam zisk"]
    G --> A
```

## 3. Návrh predajného denníka

| Dátum | Tovar | Nákupná cena | Predajná cena | Predané ks | Tržba | Zisk |
|---|---|---|---|---|---|---|
| *príklad:* 2. 12. | sušienka | 0,30 € | 0,50 € | 4 | 2,00 € | 0,80 € |

**Zisk = Tržba − (Nákupná cena × Predané ks)**

## 4. Ako funguje nákup

```mermaid
flowchart TD
    S(["Štart"]) --> V["Výber tovaru tlačidlom 1–4"]
    V --> M["Vhodenie mince"]
    M --> K{"Kredit ≥ cena?"}
    K -- nie --> M
    K -- áno --> R["Vydanie výdavku"]
    R --> T["Výdaj tovaru"]
    T --> E(["Koniec"])
```

## 5. Technická stavba

```mermaid
flowchart LR
    TL["Tlačidlá 1×4"] --> AR["Arduino Mega 2560"]
    MI["Mincovník + IR snímače"] --> AR
    AR --> LCD["Displej LCD 20×4"]
    AR --> VT["Výdaj tovaru<br/>4× servo MG995"]
    AR --> VM["Výdaj mincí<br/>3× servo SG90"]
    VT --> ST["IR snímače výdaja"] --> AR
    NA["Adaptér 12 V + menič 5 V"] -.-> AR
```

| Časť | Riešenie |
|---|---|
| Riadenie | Arduino Mega 2560 |
| Výber tovaru | klávesnica 1×4 |
| Platba | 3D tlačený mincovník triedi mince podľa veľkosti, IR snímače ich počítajú |
| Výdaj tovaru | 4 servá otáčajú pružiny, snímač overí, že tovar vypadol |
| Výdavok | 3 malé servá vysunú mince zo zásobníkov |
| Displej | LCD 20×4 zobrazuje cenu a kredit |
| Napájanie | adaptér 12 V, menič na 5 V, LED osvetlenie |
| Bezpečnosť | elektronika za zadnou stenou, prístup má len dospelý |

**Navigation:** [⬆️ Up](../index.md) · [🏠 Home](../index.md)
