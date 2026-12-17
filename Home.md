# Balance Energy Price Prediction

Dokumentation zur Challenge CDS1 Balance Energy Price Prediction an der FHNW. Wir sagen am Vortag um 11:00 den Schweizer Ausgleichsenergiepreis für die 96 Viertelstunden des Folgetags voraus, mit P10, P50 und P90 als Unsicherheitsmass.

| Seite | Inhalt |
|---|---|
| [Domänenkenntnisse](00-domain) | Ausgangslage, Begriffe, Akteure, Prozess und Preis, Einflussgrössen |
| [Auftrag und Umsetzung](01-assignment) | Auftrag, Lernziele und Methoden, Abgaben |
| [Daten und explorative Analyse](02-data-and-eda) | Datensätze, Regel gegen Data Leakage, Aufbereitung und Datenqualität, Wetter an sechs Standorten, Explorative Analyse, Von der Analyse zu den Feature-Sets |
| [Bewertung und Trainingspipeline](03-evaluation-and-pipeline) | Ausgabe und Metriken, Perioden, Tägliches Walk-forward, Befehle, Regeln für einen fairen Vergleich, Ergebnisse, Einschränkungen |
| [Modelle](04-models) | Übersicht, Ergebnisse im Vergleich, Test auf September und Oktober, Explainability des finalen Modells, Baseline, Gradient Boosting, Kalibrierte Bänder, Regime-Modell short/long, Quantil-LASSO, Gradient Boosting mit Day-Ahead-Preisen, Bandit über die Modelle, Modellwahl pro Tageszeit |
| [Decision Log](05-decision-log) | Grundlagen, Daten und Merkmale, Metrik und Referenz, Validierung und Pipeline, Modelle |

Code, Daten und Ausführungsanleitung stehen im [Repository](https://github.com/ibidreli/energy_price_prediction). Frühere ausführliche Fassungen und die Protokolle der Meetings liegen dort unter [`docs/`](https://github.com/ibidreli/energy_price_prediction/tree/main/docs).
