# KPI-Interpretationshilfe für Digital Analytics & Performance Marketing

**Kontext:** Diese Tabelle ist als pragmatischer Lernzettel für Digital-Analytics-/GA4-/Performance-Marketing-Cases gedacht.  
Die Werte sind **generische Orientierungswerte**, vor allem für **E-Commerce / Online-Shops / Performance Marketing**. Sie sind keine harten Regeln.

> Wichtig: Benchmarks hängen stark ab von Branche, Preisniveau, Produktkomplexität, Kanal, Attribution, Gerät, Zielgruppe, Marge und Trackingqualität. Im Case solltest du daher immer sagen:  
> **„Ich würde diese Werte als erste Plausibilisierung nutzen und anschließend gegen historische Werte, Kanalziele und Margen prüfen.“**

---

## 1. Acquisition & Paid Media KPIs

| KPI / Metrik | Formel | Zu niedrig / kritisch | Akzeptabler Bereich | Herausragend | Interpretation / typische Ursache |
|---|---:|---:|---:|---:|---|
| **CTR – Click-Through Rate** | Clicks / Impressions | Search: < 2 %; Social: < 0,7 % | Search: 2–5 %; Social: 0,7–1,5 % | Search: > 5–8 %; Social: > 1,5–2,5 % | Niedrige CTR kann auf schwaches Creative, unpassende Zielgruppe oder irrelevante Keywords hinweisen. |
| **CPC – Cost per Click** | Spend / Clicks | „Zu hoch“ nur relativ bewertbar; kritisch, wenn CPC CPA/ROAS-Ziele unmöglich macht | E-Commerce grob: 0,30–1,50 € je nach Kanal | Niedrig bei gleichzeitig guter Conversion Rate | CPC allein ist kein Qualitätsmaß. Ein hoher CPC kann okay sein, wenn Conversion Rate und AOV hoch sind. |
| **CPM – Cost per Mille** | Spend / Impressions × 1000 | Kritisch, wenn hoch und CTR niedrig | Sehr kanalabhängig; grob 3–15 € | Niedrig bei guter Reichweite und guter CTR | Wichtig für Awareness. Hoher CPM + niedrige CTR = Creative-/Targeting-Problem. |
| **Cost per Session** | Spend / Sessions | Kritisch, wenn stark über Revenue per Session | Sollte unter Revenue per Session bzw. erwarteter Marge liegen | Sehr niedrig bei stabiler Traffic-Qualität | Hilfreich, wenn Clicks und Sessions stark voneinander abweichen. |
| **Impression Share** | eigene Impressions / mögliche Impressions | < 40 % bei wichtigen Brand-/Search-Kampagnen | 40–70 % | > 70–90 % | Relevant bei Google Ads. Niedrig kann Budget- oder Ad-Rank-Limit bedeuten. |
| **Frequency** | Impressions / Reach | < 1,2 bei Awareness oft zu wenig Kontakt | 1,5–4 je nach Ziel | 2–3 bei Awareness oft stark | Zu hohe Frequency kann Ad Fatigue erzeugen. Social Retargeting kann bewusst höher sein. |
| **Reach** | erreichte Nutzer | Nicht absolut bewertbar | Gegen Zielgruppe / Budget bewerten | Hohe Zielgruppenabdeckung bei akzeptabler Frequency | Reach ohne Engagement/Conversion ist nur begrenzt aussagekräftig. |
| **New Users Share** | New Users / Users | < 20 % bei Prospecting kritisch | 30–70 % je nach Kanal | > 70 % bei Awareness/Prospecting | Niedrig kann bedeuten: Kanal erreicht überwiegend bestehende Nutzer. |

---

## 2. GA4 Engagement & Website Quality KPIs

| KPI / Metrik | Formel | Zu niedrig / kritisch | Akzeptabler Bereich | Herausragend | Interpretation / typische Ursache |
|---|---:|---:|---:|---:|---|
| **Engagement Rate** | Engaged Sessions / Sessions | < 45–50 % | 50–70 % | > 70–80 % | Niedrig kann auf falsche Traffic-Erwartung, schwache Landingpage oder technische Probleme hinweisen. |
| **Bounce Rate GA4** | 1 − Engagement Rate | > 55–60 % kritisch für Shop-/Produktseiten | 30–50 % | < 30–35 % | Hoher Bounce ist bei Blog/FAQ nicht immer schlecht, bei Produkt-/Checkout-Seiten aber kritisch. |
| **Average Engagement Time** | Engagement Time / Users oder Sessions | < 20–30 Sek. bei Content/Produktseiten kritisch | 30–90 Sek. | > 90–120 Sek. | Bei Landingpages kann kürzere Zeit okay sein, wenn Conversion hoch ist. |
| **Views per Session** | Views / Sessions | < 1,2 kann sehr oberflächlichen Traffic zeigen | 1,5–3 | > 3 bei Shop-/Content-Browsing | Zu hoch kann auch Orientierungslosigkeit bedeuten, wenn Conversion niedrig bleibt. |
| **Events per Session** | Event Count / Sessions | < 2 bei interaktiven Seiten niedrig | 2–6 | > 6 | Sehr hohe Werte können auch Bot-/Tracking-Duplikate sein. |
| **Scroll Rate** | Scroll Events / Sessions | < 30 % bei Content kritisch | 30–60 % | > 60–70 % | Für Blog/Content wichtig; für Checkout weniger zentral. |
| **Internal Site Search Rate** | Search Events / Sessions | Sehr niedrig kann fehlendes Tracking bedeuten | 5–20 % je nach Shop | Nicht automatisch „besser“ | Hohe Suchrate kann hohes Intent zeigen, aber auch schlechte Navigation. |
| **404 / Error Page Rate** | Error Page Views / Page Views | > 1–2 % kritisch | < 1 % | nahe 0 % | Technisches Hygiene-Signal. Bei Kampagnen-Landingpages besonders wichtig. |

---

## 3. E-Commerce Funnel KPIs

| KPI / Metrik | Formel | Zu niedrig / kritisch | Akzeptabler Bereich | Herausragend | Interpretation / typische Ursache |
|---|---:|---:|---:|---:|---|
| **Product View Rate** | Product Views / Sessions | < 30 % bei Shop-Traffic kritisch | 30–70 % | > 70 % | Niedrig kann auf falschen Traffic oder schwache Navigation hinweisen. |
| **Add-to-Cart Rate** | Add to Cart / Sessions oder Product Views | < 4–5 % kritisch | 5–10 % | > 10–12 % | Niedrig: Produktseite, Preis, Trust, Verfügbarkeit oder Traffic-Match prüfen. |
| **Begin Checkout Rate** | Begin Checkout / Add to Cart | < 30–35 % kritisch | 35–65 % | > 65–75 % | Niedrig: Warenkorb, Versandkosten, Lieferzeit, Coupon-Friktion prüfen. |
| **Checkout-to-Purchase Rate** | Purchases / Begin Checkout | < 30–40 % kritisch | 40–65 % | > 65–75 % | Niedrig: Payment, Trust, technische Fehler, Pflichtkonto, Versandkosten prüfen. |
| **Cart Abandonment Rate** | 1 − Purchases / Add to Cart | > 80 % kritisch | 60–75 % | < 50–60 % | Im E-Commerce oft hoch. Trotzdem wichtigster Hebel für Checkout-/Warenkorboptimierung. |
| **Purchase Conversion Rate** | Purchases / Sessions | < 1 % meist schwach für Shop-Traffic | 1–3 % | > 3–5 % | Stark abhängig von Branche, Gerät und Traffic. Desktop meist höher als Mobile. |
| **Key Event Rate / Conversion Rate** | Key Events / Sessions | < 1 % bei klarer Lead-/Shop-Intention schwach | 1–5 % | > 5–8 % | Bei Leads oft höher als bei Käufen. Definition der Key Events prüfen. |
| **Micro Conversion Rate** | Micro Events / Sessions | Nicht pauschal bewertbar | Trend-/Segmentvergleich nutzen | Steigend bei späterer Conversion-Korrelation | Beispiel: Newsletter Signup, Product Save, Video View. Gut als Frühindikator. |

---

## 4. Revenue, Profitability & Business KPIs

| KPI / Metrik | Formel | Zu niedrig / kritisch | Akzeptabler Bereich | Herausragend | Interpretation / typische Ursache |
|---|---:|---:|---:|---:|---|
| **Revenue** | Summe Umsatz | Nicht absolut bewertbar | Gegen Vorperiode/Ziel bewerten | Wachstum bei stabiler Effizienz | Umsatz allein kann durch hohen Spend erkauft sein. Immer mit Kosten/Marge betrachten. |
| **Revenue per Session** | Revenue / Sessions | < Cost per Session oder unter historischem Niveau kritisch | Stark shopabhängig | Hoch und stabil über Kanäle hinweg | Sehr hilfreich zum Vergleich von Traffic-Qualität. |
| **AOV – Average Order Value** | Revenue / Purchases | Kritisch, wenn unter Profitabilitätsschwelle | Stark produktabhängig | Hoch bei stabiler Conversion Rate | Hoher AOV kann niedrige CVR ausgleichen. |
| **CPA / CPO** | Spend / Conversions oder Orders | Kritisch, wenn über erlaubtem Ziel-CPA | Unter Ziel-CPA | Deutlich unter Ziel-CPA bei Volumen | Ziel-CPA muss aus Marge, AOV und Wiederkaufrate abgeleitet werden. |
| **ROAS** | Revenue / Spend | < 1: Umsatz kleiner als Spend; meist kritisch | 2–4 oft brauchbar | > 4–6 stark, abhängig von Marge | ROAS ohne Marge kann täuschen. Bei niedriger Marge braucht man höheren ROAS. |
| **MER – Marketing Efficiency Ratio** | Total Revenue / Total Marketing Spend | < 2 oft kritisch | 3–5 | > 5–7 | Gesamtblick über alle Marketingkosten; weniger anfällig als Kanal-ROAS. |
| **Gross Profit** | Revenue × Margin Rate | Kritisch, wenn trotz Umsatz niedrig | Positiv und wachsend | Stark wachsend bei stabiler Retourenquote | Wichtiger als Umsatz, wenn Margen sehr unterschiedlich sind. |
| **Contribution Profit** | Gross Profit − Ad Spend − Fulfillment − Returns | Negativ kritisch | Positiv | Positiv und skalierbar | Beste vereinfachte Business-KPI im Performance-Marketing. |
| **Return Rate** | Returns / Purchases | > 15–25 % je nach Produkt kritisch | 5–15 % | < 5 % | Mode/Schuhe oft höher. Muss in Profitabilität einbezogen werden. |
| **Refund-adjusted Revenue** | Revenue − Refunds | Stark unter Gross Revenue kritisch | kleine Differenz zu Gross Revenue | stabil und planbar | Hohe Differenz kann Qualitäts-, Größen- oder Erwartungsproblem zeigen. |

---

## 5. Channel- und Segmentvergleich

| KPI / Metrik | Formel | Zu niedrig / kritisch | Akzeptabler Bereich | Herausragend | Interpretation / typische Ursache |
|---|---:|---:|---:|---:|---|
| **Paid Search CVR** | Purchases / Sessions aus Paid Search | < 1,5 % oft schwach | 2–5 % | > 5–8 % | Search hat meist höheren Intent als Social. |
| **Paid Social CVR** | Purchases / Sessions aus Paid Social | < 0,5–1 % | 1–2,5 % | > 2,5–4 % | Social ist oft stärker für Demand Generation, nicht nur Last Click. |
| **Email CVR** | Purchases / Sessions aus Email | < 2 % schwach | 3–8 % | > 8–12 % | Email hat oft hohe Intent-/Bestandskundenqualität. |
| **Organic Search CVR** | Purchases / Sessions aus Organic | < 1 % kritisch bei Produktseiten | 1,5–4 % | > 4–6 % | Blog-Traffic konvertiert oft niedriger als Produkt-/Kategorie-SEO. |
| **Direct CVR** | Purchases / Sessions aus Direct | < 1 % auffällig | 1,5–4 % | > 4–6 % | Direct kann Brand-Stärke zeigen, aber auch Attribution-Lücken enthalten. |
| **Mobile CVR** | Mobile Purchases / Mobile Sessions | < 0,8–1 % kritisch | 1–2,5 % | > 3–4 % | Mobile ist häufig niedriger als Desktop. UX, Ladezeit und Payment prüfen. |
| **Desktop CVR** | Desktop Purchases / Desktop Sessions | < 1,5 % schwach | 2–4 % | > 5–6 % | Desktop hat häufig bessere Kaufabschlussrate. |
| **Tablet CVR** | Tablet Purchases / Tablet Sessions | Nicht pauschal | meist kleineres Sample | Vorsichtig interpretieren | Wegen kleiner Fallzahl nicht überinterpretieren. |

---

## 6. Data Quality & Tracking KPIs

| KPI / Metrik | Formel | Zu niedrig / kritisch | Akzeptabler Bereich | Herausragend | Interpretation / typische Ursache |
|---|---:|---:|---:|---:|---|
| **Missing Value Rate** | Missing Values / Rows | > 5–10 % kritisch bei Kernfeldern | < 5 % | < 1 % | Für Join-Keys, Revenue, Sessions, Source/Medium besonders kritisch. |
| **Duplicate Transaction Rate** | Duplicate Transaction IDs / Transactions | > 0,5–1 % kritisch | < 0,5 % | 0 % | Doppelte Purchases können Revenue stark verzerren. |
| **Unassigned Traffic Share** | Unassigned Sessions / Sessions | > 10–15 % kritisch | < 10 % | < 3–5 % | UTM-/Consent-/Tagging-Problem möglich. |
| **(not set) Source/Medium Share** | `(not set)` Sessions / Sessions | > 5–10 % kritisch | < 5 % | < 1–2 % | Häufig Tracking- oder Consent-/Attributionsthema. |
| **Self-Referral Share** | Self-referral Sessions / Sessions | > 1–2 % kritisch | < 1 % | 0 % | Eigene Domain als Referral kann Sessions/Attribution brechen. |
| **Event Inflation Ratio** | Event Count / Sessions | Sehr hoch im Vergleich zu Baseline | gegen Baseline bewerten | stabil und erklärbar | Sprunghafter Anstieg kann doppeltes Tagging oder Bot-Traffic zeigen. |
| **Bot/Internal Traffic Share** | Bot/Internal Sessions / Sessions | > 1–3 % auffällig | < 1 % | nahe 0 % | Bei kleinen Datenmengen können wenige Bots KPIs stark verzerren. |
| **Join Match Rate** | Matched Rows / Total Rows | < 90–95 % kritisch bei Stammdatenjoins | 95–99 % | > 99 % | Schlechte Match Rate deutet auf Mapping-, Schreibweisen- oder Datumsprobleme hin. |
| **Currency Mismatch Rate** | Currency mismatches / Transactions | > 0 % prüfpflichtig | 0 % oder kontrolliert gemappt | 0 % | Revenue/Margin/Spend müssen in gemeinsamer Währung verglichen werden. |

---

## 7. Reporting- und Visualisierungsmetriken

| KPI / Metrik | Formel | Zu niedrig / kritisch | Akzeptabler Bereich | Herausragend | Interpretation / typische Ursache |
|---|---:|---:|---:|---:|---|
| **Top Channel Revenue Share** | Revenue Top Channel / Total Revenue | > 70 % kann Klumpenrisiko sein | 30–60 % | diversifiziert + effizient | Zu starke Abhängigkeit von einem Kanal kann riskant sein. |
| **Top Campaign Spend Share** | Spend Top Campaign / Total Spend | > 50 % riskant, wenn Performance schwach | 20–40 % | Budget konzentriert auf Gewinner | Konzentration ist gut, wenn Effizienz stimmt. |
| **Revenue Concentration** | Top 3 Pages Revenue / Total Revenue | Sehr hoch kann abhängig machen | Kontextabhängig | hoch bei stabilen Top-Seiten | Hilft, Fokus für CRO und QA zu setzen. |
| **Sample Size** | Sessions/Users pro Segment | < 100 Sessions kaum belastbar | 100–1000 Sessions vorsichtig | > 1000 Sessions robuster | Kleine Segmente nicht überinterpretieren. |
| **Trend Stability** | KPI-Schwankung über Zeit | starke Sprünge ohne Erklärung kritisch | leichte Schwankungen normal | stabiler Trend + erklärbare Peaks | Sprünge können Kampagnen, Trackingänderungen oder Saisonalität sein. |

---

## 8. A/B-Test-KPIs

| KPI / Metrik | Formel | Zu niedrig / kritisch | Akzeptabler Bereich | Herausragend | Interpretation / typische Ursache |
|---|---:|---:|---:|---:|---|
| **Conversion Rate pro Variante** | Conversions / Sessions je Variante | Wenn Variante B niedriger als A | kleine Unterschiede prüfen | klarer Lift bei ausreichendem Sample | Immer Signifikanz und Business-Relevanz prüfen. |
| **Absolute Lift** | CVR_B − CVR_A | negativ kritisch | 0–1 Prozentpunkte je nach Baseline | > 1–3 Prozentpunkte bei Shop-CVR oft stark | Absolute Veränderung ist oft verständlicher als relativer Lift. |
| **Relative Lift** | (CVR_B − CVR_A) / CVR_A | negativ kritisch | 5–15 % | > 15–30 % | Kann bei kleinen Baselines groß wirken. Immer mit absolutem Lift zeigen. |
| **p-Wert** | statistischer Test | > 0,05: nicht signifikant | < 0,05 üblich | < 0,01 stark | p-Wert zeigt Unsicherheit, nicht Business-Wert. |
| **Confidence Interval** | Intervall des Effekts | umfasst 0 = unsicher | eng genug für Entscheidung | klar positiv und eng | Breite Intervalle deuten auf zu wenig Daten hin. |
| **Minimum Detectable Effect** | kleinster nachweisbarer Effekt | zu groß = Test zu schwach | an Business-Ziel angepasst | klein genug für relevante Effekte | Wichtig für Testplanung. |
| **Test Duration** | Laufzeit | < 1 kompletter Wochenzyklus riskant | 1–2 Wochen oft Mindestmaß | mehrere Zyklen bei stabiler Verteilung | Wochentage/Saisonalität beachten. |

---

## 9. Schnelle Interpretationslogik im Case

Wenn du eine Tabelle mit KPIs bekommst, kannst du so argumentieren:

### Schritt 1: Datenqualität prüfen

- Gibt es fehlende Werte in Kernspalten?
- Gibt es Duplikate?
- Gibt es `(not set)`, `Unassigned`, Self-Referrals?
- Stimmen Datentypen, Währungen und Join-Keys?

### Schritt 2: Volumen und Effizienz trennen

- Volumen: Sessions, Users, Revenue, Purchases
- Effizienz: CVR, CPA, ROAS, Revenue per Session, Contribution Profit

### Schritt 3: Funnel-Bruch erkennen

- Hohe Sessions, niedrige Product Views → Traffic-/Landingpage-Problem
- Viele Product Views, niedrige Add-to-Cart Rate → Produktseite/Preis/Trust
- Viele Add-to-Carts, niedriger Checkout Start → Warenkorb/Versandkosten
- Viele Checkouts, wenige Purchases → Payment/UX/Trust/technischer Fehler

### Schritt 4: Empfehlung ableiten

Beispiele:

| Muster | Mögliche Interpretation | Empfehlung |
|---|---|---|
| Hoher Spend, niedriger ROAS | Budget wird ineffizient eingesetzt | Kampagne prüfen, Budget reduzieren oder Targeting/Creative anpassen |
| Hohe CTR, niedrige CVR | Anzeige zieht Klicks, aber Landingpage überzeugt nicht | Landingpage, Erwartungsfit, Angebot prüfen |
| Niedrige CTR, gute CVR | Guter Traffic, aber zu wenig Klickvolumen | Creative/Keyword/Targeting optimieren und ggf. skalieren |
| Hohe Sessions, niedrige Engagement Rate | Traffic passt nicht oder Seite lädt schlecht | Kanalqualität, Page Speed, Mobile UX prüfen |
| Email mit hoher CVR und niedrigem Spend | Bestandskundenkanal sehr effizient | CRM/Retention ausbauen |
| Paid Social mit viel Traffic und wenig Käufen | Awareness/Prospecting statt Last-Click-Umsatz | Micro-Conversions und Assisted Value prüfen |
| Hoher Umsatz, niedriger Profit | Marge/Retouren/Fulfillment fressen Umsatz auf | Contribution Profit statt Revenue optimieren |

---

## 10. Kompakter Merksatz

> **Ein KPI ist nie isoliert gut oder schlecht. Entscheidend ist die Kombination aus Ziel, Funnel-Stufe, Kanal, Kosten, Marge und Datenqualität.**

Für den Bewerbertag wirkt besonders stark:

> **„Ich würde zuerst die Datenqualität prüfen, dann Volumen- und Effizienzmetriken trennen, anschließend Funnel-Brüche identifizieren und daraus priorisierte Maßnahmen ableiten.“**

---

## Quellen / Benchmark-Hinweis

Diese Orientierungswerte sind aus gängigen E-Commerce- und Digital-Marketing-Benchmark-Spannen abgeleitet und bewusst vereinfacht. Sie sollten immer mit Branchenbenchmarks, historischen Kundendaten und Zielmargen abgeglichen werden.

Relevante öffentliche Benchmarks / Referenzen:

- WordStream / LocaliQ Google Ads Benchmarks 2025
- Littledata E-Commerce Conversion Rate Benchmarks
- Baymard Institute Cart Abandonment Benchmarks
- Triple Whale E-Commerce Benchmarks
- WebFX GA4 Event Benchmarks
- Databox GA4 / Bounce Rate Benchmarks
