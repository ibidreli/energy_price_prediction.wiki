# Balance Energy Price Prediction

Dokumentation zur Challenge CDS1 Balance Energy Price Prediction an der FHNW. Wir sagen am Vortag um 11:00 den Schweizer Ausgleichsenergiepreis für die 96 Viertelstunden des Folgetags voraus, mit P10, P50 und P90 als Unsicherheitsmass.

| Seite | Inhalt |
|---|---|
| [00 Domänenkenntnisse](00-domain) | Ausgangslage, Begriffe, Akteure, Prozess und Preis, Einflussgrössen |
| [01 Auftrag und Umsetzung](01-assignment) | Auftrag, Lernziele und Methoden, Abgaben |
| [02 Daten und explorative Analyse](02-data-and-eda) | Datensätze, Regel gegen Data Leakage, Aufbereitung und Datenqualität, Wetter an sechs Standorten, Explorative Analyse, Von der Analyse zu den Feature-Sets |
| [03 Bewertung und Trainingspipeline](03-evaluation-and-pipeline) | Ausgabe und Metriken, Perioden, Tägliches Walk-forward, Befehle, Regeln für einen fairen Vergleich, Ergebnisse, Einschränkungen |
| [04 Modelle](04-models) | Übersicht, Ergebnisse im Vergleich, Test auf September und Oktober, Explainability des finalen Modells, Baseline, Gradient Boosting, Kalibrierte Bänder, Regime-Modell short/long, Quantil-LASSO, Gradient Boosting mit Day-Ahead-Preisen, Bandit über die Modelle, Modellwahl pro Tageszeit |
| [05 Testevaluierung September und Oktober 2026](05-test-evaluation) | Kurzfassung, Was getestet wurde, Ablauf und Integrität des Laufs, Das finale Modell und wie gut es ist, Alle zwölf Modelle, Validierung gegen Test, Wo das Modell gewinnt und verliert, Reflexion, Einschränkungen, Entscheid und nächste Schritte, Belege, Herleitung |
| [06 Decision Log](06-decision-log) | Grundlagen, Daten und Merkmale, Metrik und Referenz, Validierung und Pipeline, Modelle |
| [07 Reflexion](07-reflection) | Kurzfassung, Wo wir am Ende stehen, Was wir anders machen würden, Was nicht funktioniert hat, Grenzen, Was wir mitnehmen, Wie es weitergehen könnte |

Code, Daten und Ausführungsanleitung stehen im [Repository](https://github.com/ibidreli/energy_price_prediction). Frühere ausführliche Fassungen und die Protokolle der Meetings liegen dort unter [`docs/`](https://github.com/ibidreli/energy_price_prediction/tree/main/docs).
