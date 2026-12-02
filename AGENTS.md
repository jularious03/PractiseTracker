# Projektregeln – AGENTS.md

Diese Datei definiert die verbindlichen Regeln für die Entwicklung des Projekts. Sie gilt sowohl für den Entwickler als auch für alle eingesetzten KI-Agents.

## 1. Allgemeine Regeln

- Die Projektregeln sind vor jeder Implementierung zu berücksichtigen.
- Lösungen möglichst einfach halten (KISS).
- Keine Funktionen implementieren, die nicht benötigt oder angefordert werden (YAGNI).
- Bestehenden Code wiederverwenden und Duplikate vermeiden.
- Unnötige Änderungen an bestehenden Funktionen vermeiden.
- Keine Zugangsdaten, API-Keys, Passwörter oder andere Geheimnisse im Repository speichern.

### Relevante Projektdokumentation

Vor der Umsetzung einer Aufgabe sind die relevanten Projektdokumente und Anforderungen zu berücksichtigen:

- `README.md`: Projektbeschreibung, Product Goal, MVP und Einrichtung.
- `AGENTS.md`: Verbindliche Projekt- und Entwicklungsregeln.
- `ARCHITECTURE.md`: Tech-Stack, Projektstruktur, Datenmodell und Architekturentscheidungen.
- GitHub Issues: Product Backlog, Anforderungen, Aufgaben und Akzeptanzkriterien.

Das jeweilige GitHub Issue bildet die Grundlage für die Implementierung. Falls kein Zugriff auf das Issue besteht, muss dessen Inhalt vom Entwickler bereitgestellt werden.

Die Projektdokumentation ist bei relevanten Änderungen aktuell zu halten.

## 2. Architektur und Code Style

- Die bestehende Architektur und Projektstruktur einhalten.
- Die in `ARCHITECTURE.md` festgelegten Architekturentscheidungen berücksichtigen.
- Verständlichen, wartbaren und einheitlichen Code schreiben.
- Aussagekräftige Namen für Variablen, Funktionen und Typen verwenden.
- Funktionen und Komponenten möglichst klein und übersichtlich halten.
- Kommentare sollen nicht offensichtliche Logik und wichtige Entscheidungen erklären.
- Native Apple-Frameworks gegenüber externen Dependencies bevorzugen.
- Neue Dependencies und grundlegende Architekturänderungen müssen begründet und vom Entwickler freigegeben werden.
- Die festgelegte iOS-Zielversion und die Swift-Konventionen berücksichtigen.

## 3. Test-Driven Development (TDD)

Die Entwicklung fachlicher Logik erfolgt nach dem TDD-Prinzip.

Dabei ist der Red-Green-Refactor-Zyklus einzuhalten:

1. **Red:** Einen Test für das erwartete Verhalten schreiben und überprüfen, dass dieser fehlschlägt.
2. **Green:** Die minimal notwendige Implementierung erstellen, damit der Test erfolgreich ist.
3. **Refactor:** Den Code verbessern, ohne das getestete Verhalten zu verändern.

Zusätzlich gelten folgende Regeln:

- Tests werden vor der eigentlichen Implementierung fachlicher Logik geschrieben.
- Bei Fehlerbehebungen wird zunächst ein Test erstellt, der den Fehler reproduziert.
- Tests sollen das erwartete Verhalten und nicht konkrete Implementierungsdetails überprüfen.
- Bestehende Tests dürfen nicht abgeschwächt werden, um eine fehlerhafte Implementierung zu akzeptieren.
- Nach jeder Änderung sind die relevanten Tests auszuführen.
- Für rein visuelle Änderungen ist TDD nicht zwingend erforderlich.

Diese Regeln gelten ebenfalls für alle KI-Agents.

## 4. KI-gestützte Entwicklung

KI-Agents unterstützen die Entwicklung. Die Verantwortung für Anforderungen, Architekturentscheidungen und die Qualität des Codes bleibt beim Entwickler.

### Vorgehensweise

1. Anforderungen und relevante Projektdokumentation lesen.
2. Bestehende Implementierung und betroffene Komponenten analysieren.
3. Bei größeren Änderungen einen kurzen Implementierungsplan erstellen und abstimmen.
4. Vorhandene Funktionen und Komponenten wiederverwenden.
5. Nur die für die aktuelle Aufgabe notwendigen Änderungen durchführen.
6. Relevante Tests erstellen oder aktualisieren und ausführen.
7. Änderungen auf Fehler und Einhaltung der Projektregeln überprüfen.
8. Bei Bedarf die Projektdokumentation aktualisieren.
9. Änderungen, Testergebnisse und mögliche offene Probleme zusammenfassen.

### Einschränkungen

- Den Projektumfang nicht eigenständig erweitern.
- Bei unklaren Anforderungen Rückfragen stellen, anstatt wesentliche Annahmen zu treffen.
- Architekturentscheidungen nicht eigenständig verändern.
- Keine neuen Dependencies ohne Zustimmung hinzufügen.
- Keine bestehenden Tests entfernen oder abschwächen, um Fehler zu umgehen.
- Keine nicht durchgeführten Tests als erfolgreich ausgeben.
- Keine sensiblen Daten oder Zugangsdaten verarbeiten oder weitergeben.
- Keine destruktiven Änderungen ohne Zustimmung durchführen.

## 5. Git und Versionsverwaltung

- Der `main`-Branch muss jederzeit funktionsfähig bleiben.
- Änderungen in kleinen, nachvollziehbaren Commits speichern.
- Aussagekräftige Commit-Nachrichten verwenden.
- Für größere oder experimentelle Änderungen eigene Branches verwenden.
- KI-Agents dürfen ohne ausdrückliche Zustimmung keine Commits, Merges oder Pushes durchführen.
- Bestehende Änderungen des Entwicklers dürfen nicht eigenständig überschrieben oder rückgängig gemacht werden.

## 6. Definition of Ready (DoR)

Eine Aufgabe ist bereit zur Umsetzung, wenn:

- das Ziel und die Anforderungen verständlich beschrieben sind,
- die Akzeptanzkriterien feststehen,
- der Umfang klar abgegrenzt ist,
- keine offenen Fragen bestehen, die die Umsetzung verhindern.

## 7. Definition of Done (DoD)

Eine Aufgabe gilt als abgeschlossen, wenn:

- alle Anforderungen und Akzeptanzkriterien erfüllt sind,
- die Projektregeln eingehalten wurden,
- der Code überprüft wurde,
- relevante Tests vorhanden und erfolgreich sind,
- die Anwendung erfolgreich gebaut werden kann,
- die betroffene Funktion im Simulator oder auf einem Gerät überprüft wurde,
- keine bekannten funktionsrelevanten Fehler bestehen,
- die relevante Projektdokumentation aktualisiert wurde,
- die Änderungen committed wurden.