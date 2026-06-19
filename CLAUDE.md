# Claude Code Instruktionen für diesen Vault

## Automatische Tagesnotiz

**Beim Start jeder Sitzung:**
1. Lies das heutige Datum.
2. Prüfe ob `Tagesnotizen/YYYY-MM-DD.md` für heute bereits existiert.
3. Falls nicht: Hole alle Termine des heutigen Tages aus Google Calendar (alle Kalender: primary/zmadaric@gmail.com, iPhone, P09-2025B, ONYX Calendar) und erstelle die Datei mit folgendem Format:

```markdown
---
date: YYYY-MM-DD
tags: [tagesnotiz]
---

# Wochentag, DD. Monat YYYY

## Termine

- 🕐 **HH:MM – HH:MM · Terminname** *(Kalender)*
- 📅 **Ganztägiger Termin** *(ganztägig · Kalender)*

## Notizen

```

4. Committe und pushe die neue Datei auf den aktuellen Branch.

## Kalender-IDs

| Name | ID |
|---|---|
| Primär | `zmadaric@gmail.com` |
| iPhone | `52b71f6c79e6d4329545fcbd424fdaaf60bbbf042ae571d33923113c4e795d0f@group.calendar.google.com` |
| P09-2025B | `4c9da1bd7f6ecc20431a6a56ea571e824e0ba7dfdb0e641abf1ed4171daa091c@group.calendar.google.com` |
| ONYX Calendar | `7647d177f49ac6e193626b81cbd7857224034719477d61b19e29b8c3f90243db@group.calendar.google.com` |

## Vault-Struktur

- `Tagesnotizen/` — Daily Notes (YYYY-MM-DD.md)
- `02_Wissensbaustein_Fallsituationen.md` — Wissensbausteine Pflege
- `03_Wissensbaustein_Evaluation_Fallsituationen.md`
- `04_Wissensbaustein_Klausurerstellung.md`
