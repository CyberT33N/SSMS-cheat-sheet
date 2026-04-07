# SSMS-cheat-sheet


# Databases

## Tables

### Edit Values

In **SQL Server Management Studio (SSMS)** hast du **beide Möglichkeiten** – grafisch **oder** per SQL-Query. Welche besser ist, hängt vom Kontext ab.

## 🖱️ 1. Über die grafische Oberfläche (einfach, aber eingeschränkt)

Ja, du kannst Werte direkt bearbeiten:

1. Rechtsklick auf deine Tabelle
2. **"Edit Top 200 Rows"** auswählen
3. Die Tabelle erscheint wie ein Grid (ähnlich Excel)
4. Den gewünschten Wert einfach in der Zelle ändern
5. Beim Verlassen der Zeile wird die Änderung automatisch gespeichert

👉 **Einschränkungen:**

* Nur die ersten 200 Zeilen (standardmäßig)
* Kein präzises Filtern ohne Anpassung
* Bei großen Tabellen unpraktisch

---

## 💻 2. Über SQL-Query (empfohlen & flexibel)

Das ist die **saubere und kontrollierte Methode**:

```sql
UPDATE deine_tabelle
SET deine_spalte = 'neuer_wert'
WHERE deine_id = 123;
```

👉 Beispiel:

```sql
UPDATE Kunden
SET Stadt = 'Berlin'
WHERE KundenID = 5;
```

---

## ⚠️ Wichtig (sehr wichtig!)

* **Immer WHERE verwenden!**
  → Sonst änderst du **alle Zeilen**
* Vorher prüfen:

```sql
SELECT * FROM deine_tabelle WHERE deine_id = 123;
```

---

## 🧠 Wann was nutzen?

* **GUI (Edit Rows)** → schnell mal einen einzelnen Wert ändern
* **SQL UPDATE** → gezielt, reproduzierbar, sicher (vor allem in echten Projekten)

---

## 💡 Bonus: Mehr als 200 Rows anzeigen

Falls du mehr sehen willst:

1. Rechtsklick auf Tabelle
2. "Edit Top 200 Rows"
3. Oben im SQL-Editor kannst du die Query anpassen (z. B. `TOP 1000` entfernen oder ändern)




---













# Query

## Export






### Variante 1: Direkt in **SSMS** (GUI)

Der Klassiker.

1. Query ausführen (`SELECT ...`)
2. Im **Result Grid** → **Rechtsklick**
3. **Save Results As…**
4. **CSV (Comma delimited)** wählen
5. Speicherort festlegen → fertig

👉 Gut für kleine bis mittlere Datenmengen.

---

### Variante 2: **SQL-only** mit `bcp` (schnell, robust)

Für echte Männer. 🗿
Läuft über die Kommandozeile.

```bash
bcp "SELECT * FROM dbo.DeineTabelle"
out "C:\export\daten.csv"
-c -t; -T -S SERVERNAME
```

Wichtig:

* `-c` → Text
* `-t;` → Trennzeichen (`;` für deutsches Excel 💡)
* `-T` → Windows Auth
* `-U -P` → falls SQL-Login

---

### Variante 3: **SSMS → Export Wizard**

Wenn du klicken willst statt denken:

1. Rechtsklick auf **Datenbank**
2. **Tasks → Export Data**
3. Ziel: **Flat File Destination**
4. Format: **Delimited**
5. Spaltentrenner wählen
6. Exportieren

---

### Variante 4: **PowerShell / Scriptbar**

Automatisierbar, CI-fähig:

```powershell
Invoke-Sqlcmd `
  -ServerInstance "SERVER" `
  -Database "DB" `
  -Query "SELECT * FROM dbo.DeineTabelle" |
Export-Csv `
  -Path "C:\export\daten.csv" `
  -Delimiter ";" `
  -NoTypeInformation `
  -Encoding UTF8
```

---

