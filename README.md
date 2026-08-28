# Hermes Architecture Template

Ein Template für die SQLite-basierte Single Source of Truth (SSOT) Architektur des Hermes Agent.

## Was ist das?

Diese Architektur verwendet SQLite-Datenbanken (`project.db`) als zentrale Datenhaltung statt vieler Markdown-Dateien. Das eliminiert Halluzinationsrisiken und bietet ACID-Transaktionen.

## Komponenten

### 1. AGENTS-TEMPLATE.md
Die vollständige Dokumentation der Architektur mit:
- Datenbank-Schemas (Beispiele)
- Best Practices für Agenten
- Migrations-Workflows
- Vergleich Markdown vs. SQLite

### 2. Beispiel-Datenbank-Schema
Eine minimale `project.db` mit:
- `notes` Tabelle
- `time_blocks` Tabelle
- Foreign Key Beziehungen

### 3. Migration-Scripts
Python-Skripte zum Konvertieren von Markdown zu SQLite.

## Installation

1. Repository klonen
2. `AGENTS-TEMPLATE.md` studieren
3. Eigene `project.db` mit passendem Schema erstellen
4. Agenten-Konfiguration anpassen

## Warum diese Architektur?

### Problem: Markdown-basierte Systeme
- Halluzinationen bei Überschriften/Tags
- Duplikate bei parallelen Änderungen
- Keine Transaktionssicherheit
- Unpräzise Beziehungen ([[Wiki-Links]])

### Lösung: SQLite als SSOT
- Schema erzwingt Struktur
- ACID garantiert Konsistenz
- SQL-Queries sind deterministisch
- Single Source of Truth

## Verwendung

### Für Hermes-Nutzer
Nutze dieses Template, um eigene Agenten-Workspaces aufzubauen.

### Für Entwickler
Verstehe die Architektur-Prinzipien und adaptiere sie für andere Use Cases.

## Lizenz

MIT — Nutze es frei.

---

*Template erstellt von Andreas Galatas (lecoto)*
*Basierend auf Hermes Agent Architektur*
