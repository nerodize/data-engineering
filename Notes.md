# Data Wrangling & Big Data – Kursnotizen

> Datensatz: `employees_satisfaction.csv` — Angestellte der fiktiven Firma *Fiktiva*. Zielgröße: `satisfied` (0 oder 1).

---

## Einführung / Setup

### Jupyter Notebook Grundlagen

Jupyter hat zwei Modi:
- **Command Mode** (blaue Zelle): Zellen hinzufügen, löschen, ausführen
- **Edit Mode** (grüne Zelle): Zelleninhalt bearbeiten

Wichtigste Shortcuts:

| Shortcut | Funktion |
|---|---|
| `Enter` | Edit Mode |
| `Esc` | Command Mode |
| `Shift + Enter` | Zelle ausführen + nächste |
| `Strg + Enter` | Zelle ausführen |
| `a` / `b` | Zelle above/below einfügen |
| `dd` | Zelle löschen |
| `m` / `y` | Zelle zu Markdown/Code |

**Zelltypen:** Markdown (Dokumentation), Code (Python), Raw (Plain Text).

Variablen und Funktionen, die in einer Zelle definiert werden, sind im **gesamten Notebook** verfügbar — Ausführungsreihenfolge ist dabei entscheidend, nicht die Position der Zellen.

### Cell Magic

```bash
! ls -1              # Shell-Befehl in einer Code-Zelle
%%bash               # gesamte Zelle als Bash ausführen
%pycat datei.py      # Textdatei anzeigen
```

### Docker & Volumes

Die Notebooks laufen **remote in einem Docker-Container** (`client-node`). Der `workspace/`-Ordner ist ein **Docker Volume**, das auf dem Host liegt und im Container eingebunden ist. Das bedeutet:
- Pfade im Code müssen Container-Pfade sein (z.B. `/home/pyspark-client/workspace/`)
- Für weitere Docker-Container braucht man den **Host-Pfad** (via `pwd` im WSL-Terminal)

Umgebungsvariablen über Python setzen, weil Bash-`export` in anderen Zellen nicht verfügbar ist:

```python
import os
os.environ['WORKSPACE_PATH'] = '/home/pyspark-client/workspace'
os.environ['HOST_WORKSPACE_PATH'] = '/home/alex/data-engineering-infrastructure.git/workspace'
```

Container starten mit Volume und Netzwerk:

```bash
%%bash
sudo docker run -d --rm \
  --name dbis-mongo-db-1 \
  --hostname dbis-mongo-db-1 \
  -v "${HOST_WORKSPACE_PATH}:/mnt/workspace:ro" \
  --network dbis-hadoop-cluster-network \
  -p 127.0.0.1:27017:27017 \
  mongo:5.0.5-focal
```

Daten in MongoDB importieren:

```bash
sudo docker exec -i dbis-mongo-db-1 mongoimport \
  --drop --db=customersdb --collection=Customers \
  --type=csv --columnsHaveTypes \
  --fields="_id.int32(),firstname.string(),email.string(),..." \
  --file=/mnt/workspace/customers.csv
```

---

## KE2 – Datenqualität

### Datensatz laden und erkunden

```python
import pandas as pd

df = pd.read_csv("employees_satisfaction.csv", index_col=0)

df.head(3)               # erste 3 Zeilen
len(df)                  # Anzahl Zeilen
len(df.columns)          # Anzahl Spalten
df.columns.tolist()      # Spaltennamen
df.dtypes                # Datentypen aller Spalten
df.describe()            # Statistische Kennzahlen (nur numerische Spalten)
df.isnull().sum() > 0    # Spalten mit fehlenden Werten (True/False)
df.isnull().sum()        # genaue Anzahl fehlender Werte pro Spalte
```

`df.describe()` liefert für numerische Spalten: `count`, `mean`, `std`, `min`, `25%`, `50%` (Median), `75%`, `max`.

### Datenqualitätskriterien (nach McGregor)

Datenqualität ist kein Ja/Nein-Urteil — für jeden Aspekt gibt es Argumente pro und contra. Beim Umgang mit Daten immer fragen:

**Necessary (Mindestanforderungen):**
- **Known Provenance**: Woher kommen die Daten? Wer hat sie erhoben und warum?
- **Well-annotated**: Sind Spalten verständlich benannt und dokumentiert?

**Important:**
- **Timely**: Sind die Daten aktuell genug für den Anwendungsfall?
- **Complete**: Gibt es fehlende Werte, und ist deren Fehlen erklärt?
- **High volume**: Ist die Stichprobengröße für statistische Aussagen ausreichend?
- **Multivariate**: Gibt es genug verschiedene Features für sinnvolle Korrelationsanalysen?
- **Atomic**: Liegen Rohdaten vor (nicht voraggregiert)?

**Achievable:**
- **Consistent**: Einheitliche Einheiten, Kodierungen, Skalen?
- **Clear**: Verständliche, nicht-kryptische Spaltennamen?
- **Dimensionally structured**: Gibt es natürliche Dimensionen für Gruppenvergleiche (z.B. `job_level`, `department`)?

### Typische Qualitätsprobleme

**Fehlende Werte** verzerren Kennzahlen — Pandas ignoriert `NaN` bei Mittelwert/Korrelation, die Stichprobe wird dadurch kleiner und möglicherweise nicht mehr repräsentativ.

**Ausreißer** ziehen den Mittelwert stark in eine Richtung. Beispiel: Ein Gehalt von 500.000€ erhöht den Mittelwert massiv, der Median bleibt stabil. Deshalb: bei schiefen Verteilungen ist der **Median aussagekräftiger** als der Mittelwert.

**Inkonsistente Kodierungen** führen dazu, dass gleiche Werte als verschiedene Kategorien behandelt werden: `"male"` vs. `"m"` vs. `"Male"` ergeben drei Gruppen statt einer.

### Generalisierbarkeit von Modellen

Ein auf einem Datensatz trainiertes Modell ist **nicht automatisch auf andere Firmen übertragbar**, weil:
- Gehaltsverteilungen, Job-Levels, Altersstrukturen können sich stark unterscheiden
- Andere Firmen haben andere relevante Einflussfaktoren (Führungsstil, Unternehmenskultur)
- Das Modell wurde auf firmenspezifische Muster optimiert

---

## KE3 – Datenbereinigung (Data Cleaning)

### Spalten umbenennen

```python
df.rename(columns={"Dept": "department"}, inplace=True)
# inplace=True: DataFrame wird direkt verändert, kein neues Objekt nötig
```

### Spalten transformieren

**Numerische Transformation** (Währungsumrechnung):
```python
df["salary"] = df["salary"] * 0.9   # USD → EUR
```

**Datumskonvertierung** — Pandas liest CSV-Datumsspalten als `object` (String) ein. Für Datumsberechnungen muss man konvertieren:
```python
df["entry_date"] = pd.to_datetime(df["entry_date"])

# Danach funktionieren Datum-Operationen:
df["entry_date"][1] - df["entry_date"][0]  # ergibt ein Timedelta
df["entry_date"].dt.year                    # Jahr extrahieren
```

**Kategorien vereinheitlichen mit `.map()`** — übergibt ein Dictionary als Mapping-Tabelle:
```python
gender_recoding = {
    "f": "Female",
    "m": "Male",
    "Female": "Female",   # bereits korrekte Werte auch angeben!
    "Male": "Male"
}
df["gender"] = df["gender"].map(gender_recoding)

# Gleiches Prinzip für Ausbildungsgrad:
ed_recoding = {"PG": "Master", "UG": "Bachelor"}
df["education"] = df["education"].map(ed_recoding)
```

### Plausibilitätschecks

Logische Konsistenz prüfen — Beispiel: War jemand beim Eintritt mindestens 16 Jahre alt?

```python
created = pd.Timestamp("2026-01-01")

df["birth_year"] = created.year - df["age"]       # geschätztes Geburtsjahr
df["entry_year"] = df["entry_date"].dt.year        # Eintrittsjahr
df["age_at_entry"] = df["entry_year"] - df["birth_year"]  # Alter beim Eintritt

# Alle Einträge, die den Check nicht bestehen:
df[df["age_at_entry"] < 16]
```

**ID-Format mit Regex validieren** — prüfen ob `emp_id` dem erwarteten Muster `<DEPT><NUMMER>` entspricht:

```python
import re

regular_expression = r"^([A-Z]+)\d+$"
# ^       = Anfang des Strings
# ([A-Z]+)= eine oder mehr Großbuchstaben (Capture Group = Department-Kürzel)
# \d+     = eine oder mehr Ziffern
# $       = Ende des Strings

id_dept_mapping = {"HR": "HR", "MKT": "Marketing", "TECH": "Technology", ...}

def check_id(emp_id, department):
    dept_id = "".join(re.findall(regular_expression, emp_id))
    return id_dept_mapping.get(dept_id) == department

# Auf gesamtes DataFrame anwenden:
df["id_valid"] = df.apply(lambda row: check_id(row["emp_id"], row["department"]), axis=1)
df[df["id_valid"] == False]   # Zeilen mit ungültiger ID
```

### Fehlende Werte — Imputation-Strategien

**Imputation** = Ersetzen fehlender Werte. Strategien und wann man sie einsetzt:

| Strategie | Wann sinnvoll |
|---|---|
| Korrekten Wert ermitteln | Selten möglich, aber bestes Ergebnis |
| Neue Kategorie ("Unbekannt") | Nominale Werte, wenn "fehlt" eine eigene Information ist |
| **Mode Imputation** | Kategorielle Spalten (häufigster Wert) |
| **Mean Imputation** | Numerische Spalten ohne Ausreißer |
| **Median Imputation** | Numerische Spalten mit Ausreißern/schiefer Verteilung |
| Konstante (z.B. 0) | Wenn "kein Eintrag" inhaltlich 0 bedeutet |
| Modell-basiert | Wenn man ein ML-Modell trainieren kann |
| Zeile löschen | Wenn sehr wenige Werte fehlen |
| Spalte löschen | Wenn so viele Werte fehlen, dass die Spalte wertlos ist |

```python
# Mode Imputation (häufigster Wert — [0] weil mode() eine Serie zurückgibt):
df["gender"] = df["gender"].fillna(df["gender"].mode()[0])

# Konstante Imputation:
df["last_raise"] = df["last_raise"].fillna(0)

# Fehlende Werte zählen:
missing = df["gender"].isna().sum()
pct = 100 * missing / df.shape[0]
```

### Ausreißer behandeln

Ausreißer erkennen mit `describe()` und `value_counts()`:

```python
print(df["awards"].describe())
print(df["awards"].value_counts())
df[df["awards"] == df["awards"].max()]   # Zeile mit dem Maximum finden
```

**Strategie 1 — Clipping** (Wert auf ein Maximum begrenzen, Zeile bleibt erhalten):
```python
df["awards"] = df["awards"].clip(upper=12)
# Alle Werte > 12 werden auf 12 gesetzt
```

**Strategie 2 — Zeile löschen** (wenn der Wert unmöglich oder eindeutig fehlerhaft ist):
```python
df = df[df["certifications"] != 9]   # alle Zeilen außer dem Ausreißer
```

### Duplikate und Spalten löschen

```python
# Wie viele einzigartige IDs gibt es?
df["emp_id"].nunique()

# Doppelte Einträge finden (keep=False markiert ALLE Duplikate):
df[df.duplicated(subset="emp_id", keep=False)]

# Duplikate entfernen (ersten Eintrag behalten):
df = df.drop_duplicates(subset="emp_id", keep="first")

# Spalte löschen (wenn sie keinen Mehrwert liefert):
df = df.drop(columns=["emp_id"])
```

### Datensatz speichern

```python
df.to_csv("employees_satisfaction_transformed.csv", index=False)
# index=False: Index-Spalte wird nicht mitgeschrieben
```

**Checkliste sauberer Datensatz:**
- Alle Spalten im richtigen Datenformat
- Kategorielle Spalten vereinheitlicht
- Keine Duplikate
- Keine fehlenden Werte
- Plausibilitätschecks bestanden

---

## KE4 – Datenanalyse und Visualisierung

### Lagekennzahlen

```python
# Mittelwert vs. Median:
df["awards"].mean()    # anfällig für Ausreißer
df["awards"].median()  # robuster bei schiefen Verteilungen

# Gruppenvergleiche mit groupby():
df.groupby("department")["age"].mean().round(1).sort_values()

# Maximum pro Gruppe:
df.groupby("gender")["age"].max()

# Summe pro Gruppe (z.B. Anzahl zufriedene Mitarbeiter):
df.groupby("department")["satisfied"].sum()

# Anteil pro Gruppe (z.B. Zufriedenheitsrate in %):
df.groupby("department")["satisfied"].mean() * 100
```

**Wann Median statt Mittelwert?** Wenn die Verteilung schief ist oder Ausreißer vorhanden sind. Bei Gehältern z.B. kann ein einzelnes sehr hohes Gehalt den Mittelwert stark verzerren — der Median bleibt stabil.

### Mehrfache Gruppierung

```python
# Gehalt nach Abteilung UND Geschlecht:
df.groupby(["department", "gender"])["salary"].mean()

# Recruiting-Typ nach Geschlecht:
df.groupby("gender")["recruitment_type"].value_counts()
```

### Visualisierung mit matplotlib

```python
import matplotlib.pyplot as plt
import matplotlib.ticker as mtick
```

**Balkendiagramm (Bar Chart)** — Vergleich diskreter Kategorien:
```python
# Horizontal (gut für lange Beschriftungen oder viele Variationen):
df["department"].value_counts().plot.barh(ylabel="Abteilung")
plt.show()

# Gruppiertes Balkendiagramm:
df.groupby(["department", "gender"]).size().unstack().plot.bar(
    figsize=(8, 5),
    title="Geschlechterverteilung nach Abteilung"
)
plt.xlabel("Abteilung")
plt.ylabel("Anzahl Mitarbeiter")
plt.xticks(rotation=45)
plt.show()

# Gestapeltes Balkendiagramm (stacked):
df.groupby(["entry_year", "recruitment_type"]).size().unstack().plot.bar(
    stacked=True, figsize=(12, 5)
)
```

**Liniendiagramm (Line Chart)** — Veränderungen über Zeit:
```python
df.groupby(df["entry_date"].dt.year)["satisfied"].mean().plot(kind="line", figsize=(10, 5))
plt.gca().yaxis.set_major_formatter(mtick.PercentFormatter(1))  # Y-Achse als %
plt.gca().set_ylim(0, 1)
plt.title("Zufriedenheit nach Einstellungsjahr")
plt.show()
```

**Kreisdiagramm (Pie Chart)** — Anteile an einem Ganzen:
```python
df.groupby(["awards", "education"]).size().unstack("education").plot.pie(
    subplots=True, legend=False, figsize=(10, 5), autopct="%1.1f%%"
)
```

### Diagrammtyp-Regeln (nach McGregor)

| Diagrammtyp | Regel | Richtlinie |
|---|---|---|
| **Pie Chart** | Kategorien müssen ein Ganzes ergeben | Max. 5 Kategorien; Anteile 1/4, 1/3, 1/2... |
| **Bar Chart** | Balken müssen bei Null beginnen | Vertikal = wenig Variation; Horizontal = viel Variation, lange Labels |
| **Line Chart** | Datenpunkte müssen Zeitwerte darstellen | Linien ca. 2/3 des vertikalen Bereichs; max. 4 Linien klar beschriftet |

**Häufige Lesbarkeits-Fehler:** fehlende Achsenbeschriftungen, fehlender Titel, Balken starten nicht bei 0, zu viele Kategorien in einem Pie Chart, fehlende Legende.

### datetime-Zugriff mit `.dt`

```python
df["entry_date"].dt.year     # Jahr
df["entry_date"].dt.month    # Monat
df["entry_date"].dt.day      # Tag

# Differenz in Tagen:
a, b = df["entry_date"].sample(2, random_state=42)
diff = a - b
print(diff.days)
```

---

## KE5 – Big Data Analyse mit Apache Spark

### Architektur und Setup

Spark läuft auf einem **Cluster**. Einstiegspunkt ist die `SparkSession`, die auch den `SparkContext` enthält:

```python
from pyspark.sql import SparkSession
import pyspark.sql.functions as f

spark = SparkSession.builder \
    .master("yarn") \       # YARN als Ressourcen-Manager
    .appName("KE5") \
    .getOrCreate()

sc = spark.sparkContext     # für RDD-Operationen
```

**Wichtige Hinweise für die Praxis:**
- **Shuffling vermeiden** — kostet Festplatten-I/O, Serialisierung und Netzwerk-I/O
- **UDFs (User Defined Functions) vermeiden** — sind eine Blackbox für Spark, keine Optimierung möglich. Stattdessen: eingebaute `pyspark.sql.functions` nutzen
- **For-Schleifen vermeiden** — Spark-Strukturen (RDDs/DataFrames) verwenden

### RDDs — Resilient Distributed Datasets

RDDs sind die **Grundlage von Spark**. In der Praxis meist durch DataFrames abstrahiert, aber die Konzepte sind wichtig.

**5 Kerneigenschaften:**

**1. In-Memory-Verarbeitung** — Daten werden im RAM gehalten, keine Zwischenspeicherung auf Festplatte. Vorteil: massiv weniger I/O, vor allem bei iterativen Algorithmen (ML-Training).

**2. Lazy Evaluation** — Transformationen werden nicht sofort ausgeführt, sondern erst wenn eine Action aufgerufen wird:

```python
rdd = sc.parallelize([1, 2, 3, 4, 5])
rdd_filtered = rdd.filter(lambda x: x > 2)  # Transformation — passiert noch NICHTS

print(rdd_filtered.collect())  # Action — JETZT wird alles ausgeführt → [3, 4, 5]
```

**Transformations** (lazy, geben neues RDD zurück): `map`, `filter`, `flatMap`, `groupBy`, `reduceByKey`

**Actions** (triggern Ausführung, geben Ergebnis zurück): `collect`, `count`, `first`, `take(n)`, `saveAsTextFile`

**3. Partitioniert** — Daten werden auf mehrere Partitionen verteilt, die parallel auf verschiedenen Knoten verarbeitet werden:

```python
rdd_part = sc.parallelize(data, 3)   # 3 Partitionen

rdd_part.getNumPartitions()           # Anzahl Partitionen prüfen
rdd_part.glom().collect()            # Datenverteilung auf Partitionen anzeigen
# ⚠️ glom().collect() nur für kleine Datensätze!
```

**Leere Partitionen** entstehen z.B. nach einem Filter. Problem: Tasks werden trotzdem gestartet und blockieren Ressourcen, ohne Arbeit zu leisten. Lösung: `repartition()` oder `coalesce()` — aber das erfordert **Shuffling**, weshalb es mit Bedacht eingesetzt werden sollte.

**4. Unveränderlich (Immutable)** — Ein RDD kann nach Erstellung nicht verändert werden. Transformationen erzeugen immer ein neues RDD. Vorteil: Thread-Safety, kein Race Condition-Problem.

**5. Lineage** — Jedes RDD kennt seine Herkunft (welche Transformationen aus welchem RDD es entstanden ist). Wenn ein RDD verloren geht (Knoten-Ausfall), kann es anhand der Lineage neu berechnet werden — das ist der "Resilient"-Teil.

### RDD-Operationen in der Praxis

Datei aus HDFS laden:
```python
rdd_csv = sc.textFile("hdfs:///user/pyspark-client/employees_satisfaction_transformed.csv")
print(rdd_csv.take(10))
```

Header entfernen:
```python
header = rdd_csv.first()
rdd_data = rdd_csv.filter(lambda x: x != header)
```

Map-Reduce-Pattern (Word Count-Prinzip):
```python
# Mitarbeiter pro Department zählen:
rdd_dept = rdd_data \
    .map(lambda x: x.split(","))        # Zeile in Liste aufteilen
    .map(lambda x: (x[1], 1))           # Key-Value-Paar: (Department, 1)
    .reduceByKey(lambda a, b: a + b)    # pro Key summieren

print(rdd_dept.collect())
```

### Spark DataFrames (SparkSQL)

High-Level-API, deutlich komfortabler als RDDs. Intern gleich optimiert (Catalyst Optimizer).

**Daten laden:**
```python
df = spark.read.csv(
    "hdfs:///user/pyspark-client/employees_satisfaction_transformed.csv",
    header=True,
    inferSchema=True   # Datentypen automatisch erkennen
)

df.show(10)
df.printSchema()
df.count()
```

**Transformationen:**
```python
# Neue Spalte berechnen:
df = df.withColumn(
    "service_days",
    f.datediff(f.lit("2026-01-01"), f.col("entry_date"))
)

# Filtern (OR-Bedingung mit |):
df.filter((f.col("service_days") > 8000) | (f.col("service_days") < 50)) \
  .select("entry_date", "service_days") \
  .show()
```

**Aggregationen:**
```python
# Eindeutige Werte:
df.select("department").distinct().show()

# Gruppierung + Zählen:
df.groupBy("department").count().show()

# Mehrere Aggregationen gleichzeitig:
df.filter(f.col("department") == "HR") \
  .agg(
      f.avg("satisfied").alias("avg_satisfaction"),
      f.max("age").alias("oldest_age")
  ).show()
```

**DataFrames joinen:**
```python
# Manuell erstelltes DataFrame:
dept_data = [("Sales", "New York", 10001), ("HR", "Los Angeles", 90001), ...]
departments = spark.createDataFrame(dept_data, schema=["name", "location", "zip_code"])

# Join:
df.join(departments, df["department"] == departments["name"]) \
  .filter(f.col("location") == "Los Angeles") \
  .count()
```

**DataFrame → RDD konvertieren:**
```python
rdd_from_df = df.rdd
print(rdd_from_df.take(5))
print(rdd_from_df.first()["salary"])   # Zugriff per Spaltenname
```

### SQL API

Gleichwertig zur DataFrame API — selbe Performance, weil gleicher Optimizer (Catalyst).

```python
# Temporäre View anlegen:
spark.sql("CREATE TEMP VIEW employees \
           USING CSV \
           OPTIONS (path = 'employees_satisfaction_transformed.csv', \
           header = 'True', inferSchema = 'True')")

# SQL-Abfrage ausführen:
spark.sql("""
    SELECT department, COUNT(*) as count
    FROM employees
    GROUP BY department
""").show()
```

### Caching

Normalerweise wird ein DataFrame bei jeder Action komplett neu berechnet (Lazy Evaluation). Wenn das gleiche DataFrame mehrfach verwendet wird, sollte es gecacht werden:

```python
df3 = df2.select("name", "salary", "department", "satisfied")
df3.cache()   # beim ersten Action wird das Ergebnis im RAM gehalten

# Alle folgenden Actions auf df3 profitieren vom Cache:
df4 = df3.groupby("department").agg({"satisfied": "mean"})
df5 = df3.groupby("department").agg({"salary": "mean"})
df6 = df3.select("name").where(df3["satisfied"] == 1)
```

Ohne Cache würde jede Action die komplette Pipeline von `df1` über `df2` bis `df3` neu ausführen.

### Ressourcen-Management mit YARN

YARN verwaltet Ressourcen (CPU-Cores, RAM) im Cluster. Eine Spark-Applikation besteht aus:
- **Driver** (steuert die Applikation)
- **Application Master** (YARN-seitig)
- **Executors** (führen die eigentliche Arbeit aus)

Gesamtressourcen = Driver + AM + (Anzahl Executors × (Executor Memory + Memory Overhead))

Wenn eine zweite Applikation gestartet wird und YARN nicht mehr genug Ressourcen hat, bleibt sie im Status **ACCEPTED** (wartend), bis Ressourcen freigegeben werden. Die erste Applikation muss dann beendet werden (z.B. `sc.stop()` oder `quit()` in der Shell).

```bash
# pyspark mit 2 Executors, 1GB Memory, 2 Cores:
pyspark --master yarn --num-executors 2 --executor-memory 1g --executor-cores 2

# SparkContext stoppen:
sc.stop()
```