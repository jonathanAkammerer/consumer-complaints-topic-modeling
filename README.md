# NLP Techniken zur Analyse einer Textsammlung

Dieses Repository gehört zum Portfolio im Kurs „Projekt: Data Analysis". Ziel ist es, aus einer großen Menge unstrukturierter Verbraucherbeschwerden mit NLP-Techniken automatisch die am häufigsten angesprochenen Themen zu extrahieren. So soll man einen schnellen Überblick über die dringlichsten Probleme bekommen, ohne die Texte einzeln lesen zu müssen.

> **Voraussetzung: Python 3.12.** 

## Daten

Verwendet wird die Consumer Complaint Database von Kaggle. Es handelt sich um Beschwerden von US-Verbrauchern über Finanzprodukte, die ursprünglich von einer US-Bundesbehörde veröffentlicht wurden. Ausgewertet wird die Spalte „Consumer complaint narrative".

| Schritt | Anzahl Beschwerden |
|---|---|
| Datensatz gesamt | 1.282.355 |
| Beschwerdetext vorhanden | 383.564 |
| nach Entfernen von Duplikaten | 366.945 |
| Stichprobe für die Analyse | 20.000 |
| nach der Vorverarbeitung | 19.695 |

Die meisten Einträge haben keinen Text, vermutlich weil Verbraucher der Veröffentlichung ihrer Schilderung zustimmen müssen. Die Texte sind anonymisiert, Namen und Daten sind durch Platzhalter ersetzt. Die Länge der Beschwerden schwankt stark, und die Texte enthalten Tippfehler. Die Stichprobe wird mit `random_state=42` gezogen und ist reproduzierbar.

## Vorgehen und Ergebnisse

1. **Analyse**: Auf Beschwerden mit Text einschränken (383.564), Duplikate entfernen (366.945) und eine Stichprobe von 20.000 Beschwerden ziehen.
2. **Vorverarbeitung**: Platzhalter entfernen, Texte auf Grundformen bringen, nur Nomen, Verben und Adjektive ohne Stoppwörter mit mindestens drei Buchstaben behalten, fehlerhafte Grundformen und einen häufigen Tippfehler über eine Korrektur-Tabelle beheben. Zusätzlich werden wenig aussagekräftige Wörter wie „tell" oder „receive" entfernt: Sie kommen in mindestens 10 % der Beschwerden vor und sind über alle Produktkategorien gleichmäßig verteilt. Anschließend werden Wörter in weniger als 10 Beschwerden und Beschwerden mit weniger als 4 Wörtern entfernt. Ergebnis: 19.695 Beschwerden, 3.543 verschiedene Wörter, 1.052.823 Wörter insgesamt, im Median 37 Wörter pro Beschwerde.
3. **Vektorisierung**: Bag-of-Words und TF-IDF. Dazu Wörterbuch und Korpus im gensim-Format.
4. **Themenmodellierung**: Vorversuch mit LDA (Bag-of-Words) und NMF (TF-IDF) bei vorläufig k = 10.
5. **Themenanzahl**: Coherence Score für k = 5, 7, 10, 12, 15 und 20, mit Diagramm. Gewählt: LDA mit k = 15 (Coherence 0,579, höchster Wert) und NMF mit k = 15 (0,564). Der höchste NMF-Wert bei k = 5 (0,591) ergibt zu grobe Themen, ab k = 12 unterscheiden sich die NMF-Werte nur noch geringfügig. Mit gleichem k lassen sich beide Verfahren besser vergleichen. Die Wahl stützt sich deshalb auch auf die inhaltliche Prüfung der Top-Wörter.
6. **Auswertung**: Finale Modelle mit k = 15. Beide Verfahren finden dieselben Kernbereiche. Fasst man ähnliche Themen zusammen, ist die Kreditauskunft der größte Bereich, danach folgen Inkasso, Hypothek, Studienkredit sowie Bankkonto und Kreditkarte. Für 8 von 15 LDA-Themen gibt es ein NMF-Thema mit mindestens 5 gemeinsamen Top-Wörtern. In beiden Modellen bleibt ein allgemeines Thema ohne klaren Produktbezug.

**LDA (k = 15)**

| Thema | Bezeichnung | Anteil | Top-Wörter |
|---|---|---|---|
| 15 | Kreditauskunft | 20,4 % | report, credit, account, dispute, remove, reporting, delete, bureau, agency, company |
| 4 | Zahlungen und Gebühren | 10,8 % | payment, pay, month, late, fee, balance, charge, statement, account, interest |
| 5 | Allgemein (Kontakt, Personen) | 9,2 % | company, work, help, speak, person, people, stop, leave, answer, come |
| 11 | Inkasso | 7,8 % | debt, collection, letter, company, account, owe, original, collect, collector, validation |
| 3 | Kreditkarte | 7,0 % | card, credit, charge, account, purchase, score, close, year, point, balance |
| 6 | Darlehen und Studienkredit | 6,4 % | loan, payment, interest, pay, rate, year, student, month, plan, forbearance |
| 7 | Kreditabfragen und Identitätsdiebstahl | 5,9 % | credit, inquiry, report, fraud, identity, fraudulent, security, theft, authorize, remove |
| 9 | Konto und Kundenservice | 5,4 % | account, service, customer, transfer, open, email, offer, online, access, speak |
| 13 | Bankkonto und Transaktionen | 5,2 % | account, check, bank, money, fund, deposit, fee, transaction, debit, charge |
| 1 | Recht und Verbraucherschutz | 4,4 % | consumer, law, violation, dispute, require, section, action, right, record, evidence |
| 10 | Hypothek: Immobilie und Treuhandkonto | 4,0 % | mortgage, home, property, loan, insurance, tax, escrow, sell, house, sale |
| 14 | Hypothek: Kreditänderung und Zwangsversteigerung | 3,9 % | modification, loan, mortgage, payment, home, process, foreclosure, application, deny, income |
| 12 | Schriftverkehr | 3,7 % | letter, email, speak, document, advise, representative, submit, response, fax, date |
| 2 | Gericht, Insolvenz und Inkasso | 3,4 % | pay, bill, court, collection, bankruptcy, debt, attorney, medical, owe, agency |
| 8 | Fahrzeugfinanzierung | 2,4 % | car, pay, vehicle, month, money, lease, work, return, purchase, live |

**NMF (k = 15)**

| Thema | Bezeichnung | Anteil | Top-Wörter |
|---|---|---|---|
| 15 | Einspruch und Nachweise | 9,7 % | dispute, letter, verify, item, proof, copy, delete, response, respond, investigation |
| 2 | Ratenzahlung und Zahlungsverzug | 9,1 % | payment, late, month, statement, monthly, date, miss, apply, plan, correct |
| 12 | Hypothek | 8,7 % | mortgage, home, modification, property, foreclosure, sale, year, escrow, document, tax |
| 3 | Inkasso: Forderung und Nachweis | 8,3 % | debt, owe, collect, collector, validation, validate, original, letter, verification, alleged |
| 4 | Kontoeröffnung und Identitätsdiebstahl | 8,3 % | account, open, close, balance, remove, fraudulent, closed, checking, identity, theft |
| 6 | Studienkredit und Darlehen | 7,9 % | loan, student, interest, rate, year, school, repayment, apply, private, income |
| 11 | Bankkonto und Transaktionen | 7,9 % | check, bank, money, deposit, fund, transfer, transaction, hold, cash, customer |
| 5 | Kreditkarte | 7,8 % | card, credit, purchase, score, apply, new, use, close, point, cancel |
| 14 | Allgemein (Unternehmen, Verträge) | 7,4 % | company, business, stop, car, contract, work, owe, vehicle, personal, message |
| 1 | Fehlerhafte Kreditauskunft | 4,9 % | report, credit, remove, bureau, score, reporting, item, incorrect, inaccurate, negative |
| 10 | Gebühren und Überziehung | 4,4 % | charge, fee, interest, overdraft, late, statement, refund, service, month, transaction |
| 13 | Inkasso: Meldung an Auskunfteien | 4,4 % | collection, agency, reporting, creditor, original, credit, medical, consumer, remove, turn |
| 7 | Kreditabfragen | 4,1 % | inquiry, hard, authorize, remove, credit, unauthorized, fraudulent, pull, inquire, identity |
| 8 | Allgemein (Zahlungen, Schulden) | 3,7 % | pay, balance, owe, interest, month, car, money, year, tax, settle |
| 9 | Medizinische Rechnungen | 3,4 % | bill, insurance, medical, service, hospital, owe, speak, billing, work, pay |

## Einrichtung

Getestet mit Python 3.12 unter Windows in VS Code (mit Jupyter). Neuere Python-Versionen werden von spaCy 3.8 laut Paketangaben derzeit nicht unterstützt.

```bash
git clone https://github.com/jonathanAkammerer/consumer-complaints-topic-modeling.git
cd consumer-complaints-topic-modeling
py -3.12 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Das spaCy-Sprachmodell `en_core_web_sm` wird über `requirements.txt` mitinstalliert.

**Daten:** Den Datensatz von Kaggle herunterladen (Link siehe Abschnitt „Daten") und als `data/rows.csv` ablegen. Ohne Originaldaten kann `01` übersprungen werden: `02` greift dann automatisch auf die kleine Stichprobe `sample/sample_500.csv` zurück. Mit 500 Beschwerden sind die Themen aber wenig interpretierbar.

**Ausführung:** Die Notebooks in VS Code mit dem Kernel der virtuellen Umgebung (`venv`) öffnen und in der Reihenfolge `01` bis `06` jeweils mit „Run All" ausführen. `03` bis `06` lesen das Ergebnis von `02` (`data/tokens_final.pkl`). Ungefähre Laufzeiten: `02` 4 bis 6 Minuten (spaCy), `04` 3 bis 4 Minuten, `06` etwa 2 Minuten. `05` lädt standardmäßig die gespeicherten Coherence-Werte aus `results/`; mit `RECOMPUTE = True` werden sie neu berechnet (etwa 15 Minuten).

## Ergebnisdateien

| Datei in `results/` | Inhalt |
|---|---|
| `coherence_lda.csv`, `coherence_nmf.csv` | Coherence Score und Trainingsdauer je k |
| `coherence_plot.png` | Diagramm der Coherence Scores |
| `themen_lda.csv`, `themen_nmf.csv` | Themenübersicht mit Bezeichnung, Anteil, Top-Wörtern und häufigsten Produkten |

Die CSV-Dateien verwenden das Komma als Trennzeichen und den Zeichensatz UTF-8. In Excel oder OpenOffice Calc beim Öffnen ggf. im Textimport nur „Komma" als Trennzeichen wählen. Auf GitHub werden sie direkt als Tabelle angezeigt.

## Information

Nicht im Repository (siehe `.gitignore`): der Ordner `data/` mit dem Originaldatensatz (rund 175 MB), der großen Stichprobe und dem Ergebnis der Vorverarbeitung (`data/tokens_final.pkl`) sowie die virtuelle Umgebung `venv/`.