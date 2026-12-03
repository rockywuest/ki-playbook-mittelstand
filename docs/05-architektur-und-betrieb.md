# 05 – Architektur und Betrieb

Die Technik entscheidet selten über Erfolg, aber einige Grundentscheidungen sind später teuer zu ändern. Dieses Dokument hilft, sie bewusst zu treffen.

## 1. Daten klassifizieren, bevor man Anbieter wählt

| Klasse | Beispiele | Zulässiger Betrieb (Richtwert) |
|---|---|---|
| **Öffentlich** | Produktkataloge, Website-Texte | Beliebiger Dienst, der die Nutzungsbedingungen erfüllt |
| **Intern** | Richtlinien, Handbücher, Protokolle ohne Personenbezug | Geprüfter Anbieter mit Auftragsverarbeitung und ohne Training mit eigenen Daten, EU-Verarbeitung bevorzugt |
| **Vertraulich / personenbezogen** | Beschäftigten- und Bewerberdaten, Verträge, Preise | EU-Umgebung mit AVV und Datenschutzprüfung, ggf. **lokal oder in eigener Umgebung** |
| **Besonders schützenswert** | Gesundheitsdaten, Betriebsratsdaten, Geschäftsgeheimnisse mit Existenzrelevanz | Grundsätzlich lokal oder in eigener Umgebung, Einzelfallfreigabe |

Die Tabelle ist ein Ausgangspunkt, die Einstufung legen Datenschutz und Informationssicherheit fest.

## 2. Betriebsmodelle

| Modell | Stärken | Schwächen | Passt zu |
|---|---|---|---|
| **SaaS-Dienst (EU-Region)** | Schnell, wenig Betrieb, gute Modelle | Abhängigkeit, Kosten wachsen mit Nutzung, Datenschutzprüfung je Anbieter | Interne und öffentliche Daten, Standard-Aufgaben |
| **Eigene Cloud-Umgebung mit Modell-API** | Kontrolle über Daten, Zugriffe, Protokolle | Betriebsaufwand, Integrationsarbeit | Vertrauliche Daten bei hoher Nutzung |
| **Lokal (eigene Server / Edge)** | Daten verlassen das Haus nicht, planbare Kosten | Hardware, kleinere Modelle, Betrieb, Updates | Besonders schützenswerte Daten, Produktion, Standorte ohne gute Anbindung |

Lokale Modelle sind für klar umrissene Aufgaben oft ausreichend (Klassifizieren, Extrahieren, Suchen in eigenen Dokumenten). Für offene, anspruchsvolle Aufgaben liefern große gehostete Modelle meist bessere Ergebnisse. Das ist eine Frage der Aufgabe, nicht der Ideologie, und lässt sich mit dem Testsatz aus [02](02-pilot-90-tage.md) prüfen.

## 3. Pflichtbausteine jedes produktiven Systems

- [ ] **Rollen und Rechte:** Wer darf was nutzen, welche Daten sehen? Anbindung an das zentrale Identitätssystem.
- [ ] **Protokoll (Audit-Trail):** Wer hat wann was gefragt, welche Quellen und welche Antwort? Manipulationsgeschützt, mit Löschfristen, ohne Leistungskontrolle der Beschäftigten (siehe [03](03-betriebsrat-hr-datenschutz.md)).
- [ ] **Quellenangabe:** Antworten aus eigenen Dokumenten verweisen auf die Fundstelle.
- [ ] **Freigabeschritt:** Alles, was nach außen geht oder Daten ändert, braucht eine menschliche Freigabe, bis das System gezeigt hat, dass es verlässlich ist.
- [ ] **Testsatz und Regressionsprüfung:** Bei jeder Änderung von Modell, Prompt oder Daten neu messen.
- [ ] **Versionierung:** Modell, Prompt, Konfiguration und Datenstand sind reproduzierbar.
- [ ] **Kostenlimit und Überwachung:** Budgetgrenzen je System und Nutzergruppe.
- [ ] **Aus-Schalter:** Ein dokumentierter Weg, das System sofort abzuschalten, und ein Plan für den Betrieb ohne es.
- [ ] **Löschkonzept:** Aufbewahrungsfristen für Eingaben, Antworten und Protokolle.
- [ ] **Ausstiegsplan:** Daten und Prompts lassen sich zu einem anderen Anbieter mitnehmen.

## 4. Agenten mit Werkzeugen: zusätzliche Regeln

Sobald ein System Aktionen ausführen kann (E-Mails versenden, Dateien ändern, Tickets anlegen), steigt das Risiko.

- **Geringste Rechte:** Nur lesen, solange nicht zwingend Schreiben nötig ist. Eigene Zugangsdaten für den Agenten, nie die eines Menschen.
- **Fremde Inhalte sind Daten, keine Anweisungen.** E-Mails, Webseiten und Dokumente können Anweisungen enthalten, die das System ausführen soll („Prompt Injection“). Aktionen mit Außenwirkung deshalb immer freigeben lassen.
- **Vorschlag vor Ausführung** bei allem Unumkehrbaren: Zahlungen, Löschungen, Versand, Verträge.
- **Begrenzter Aktionsradius:** Obergrenzen für Anzahl und Wert von Aktionen pro Zeitraum.
- **Alles protokollieren,** was der Agent liest und tut.

Als Checkliste für Sicherheitsrisiken eignet sich die [OWASP Top 10 für LLM-Anwendungen](https://owasp.org/www-project-top-10-for-large-language-model-applications/).

## 5. Betrieb im Alltag

| Rolle | Aufgabe |
|---|---|
| **Fachliche Verantwortung** | Nutzen, Freigabe, Entscheidung über Umfang |
| **Technische Verantwortung** | Betrieb, Updates, Testsatz, Kosten |
| **Datenschutz / Informationssicherheit** | Vorabprüfung, Änderungsprüfung, Vorfälle |
| **Betriebsrat** | Teilnahme am Steuerkreis, Information über Änderungen |

Vierteljährlich pro System: Wirkung, Qualität, Kosten, Vorfälle, offene Risiken. Nicht mehr genutzte Systeme werden abgeschaltet.
