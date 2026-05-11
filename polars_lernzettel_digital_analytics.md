# Polars Lernzettel für Digital Analytics & GA4-Daten

Dieser Lernzettel ist für einen praxisnahen Analytics-/Assessment-Center-Kontext gedacht.  
Fokus: **CSV/GA4-Daten laden, prüfen, bereinigen, KPIs berechnen, gruppieren, joinen, SQL-ähnlich abfragen und exportieren**.

---

## 1. Grundsetup

```python
import polars as pl
```

Falls Polars in Google Colab nicht installiert ist:

```python
!pip install polars
import polars as pl
```

---

## 2. Daten einlesen

### CSV einlesen

```python
df = pl.read_csv("data.csv")
```

Mit wichtigen Parametern:

```python
df = pl.read_csv(
    "data.csv",
    separator=",",
    has_header=True,
    infer_schema_length=1000,
    null_values=["", "NA", "null", "(not set)"],
    try_parse_dates=True
)
```

| Parameter | Bedeutung |
|---|---|
| `separator` | Trennzeichen, z. B. `","` oder `";"` |
| `has_header` | Erste Zeile enthält Spaltennamen |
| `infer_schema_length` | Wie viele Zeilen zur Typ-Erkennung genutzt werden |
| `null_values` | Welche Werte als fehlend gelten |
| `try_parse_dates` | versucht Datumswerte automatisch zu erkennen |

Für deutsche CSVs oft:

```python
df = pl.read_csv("data.csv", separator=";")
```

---

### Excel einlesen

```python
df = pl.read_excel("data.xlsx")
```

Falls das Probleme macht: Excel-Datei vorher als CSV speichern.

---

## 3. Erste Datenchecks

```python
df.head()
df.tail()
df.shape
df.schema
df.columns
df.describe()
df.null_count()
df.n_unique()
```

| Funktion | Nutzen |
|---|---|
| `head()` | erste Zeilen anzeigen |
| `tail()` | letzte Zeilen anzeigen |
| `shape` | Anzahl Zeilen und Spalten |
| `schema` | Spaltennamen und Datentypen |
| `columns` | Liste aller Spalten |
| `describe()` | deskriptive Statistik |
| `null_count()` | fehlende Werte pro Spalte |
| `n_unique()` | Anzahl eindeutiger Werte |

---

## 4. Spaltennamen bereinigen

Typisch nach CSV-/GA4-Export:

```python
df = df.rename({
    col: col.strip().lower().replace(" ", "_").replace("-", "_")
    for col in df.columns
})
```

Beispiel:

```text
"Session Default Channel Group" -> session_default_channel_group
```

---

## 5. Spalten auswählen: `select`

```python
df.select(["date", "channel", "sessions", "revenue"])
```

Oder mit Expressions:

```python
df.select([
    pl.col("sessions"),
    pl.col("revenue"),
    (pl.col("revenue") / pl.col("sessions")).alias("revenue_per_session")
])
```

| Ausdruck | Bedeutung |
|---|---|
| `pl.col("x")` | Spalte auswählen |
| `.alias("new_name")` | Ergebnis umbenennen |
| `pl.lit(1)` | konstanter Wert |
| `pl.all()` | alle Spalten |
| `pl.exclude("x")` | alle außer bestimmte Spalte |

---

## 6. Neue Spalten erzeugen: `with_columns`

`with_columns()` fügt neue Spalten hinzu oder überschreibt bestehende.

```python
df = df.with_columns([
    (pl.col("revenue") / pl.col("sessions")).alias("revenue_per_session"),
    (pl.col("key_events") / pl.col("sessions")).alias("conversion_rate")
])
```

Mehrere KPI-Spalten:

```python
df = df.with_columns([
    (pl.col("total_revenue") / pl.col("sessions")).alias("revenue_per_session"),
    (pl.col("key_events") / pl.col("sessions")).alias("session_conversion_rate"),
    (pl.col("engaged_sessions") / pl.col("sessions")).alias("engagement_rate_calc")
])
```

Wichtig: In Polars arbeitet man meistens nicht mit `df["x"] = ...`, sondern mit `with_columns()`.

---

## 7. Zeilen filtern: `filter`

```python
df.filter(pl.col("sessions") > 100)
```

Mehrere Bedingungen:

```python
df.filter(
    (pl.col("sessions") > 100) &
    (pl.col("total_revenue") > 0)
)
```

Oder:

```python
df.filter(
    (pl.col("session_default_channel_group") == "Paid Search") |
    (pl.col("session_default_channel_group") == "Paid Social")
)
```

| Operator | Bedeutung |
|---|---|
| `==` | gleich |
| `!=` | ungleich |
| `>` | größer |
| `<` | kleiner |
| `>=` | größer/gleich |
| `<=` | kleiner/gleich |
| `&` | UND |
| `|` | ODER |
| `~` | NICHT |

Interne/botartige Events ausschließen:

```python
df_clean = df.filter(
    (pl.col("internal_traffic") != "yes") &
    (pl.col("bot_suspected") != "yes")
)
```

---

## 8. Sortieren

```python
df.sort("total_revenue", descending=True)
```

Mehrere Spalten:

```python
df.sort(["session_default_channel_group", "total_revenue"], descending=[False, True])
```

---

## 9. Fehlende Werte behandeln

### Null-Werte zählen

```python
df.null_count()
```

### Zeilen mit Nulls entfernen

```python
df.drop_nulls()
```

Nur für bestimmte Spalten:

```python
df.drop_nulls(["sessions", "total_revenue"])
```

### Nulls ersetzen

```python
df = df.with_columns([
    pl.col("total_revenue").fill_null(0),
    pl.col("source_medium").fill_null("(not set)")
])
```

### String-Werte wie `(not set)` prüfen

```python
df.filter(pl.col("source_medium") == "(not set)")
```

---

## 10. Duplikate prüfen und entfernen

### Duplikate anzeigen

```python
df.filter(df.is_duplicated())
```

### Duplikate entfernen

```python
df_unique = df.unique()
```

Duplikate basierend auf bestimmten Spalten:

```python
df_unique = df.unique(subset=["event_id"])
```

Purchase-Deduplizierung:

```python
purchases_deduped = (
    df
    .filter(pl.col("event_name") == "purchase")
    .unique(subset=["transaction_id"])
)
```

| Parameter | Bedeutung |
|---|---|
| `subset` | Spalten, anhand derer Duplikate erkannt werden |
| `keep` | welche Zeile behalten werden soll, z. B. `"first"` oder `"last"` |

---

## 11. Gruppieren und aggregieren: `group_by().agg()`

```python
summary = (
    df.group_by("session_default_channel_group")
    .agg([
        pl.col("sessions").sum().alias("sessions"),
        pl.col("key_events").sum().alias("key_events"),
        pl.col("total_revenue").sum().alias("total_revenue")
    ])
)
```

Danach KPIs berechnen:

```python
summary = summary.with_columns([
    (pl.col("key_events") / pl.col("sessions")).alias("conversion_rate"),
    (pl.col("total_revenue") / pl.col("sessions")).alias("revenue_per_session")
])
```

Mehrere Gruppierungsspalten:

```python
summary = (
    df.group_by(["session_default_channel_group", "device_category"])
    .agg([
        pl.col("sessions").sum().alias("sessions"),
        pl.col("key_events").sum().alias("key_events"),
        pl.col("total_revenue").sum().alias("total_revenue")
    ])
)
```

| Funktion | Bedeutung |
|---|---|
| `.sum()` | Summe |
| `.mean()` | Durchschnitt |
| `.median()` | Median |
| `.min()` | Minimum |
| `.max()` | Maximum |
| `.count()` | Anzahl nicht-null Werte |
| `pl.len()` | Anzahl Zeilen |
| `.n_unique()` | eindeutige Werte |
| `.first()` | erster Wert |
| `.last()` | letzter Wert |

Beispiel:

```python
df.group_by("channel").agg([
    pl.len().alias("rows"),
    pl.col("sessions").sum().alias("sessions"),
    pl.col("total_revenue").sum().alias("revenue"),
    pl.col("landing_page_plus_query_string").n_unique().alias("unique_landing_pages")
])
```

---

## 12. KPIs richtig berechnen

Wichtig: **Rates nach Aggregation berechnen**, nicht Durchschnitt einzelner Zeilenraten nehmen.

Problematisch:

```python
df.group_by("channel").agg(
    pl.col("conversion_rate").mean()
)
```

Besser:

```python
df.group_by("channel").agg([
    pl.col("conversions").sum().alias("conversions"),
    pl.col("sessions").sum().alias("sessions")
]).with_columns(
    (pl.col("conversions") / pl.col("sessions")).alias("conversion_rate")
)
```

Typische Digital-Analytics-KPIs:

```python
summary = summary.with_columns([
    (pl.col("key_events") / pl.col("sessions")).alias("conversion_rate"),
    (pl.col("purchases") / pl.col("sessions")).alias("purchase_rate"),
    (pl.col("total_revenue") / pl.col("sessions")).alias("revenue_per_session"),
    (pl.col("total_revenue") / pl.col("purchases")).alias("aov")
])
```

Schutz gegen Division durch 0:

```python
summary = summary.with_columns([
    pl.when(pl.col("sessions") > 0)
    .then(pl.col("key_events") / pl.col("sessions"))
    .otherwise(None)
    .alias("conversion_rate")
])
```

---

## 13. Bedingungen: `when().then().otherwise()`

Polars-Variante von `IF/ELSE`.

```python
df = df.with_columns([
    pl.when(pl.col("total_revenue") > 0)
    .then(pl.lit("revenue"))
    .otherwise(pl.lit("no_revenue"))
    .alias("revenue_flag")
])
```

Mehrere Bedingungen:

```python
df = df.with_columns([
    pl.when(pl.col("session_default_channel_group") == "Paid Search")
    .then(pl.lit("paid"))
    .when(pl.col("session_default_channel_group") == "Paid Social")
    .then(pl.lit("paid"))
    .otherwise(pl.lit("non_paid"))
    .alias("traffic_type")
])
```

Empfehlungskategorien:

```python
summary = summary.with_columns([
    pl.when((pl.col("ad_spend") > 1000) & (pl.col("roas") < 1))
    .then(pl.lit("High spend, low ROAS"))
    .when(pl.col("roas") >= 4)
    .then(pl.lit("Strong ROAS"))
    .otherwise(pl.lit("Monitor"))
    .alias("recommendation_flag")
])
```

---

## 14. Strings bearbeiten

### Lowercase

```python
df = df.with_columns(
    pl.col("campaign").str.to_lowercase().alias("campaign_clean")
)
```

### Leerzeichen entfernen

```python
df = df.with_columns(
    pl.col("campaign").str.strip_chars().alias("campaign_clean")
)
```

### Ersetzen

```python
df = df.with_columns(
    pl.col("campaign")
    .str.to_lowercase()
    .str.replace_all(" ", "_")
    .alias("campaign_clean")
)
```

### Enthält bestimmtes Muster

```python
df.filter(pl.col("landing_page_plus_query_string").str.contains("product"))
```

### Starts with

```python
df.filter(pl.col("landing_page_plus_query_string").str.starts_with("/product"))
```

Seitentyp ableiten:

```python
df = df.with_columns([
    pl.when(pl.col("landing_page_plus_query_string").str.starts_with("/product"))
    .then(pl.lit("product"))
    .when(pl.col("landing_page_plus_query_string").str.starts_with("/category"))
    .then(pl.lit("category"))
    .when(pl.col("landing_page_plus_query_string").str.starts_with("/blog"))
    .then(pl.lit("blog"))
    .otherwise(pl.lit("other"))
    .alias("page_type_simple")
])
```

---

## 15. Datumsfunktionen

GA4-Datum oft als String:

```text
20260417
```

Umwandeln:

```python
df = df.with_columns(
    pl.col("date").str.strptime(pl.Date, "%Y%m%d").alias("date_parsed")
)
```

Bei `event_date`:

```python
df = df.with_columns(
    pl.col("event_date").str.strptime(pl.Date, "%Y%m%d").alias("event_date_parsed")
)
```

Bei normalem Format:

```python
df = df.with_columns(
    pl.col("date").str.strptime(pl.Date, "%Y-%m-%d").alias("date_parsed")
)
```

Datumskomponenten:

```python
df = df.with_columns([
    pl.col("date_parsed").dt.year().alias("year"),
    pl.col("date_parsed").dt.month().alias("month"),
    pl.col("date_parsed").dt.week().alias("week"),
    pl.col("date_parsed").dt.weekday().alias("weekday")
])
```

Monatliche Aggregation:

```python
monthly = (
    df.with_columns(
        pl.col("date_parsed").dt.truncate("1mo").alias("month")
    )
    .group_by("month")
    .agg([
        pl.col("sessions").sum().alias("sessions"),
        pl.col("total_revenue").sum().alias("revenue")
    ])
    .sort("month")
)
```

---

## 16. Joins

### Einfacher Left Join

```python
joined = ga4_df.join(
    cost_df,
    on=["date", "source_medium"],
    how="left"
)
```

### Join über eine Spalte

```python
joined = ga4_df.join(
    margin_df,
    on="product_category",
    how="left"
)
```

### Join mit unterschiedlichen Spaltennamen

```python
joined = ga4_df.join(
    metadata_df,
    left_on="landing_page_plus_query_string",
    right_on="page_path",
    how="left"
)
```

| Parameter | Bedeutung |
|---|---|
| `on` | gemeinsame Join-Spalte(n) |
| `left_on` | Join-Spalte links |
| `right_on` | Join-Spalte rechts |
| `how="left"` | alle Zeilen aus linkem DataFrame behalten |
| `how="inner"` | nur passende Zeilen behalten |
| `how="outer"` | alles aus beiden behalten |
| `how="anti"` | nur nicht passende linke Zeilen |
| `how="semi"` | linke Zeilen, die Match haben |

### Join-Qualität prüfen

Nicht gematchte Zeilen nach Left Join:

```python
joined.filter(pl.col("average_margin_rate").is_null())
```

Anti-Join:

```python
unmatched = ga4_df.join(
    margin_df,
    on="product_category",
    how="anti"
)
```

Semi-Join:

```python
matched_only = ga4_df.join(
    margin_df,
    on="product_category",
    how="semi"
)
```

---

## 17. Zeitabhängige Joins / Gültigkeitslogik

Wenn Margin-Daten `valid_from` und `valid_to` haben:

```python
margin_df = margin_df.with_columns([
    pl.col("valid_from").str.strptime(pl.Date, "%Y-%m-%d"),
    pl.col("valid_to").str.strptime(pl.Date, "%Y-%m-%d")
])

ga4_df = ga4_df.with_columns(
    pl.col("event_date").str.strptime(pl.Date, "%Y%m%d").alias("event_date_parsed")
)
```

Dann erst joinen:

```python
joined = ga4_df.join(
    margin_df,
    on="product_category",
    how="left"
)
```

Dann gültige Margen filtern:

```python
joined_valid = joined.filter(
    (pl.col("event_date_parsed") >= pl.col("valid_from")) &
    (pl.col("event_date_parsed") <= pl.col("valid_to"))
)
```

Prüfen, ob Join Zeilen vervielfacht:

```python
joined.group_by("event_id").agg(
    pl.len().alias("rows_after_join")
).filter(pl.col("rows_after_join") > 1)
```

---

## 18. Pivot-Tabellen

```python
pivot = df.pivot(
    values="sessions",
    index="session_default_channel_group",
    columns="device_category",
    aggregate_function="sum"
)
```

Revenue-Pivot:

```python
pivot_revenue = df.pivot(
    values="total_revenue",
    index="session_default_channel_group",
    columns="device_category",
    aggregate_function="sum"
)
```

| Parameter | Bedeutung |
|---|---|
| `values` | Metrik-Spalte |
| `index` | Zeilen-Dimension |
| `columns` | Spalten-Dimension |
| `aggregate_function` | z. B. `"sum"`, `"mean"`, `"count"` |

---

## 19. Window Functions: `.over()`

### Anteil am Channel-Revenue

```python
df = df.with_columns([
    (
        pl.col("total_revenue") /
        pl.col("total_revenue").sum().over("session_default_channel_group")
    ).alias("share_of_channel_revenue")
])
```

### Rank innerhalb Channel

```python
df = df.with_columns([
    pl.col("total_revenue")
    .rank(descending=True)
    .over("session_default_channel_group")
    .alias("revenue_rank_in_channel")
])
```

---

## 20. LazyFrames

Eager:

```python
df = pl.read_csv("data.csv")
```

Lazy:

```python
lf = pl.scan_csv("data.csv")
```

Lazy Query:

```python
result = (
    lf.filter(pl.col("sessions") > 100)
    .group_by("session_default_channel_group")
    .agg([
        pl.col("sessions").sum().alias("sessions"),
        pl.col("total_revenue").sum().alias("revenue")
    ])
    .collect()
)
```

| Begriff | Bedeutung |
|---|---|
| `DataFrame` | wird direkt ausgeführt |
| `LazyFrame` | wird erst bei `.collect()` ausgeführt |
| `scan_csv()` | Lazy CSV einlesen |
| `collect()` | Query tatsächlich ausführen |

Für einen Bewerbertag reicht meistens `DataFrame`. Lazy ist nützlich bei größeren Daten oder sauber strukturierten Pipelines.

---

## 21. SQL mit Polars

```python
ctx = pl.SQLContext()
ctx.register("ga4", df)
```

Query:

```python
result = ctx.execute("""
    SELECT
        session_default_channel_group,
        SUM(sessions) AS sessions,
        SUM(total_revenue) AS revenue
    FROM ga4
    GROUP BY session_default_channel_group
    ORDER BY revenue DESC
""", eager=True)
```

Wichtige Funktionen:

```python
ctx = pl.SQLContext()
ctx.register("table_name", df)
ctx.execute("SELECT * FROM table_name LIMIT 10", eager=True)
```

Direkt auf einem DataFrame:

```python
df.sql("""
    SELECT
        session_default_channel_group,
        SUM(sessions) AS sessions
    FROM self
    GROUP BY session_default_channel_group
""")
```

---

## 22. Export

### CSV

```python
df.write_csv("output.csv")
```

### Excel

```python
df.write_excel("output.xlsx")
```

Falls Excel-Export Probleme macht:

```python
df.to_pandas().to_excel("output.xlsx", index=False)
```

### Parquet

```python
df.write_parquet("output.parquet")
```

Parquet ist gut für große Daten und saubere Datentypen.

---

# 23. Typische GA4-Analysen mit Polars

## Channel Performance

```python
channel_summary = (
    df.group_by("session_default_channel_group")
    .agg([
        pl.col("sessions").sum().alias("sessions"),
        pl.col("active_users").sum().alias("active_users"),
        pl.col("engaged_sessions").sum().alias("engaged_sessions"),
        pl.col("key_events").sum().alias("key_events"),
        pl.col("purchases").sum().alias("purchases"),
        pl.col("total_revenue").sum().alias("revenue")
    ])
    .with_columns([
        (pl.col("engaged_sessions") / pl.col("sessions")).alias("engagement_rate"),
        (pl.col("key_events") / pl.col("sessions")).alias("key_event_rate"),
        (pl.col("purchases") / pl.col("sessions")).alias("purchase_rate"),
        (pl.col("revenue") / pl.col("sessions")).alias("revenue_per_session"),
        (pl.col("revenue") / pl.col("purchases")).alias("aov")
    ])
    .sort("revenue", descending=True)
)
```

---

## Landing Page Performance

```python
landing_summary = (
    df.group_by("landing_page_plus_query_string")
    .agg([
        pl.col("sessions").sum().alias("sessions"),
        pl.col("engaged_sessions").sum().alias("engaged_sessions"),
        pl.col("key_events").sum().alias("key_events"),
        pl.col("purchases").sum().alias("purchases"),
        pl.col("total_revenue").sum().alias("revenue")
    ])
    .with_columns([
        (pl.col("engaged_sessions") / pl.col("sessions")).alias("engagement_rate"),
        (pl.col("key_events") / pl.col("sessions")).alias("key_event_rate"),
        (pl.col("purchases") / pl.col("sessions")).alias("purchase_rate"),
        (pl.col("revenue") / pl.col("sessions")).alias("revenue_per_session")
    ])
    .sort("sessions", descending=True)
)
```

---

## Device Performance

```python
device_summary = (
    df.group_by("device_category")
    .agg([
        pl.col("sessions").sum().alias("sessions"),
        pl.col("key_events").sum().alias("key_events"),
        pl.col("purchases").sum().alias("purchases"),
        pl.col("total_revenue").sum().alias("revenue")
    ])
    .with_columns([
        (pl.col("key_events") / pl.col("sessions")).alias("key_event_rate"),
        (pl.col("purchases") / pl.col("sessions")).alias("purchase_rate"),
        (pl.col("revenue") / pl.col("sessions")).alias("revenue_per_session")
    ])
    .sort("revenue", descending=True)
)
```

---

## Event-Level-GA4: Sessions, Purchases, Revenue

Wenn jede Zeile ein Event ist:

### Sessions zählen

```python
sessions = (
    df.filter(pl.col("event_name") == "session_start")
    .group_by("session_default_channel_group")
    .agg([
        pl.col("ga_session_id").n_unique().alias("sessions"),
        pl.col("user_pseudo_id").n_unique().alias("users")
    ])
)
```

### Purchases deduplizieren

```python
purchases = (
    df.filter(pl.col("event_name") == "purchase")
    .unique(subset=["transaction_id"])
)
```

### Channel Revenue

```python
revenue_by_channel = (
    purchases.group_by("session_default_channel_group")
    .agg([
        pl.col("transaction_id").n_unique().alias("purchases"),
        pl.col("purchase_revenue").sum().alias("gross_revenue")
    ])
    .sort("gross_revenue", descending=True)
)
```

### Refunds berücksichtigen

```python
net_revenue = (
    df.filter(pl.col("event_name").is_in(["purchase", "refund"]))
    .group_by("session_default_channel_group")
    .agg([
        pl.col("purchase_revenue").sum().alias("net_revenue")
    ])
)
```

---

## 24. Profitabilität nach Join mit Margin-Daten

```python
joined = ga4_df.join(
    margin_df,
    on="product_category",
    how="left"
)
```

Profit-KPIs:

```python
joined = joined.with_columns([
    (pl.col("purchase_revenue") * pl.col("average_margin_rate")).alias("estimated_gross_profit"),
    (
        pl.col("purchase_revenue") *
        pl.col("estimated_return_rate")
    ).alias("expected_return_value"),
    (
        pl.col("shipping_cost_per_order") +
        pl.col("handling_cost_per_order")
    ).alias("fulfillment_cost_per_order")
])
```

Contribution Profit:

```python
joined = joined.with_columns([
    (
        pl.col("estimated_gross_profit")
        - pl.col("expected_return_value")
        - pl.col("fulfillment_cost_per_order")
    ).alias("estimated_contribution_profit")
])
```

---

## 25. Join mit Cost-Daten: ROAS / CPA

```python
joined = ga4_df.join(
    cost_df,
    on=["date", "source_medium"],
    how="left"
)
```

KPIs:

```python
joined = joined.with_columns([
    (pl.col("ad_spend") / pl.col("ad_clicks")).alias("cpc"),
    (pl.col("ad_spend") / pl.col("sessions")).alias("cost_per_session"),
    (pl.col("ad_spend") / pl.col("key_events")).alias("cost_per_key_event"),
    (pl.col("total_revenue") / pl.col("ad_spend")).alias("roas")
])
```

Mit Schutz gegen Division durch 0:

```python
joined = joined.with_columns([
    pl.when(pl.col("ad_spend") > 0)
    .then(pl.col("total_revenue") / pl.col("ad_spend"))
    .otherwise(None)
    .alias("roas")
])
```

---

# 26. Häufige Fehler in Polars

## Fehler 1: pandas-Syntax verwenden

Nicht:

```python
df["roas"] = df["revenue"] / df["spend"]
```

Besser:

```python
df = df.with_columns(
    (pl.col("revenue") / pl.col("spend")).alias("roas")
)
```

---

## Fehler 2: Aggregierte KPIs falsch mitteln

Nicht:

```python
df.group_by("channel").agg(pl.col("conversion_rate").mean())
```

Besser:

```python
df.group_by("channel").agg([
    pl.col("conversions").sum().alias("conversions"),
    pl.col("sessions").sum().alias("sessions")
]).with_columns(
    (pl.col("conversions") / pl.col("sessions")).alias("conversion_rate")
)
```

---

## Fehler 3: Nach Join Zeilenvervielfachung übersehen

Prüfen:

```python
joined.group_by("event_id").agg(
    pl.len().alias("rows")
).filter(pl.col("rows") > 1)
```

---

## Fehler 4: Nulls nach Join ignorieren

```python
joined.null_count()
```

Oder gezielt:

```python
joined.filter(pl.col("average_margin_rate").is_null())
```

---

# 27. Assessment-Center-Minimalworkflow

Wenn du in 60–90 Minuten einen Datensatz bekommst:

```python
import polars as pl

df = pl.read_csv("data.csv", try_parse_dates=True)

df.head()
df.shape
df.schema
df.null_count()
```

Spaltennamen cleanen:

```python
df = df.rename({
    col: col.strip().lower().replace(" ", "_").replace("-", "_")
    for col in df.columns
})
```

Datenqualität:

```python
df.null_count()
df.filter(df.is_duplicated())
```

Hauptaggregation:

```python
summary = (
    df.group_by("session_default_channel_group")
    .agg([
        pl.col("sessions").sum().alias("sessions"),
        pl.col("engaged_sessions").sum().alias("engaged_sessions"),
        pl.col("key_events").sum().alias("key_events"),
        pl.col("purchases").sum().alias("purchases"),
        pl.col("total_revenue").sum().alias("revenue")
    ])
    .with_columns([
        (pl.col("engaged_sessions") / pl.col("sessions")).alias("engagement_rate"),
        (pl.col("key_events") / pl.col("sessions")).alias("key_event_rate"),
        (pl.col("purchases") / pl.col("sessions")).alias("purchase_rate"),
        (pl.col("revenue") / pl.col("sessions")).alias("revenue_per_session"),
        (pl.col("revenue") / pl.col("purchases")).alias("aov")
    ])
    .sort("revenue", descending=True)
)

summary
```

Interpretationsflags:

```python
summary = summary.with_columns([
    pl.when((pl.col("sessions") > 1000) & (pl.col("purchase_rate") < 0.01))
    .then(pl.lit("High traffic, low purchase rate"))
    .when(pl.col("revenue_per_session") > pl.col("revenue_per_session").median())
    .then(pl.lit("Strong revenue efficiency"))
    .otherwise(pl.lit("Monitor"))
    .alias("interpretation_flag")
])
```

---

# 28. Wichtigste Funktionen als Kurzliste

| Aufgabe | Polars-Funktion |
|---|---|
| CSV laden | `pl.read_csv()` |
| Lazy CSV laden | `pl.scan_csv()` |
| erste Zeilen | `df.head()` |
| Schema prüfen | `df.schema` |
| Nulls zählen | `df.null_count()` |
| Spalten auswählen | `df.select()` |
| neue Spalten | `df.with_columns()` |
| filtern | `df.filter()` |
| sortieren | `df.sort()` |
| gruppieren | `df.group_by().agg()` |
| joinen | `df.join()` |
| Duplikate entfernen | `df.unique()` |
| Nulls ersetzen | `fill_null()` |
| Bedingungen | `pl.when().then().otherwise()` |
| Strings bearbeiten | `.str.to_lowercase()`, `.str.replace_all()` |
| Datum parsen | `.str.strptime(pl.Date, "...")` |
| Datum extrahieren | `.dt.year()`, `.dt.month()`, `.dt.week()` |
| Pivot | `df.pivot()` |
| SQL | `pl.SQLContext()` |
| CSV schreiben | `df.write_csv()` |
| Excel schreiben | `df.write_excel()` |
| pandas-Konvertierung | `df.to_pandas()` |

---

# 29. Merksatz für den Bewerbertag

> Ich würde zuerst Datenqualität, Datentypen und Join-Keys prüfen. Danach aggregiere ich die wichtigsten KPIs auf der passenden Ebene, berechne Rates erst nach der Aggregation und leite daraus priorisierte Handlungsempfehlungen ab.

Das ist genau die Denkweise, die bei Digital Analytics gut wirkt:  
**nicht nur Code schreiben, sondern Daten sauber in Business-Entscheidungen übersetzen.**
