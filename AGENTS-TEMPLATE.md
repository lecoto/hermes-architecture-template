# AGENTS-TEMPLATE.md — SQLite SSOT Architektur für Hermes Agent

**Vorlage**: 2026-08-29  
**Zweck**: Template für Agenten-Workspace mit SQLite als Single Source of Truth

---

## 1. Datenbank-Architektur

### Prinzip

- **Database First**: Alle Daten in SQLite, nicht in Markdown-Dateien
- **ACID-konform**: Transaktionssicherheit bei Schreiboperationen
- **Trennung Daten/Repräsentation**: DB für Maschinen, Markdown für Menschen
- **Foreign Keys**: Echte relationale Verknüpfungen statt Wiki-Links

### Projekt-Struktur

```
projects/
├── PRJ_BEISPIEL/
│   ├── project.db          # SQLite-Datenbank (SSOT)
│   ├── AGENTS.md           # Projekt-spezifische Richtlinien
│   ├── README.md           # Übersicht
│   └── references/         # Zusatzdokumente (optional)
```

---

## 2. Beispiel-Schema: project.db

### Tabellen-Beispiel: Notizen

```sql
CREATE TABLE notes (
    id TEXT PRIMARY KEY,           -- Eindeutiger Identifier (z.B. 'note_20260829_beispiel')
    title TEXT NOT NULL DEFAULT 'Untitled',
    body TEXT DEFAULT '',          -- Inhalt als Markdown
    tags TEXT DEFAULT '[]',        -- JSON-Array: '["tag1", "tag2"]'
    category TEXT DEFAULT 'general',
    status TEXT DEFAULT 'active' CHECK(status IN ('draft', 'active', 'archived')),
    author TEXT DEFAULT 'unknown',
    source_session TEXT DEFAULT '',
    created_at TEXT DEFAULT (datetime('now')),
    updated_at TEXT DEFAULT (datetime('now'))
);
```

### Tabellen-Beispiel: Zeiterfassung

```sql
CREATE TABLE time_blocks (
    id TEXT PRIMARY KEY,
    date TEXT NOT NULL,
    start_time TEXT,
    end_time TEXT,
    title TEXT NOT NULL,
    category TEXT DEFAULT 'work',
    entity_id TEXT,                -- Fremdschlüssel zu entities
    notes TEXT DEFAULT '',
    created_at TEXT DEFAULT (datetime('now'))
);
```

---

## 3. Nutzung durch Agenten

### Lesezugriff (SQL-Queries)

```sql
-- Neueste Einträge
SELECT * FROM notes ORDER BY created_at DESC LIMIT 5;

-- Suche nach Tag
SELECT * FROM notes WHERE tags LIKE '%projekt_xyz%';

-- Aggregation
SELECT category, COUNT(*) FROM notes GROUP BY category;
```

### Schreibzugriff (Transaktionen)

```sql
BEGIN;

INSERT INTO notes (id, title, body, tags, category)
VALUES ('note_20260829_example', 'Beispiel-Note', 'Inhalt...', '["test"]', 'general');

COMMIT;
```

### Fehlerbehandlung

- INSERT mit Duplikat → `UNIQUE constraint failed` → Neue ID wählen
- Transaktionsabbruch → Rollback, Daten bleiben konsistent

---

## 4. Best Practices

### ✅ DO

- Immer mit SQL arbeiten, nie manuell Dateien bearbeiten
- Transaktionen für mehrere Schreiboperationen nutzen
- Foreign Keys für Referenzen verwenden
- Schemaversionierung für DB-Updates

### ❌ DON'T

- Keine Markdown-Dateien für strukturierte Daten (Halluzinationsrisiko)
- Keine Hardcoded-Pfade in Queries
- Keine sensiblen Daten in Git (siehe .gitignore)
- Keine expliziten IDs setzen (Auto-Inkrement nutzen)

---

## 5. .gitignore Empfehlung

```gitignore
# Datenbanken
*.db
*.db-journal
*.db-wal

# Projekt-Daten
/projects/*/data/
/projects/*/*.db

# Umgebung
.env
.env.local

# Logs
*.log
logs/

# System
.ssh/
```

---

## 6. Workflow-Beispiel

### 1. Datenbank-Status prüfen

```bash
sqlite3 project.db "SELECT COUNT(*) FROM notes;"
sqlite3 project.db "SELECT MAX(num_id) FROM notes;"
```

### 2. Insert mit Validator

```python
import sqlite3

conn = sqlite3.connect("project.db")
c = conn.cursor()

# Nächste ID ermitteln
c.execute("SELECT COALESCE(MAX(num_id), 0) + 1 FROM notes")
next_id = c.fetchone()[0]

# Insert
c.execute("""
    INSERT INTO notes (id, title, body, tags, category, status, author, num_id)
    VALUES (?, ?, ?, ?, ?, 'active', 'agent', ?)
""", ('note_20260829_beispiel', 'Titel', 'Inhalt...', '["tag"]', next_id))

conn.commit()
conn.close()
```

### 3. Verifizieren

```bash
sqlite3 project.db "SELECT id, title, num_id FROM notes WHERE id = 'note_20260829_beispiel';"
```

---

## 7. Migration von Markdown zu SQLite

**Vorher**: Viele Markdown-Dateien → Halluzinationen, Duplikate
**Nachher**: Eine SQLite-DB → Konsistenz, Validierung

### Migrations-Script (Beispiel)

```python
import sqlite3
import os
import glob

def migrate_markdown_to_db(markdown_dir, db_path):
    conn = sqlite3.connect(db_path)
    c = conn.cursor()
    
    # Tabelle erstellen
    c.execute("""
        CREATE TABLE IF NOT EXISTS notes (
            id TEXT PRIMARY KEY,
            title TEXT,
            body TEXT,
            tags TEXT,
            created_at TEXT
        )
    """)
    
    # Dateien einlesen
    for filepath in glob.glob(f"{markdown_dir}/*.md"):
        note_id = os.path.splitext(os.path.basename(filepath))[0]
        with open(filepath) as f:
            content = f.read()
        
        c.execute(
            "INSERT OR REPLACE INTO notes (id, title, body, created_at) VALUES (?, ?, ?, datetime('now'))",
            (note_id, f"Titel: {note_id}", content)
        )
    
    conn.commit()
    conn.close()
```

---

## 8. Vorteile gegenüber Markdown-Systemen

| Kriterium | Markdown | SQLite SSOT |
|-----------|----------|-------------|
| Konsistenz | ❌ Halluzinationsrisiko | ✅ Schema-Validierung |
| Transaktionen | ❌ | ✅ ACID |
| Beziehungen | ❌ Wiki-Links | ✅ Foreign Keys |
| Suchleistung | ❌ Greppattern | ✅ SQL-Query |
| Wartung | ❌ File-Wildwuchs | ✅ Single Source |

---

*Template basierend auf Hermes Agent Architektur*
*Stand: 2026-08-29*
