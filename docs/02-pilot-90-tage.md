# 02 – Der 90-Tage-Pilot

Ein Pilot hat nur einen Zweck: **nach 90 Tagen eine belastbare Entscheidung** zu ermöglichen (skalieren, anpassen, stoppen). Er ist kein Dauerzustand und kein Vorführprojekt.

## Rahmen

| | |
|---|---|
| **Dauer** | 90 Tage, feste Termine für Zwischenstand (Tag 30, 60) und Entscheidung (Tag 90) |
| **Umfang** | Ein Use Case, eine Nutzergruppe (typisch 10 bis 30 Personen), ein System |
| **Team** | Verantwortlicher im Fachbereich, technische Leitung, Datenschutz, Betriebsrat als Gast im Steuerkreis |
| **Budget** | Vorab festgelegt, einschließlich Zeit der Fachleute |

## Phase 0: Vorbereitung (vor Tag 1)

- Use-Case-Seite aus [01](01-use-cases-auswaehlen.md) liegt vor.
- **Ausgangswert gemessen**, mindestens zwei Wochen, nicht geschätzt. Beispiel: Bearbeitungszeit pro Vorgang mit Stoppuhr oder Ticketdaten.
- Datenschutz-Vorprüfung, ggf. DSFA gestartet; Betriebsrat informiert ([03](03-betriebsrat-hr-datenschutz.md)).
- **Abbruchkriterien** schriftlich festgelegt.
- Auswertungsmethode steht: gleiche Messung wie beim Ausgangswert.

## Phase 1: Aufbau (Wochen 1 bis 2)

- Zugriff auf Daten nach dem Prinzip der geringsten Rechte.
- **Testsatz** aus 50 bis 100 echten, geprüften Fällen mit bekannter richtiger Antwort. Er bleibt unverändert und wird bei jeder Änderung neu durchlaufen.
- Protokollierung und Freigabeschritte aktiv ([05](05-architektur-und-betrieb.md)).
- Kurze Schulung: Was kann das System, was nicht, wie melde ich Fehler?

## Phase 2: Betrieb (Wochen 3 bis 10)

- Reale Nutzung durch die Pilotgruppe.
- **Fehlerprotokoll**: jede falsche oder unbrauchbare Antwort mit Kategorie (falsche Fakten, fehlende Quelle, falscher Ton, Sicherheitsproblem).
- Wöchentlich 15 Minuten Steuerkreis: Kennzahlen, Fehler, Beschwerden, Änderungen.
- Änderungen nur gesammelt und gegen den Testsatz geprüft, nicht „mal eben“ im laufenden Betrieb.

## Phase 3: Auswertung und Entscheidung (Wochen 11 bis 12)

Auszuwerten sind immer dieselben fünf Dinge:

| Kennzahl | Frage |
|---|---|
| **Wirkung** | Ausgangswert gegen Ergebnis: Zeit, Qualität, Durchlaufzeit |
| **Qualität** | Trefferquote im Testsatz und im Echtbetrieb; häufigste Fehlerarten |
| **Nutzung** | Wie viele aus der Gruppe nutzen es wöchentlich, und warum nicht? |
| **Kosten pro Vorgang** | Lizenzen, Betrieb, Aufsicht durch Menschen; Vergleich mit dem Ausgangswert |
| **Risiko** | Vorfälle, Beschwerden, offene Datenschutz- und Rechtsfragen |

**Entscheidung** per [Vorlage 06](06-vorlage-vorstandsentscheidung.md): Skalieren, Anpassen und nachpilotieren oder Stoppen. Stoppen ist ein gutes Ergebnis, wenn es die Zahlen tragen.

## Beispiel-Schwellen (anpassen!)

Nur als Denkanstoß; die Zahlen müssen aus dem eigenen Ausgangswert abgeleitet werden:

- Skalieren: Zeitersparnis spürbar über dem Aufwand für die Kontrolle, Nutzung bei mindestens der Hälfte der Pilotgruppe, keine offenen Sicherheits- oder Datenschutzfunde.
- Stoppen: Qualität im Testsatz unter dem vorab festgelegten Mindestwert, oder Aufsichtsaufwand frisst den Nutzen auf.

## Typische Fehler

- **Der Pilot hat keinen Zielwert.** Dann gibt es am Ende nur Meinungen.
- **Die Pilotgruppe besteht nur aus Begeisterten.** Mindestens ein Drittel Skeptiker einplanen.
- **Aus dem Pilot wird still der Regelbetrieb.** Ohne Entscheidung nach Tag 90 wird abgeschaltet.
- **Das Produkt wird während des Piloten gewechselt.** Dann sind die Messwerte wertlos.
