# SSMS-cheat-sheet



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

