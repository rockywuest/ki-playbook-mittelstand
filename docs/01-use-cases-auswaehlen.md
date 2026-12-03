# 01 – Use Cases auswählen

Die meisten KI-Vorhaben im Mittelstand scheitern nicht an der Technik, sondern an der Auswahl: zu groß, kein Verantwortlicher, kein messbarer Nutzen. Dieser Bogen filtert in einer Stunde pro Idee.

## Schritt 1: Ausschlusskriterien

Trifft **eines** zu, startet der Use Case nicht, bevor es geklärt ist:

- [ ] Es gibt **keinen Verantwortlichen im Fachbereich**, der den Nutzen will und das Ergebnis verantwortet.
- [ ] Es gibt **keinen messbaren Ausgangswert** (Zeit, Kosten, Fehlerquote, Durchlaufzeit).
- [ ] Die KI würde **allein** über Einstellung, Beförderung, Entgelt, Abmahnung oder Kündigung entscheiden. (Art. 22 DSGVO; siehe [03](03-betriebsrat-hr-datenschutz.md))
- [ ] Es geht um **Emotionserkennung** von Beschäftigten am Arbeitsplatz. (in der EU grundsätzlich verboten, Art. 5 Abs. 1 lit. f AI Act; siehe [04](04-eu-ai-act.md))
- [ ] Die benötigten Daten **existieren nicht** oder dürfen für den Zweck nicht verwendet werden.
- [ ] Ein Fehler hat **unumkehrbare Folgen** (Zahlung ausgelöst, Vertrag gekündigt, Mail an Kunden versendet), und es gibt keine menschliche Freigabe davor.

## Schritt 2: Bewertung (1 = schlecht, 5 = gut)

| Kriterium | Leitfrage | 1 | 5 |
|---|---|---|---|
| **Nutzen** | Wie viel Zeit oder Geld pro Jahr? | unter 1 Personentag/Monat | mehrere Personenwochen/Monat |
| **Volumen** | Wie oft kommt der Vorgang vor? | selten | täglich, viele Nutzer |
| **Datenreife** | Liegen Daten digital, sauber, zugreifbar vor? | Papier, Köpfe, Silos | strukturiert, ein System |
| **Fehlertoleranz** | Was passiert bei einer falschen Antwort? | Schaden | Mensch prüft sowieso, geringer Schaden |
| **Umsetzbarkeit** | Reicht ein vorhandenes Produkt oder ein kleiner Eigenbau? | Forschungsprojekt | Standardbaustein |
| **Risiko** (Gegenpunkte) | Personenbezug, Mitbestimmung, Regulierung | hohes Risiko | kein Personenbezug |

**Einfache Rechnung:** `Score = 2 × Nutzen + Volumen + Datenreife + Fehlertoleranz + Umsetzbarkeit + 2 × Risiko`, wobei beim Risiko 5 für „geringes Risiko“ steht.
Maximal 35 Punkte. Die Zahl ersetzt kein Urteil, sie macht Diskussionen vergleichbar. Bewertet am besten drei bis fünf Ideen gemeinsam und wählt eine aus.

## Schritt 3: Einordnung

| Typ | Beispiele | Empfehlung |
|---|---|---|
| **Gute Starter** | Antworten auf Wissensfragen mit Quellenangabe (interne Richtlinien, Handbücher); Entwürfe für Standardtexte, die ein Mensch freigibt; Zusammenfassen von Protokollen und Dokumenten; Triage und Vorschläge im IT-Support; Plausibilitätsprüfung von Stammdaten | Pilot nach [02](02-pilot-90-tage.md) |
| **Vorsicht** | Bewerbungsvorauswahl, Leistungs- und Verhaltensanalysen, Planung von Schichten oder Aufgaben auf Basis individueller Daten | Erst Betriebsrat, Datenschutz und Rechtsprüfung; Hochrisiko ab 2. Dezember 2027 |
| **Später** | Vollautomatische Prozessketten ohne menschliche Freigabe | Erst nach einem erfolgreichen Pilot mit Freigabe-Schritten |

## Schritt 4: Eine Seite pro Use Case

1. **Problem** in einem Satz, aus Sicht des Fachbereichs.
2. **Verantwortlicher** (Name, Rolle).
3. **Ausgangswert** und **Zielwert**, mit Messmethode.
4. **Daten**: Quelle, Personenbezug (ja/nein), Klassifizierung (siehe [05](05-architektur-und-betrieb.md)).
5. **Menschliche Kontrolle**: Wer prüft was, wann?
6. **Abbruchkriterium**: Woran erkennen wir, dass es nicht funktioniert?

Liegt die Seite nicht vor, ist die Idee noch kein Use Case.
