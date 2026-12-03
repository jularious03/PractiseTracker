# Softwarearchitektur

Dieses Dokument beschreibt die technische Architektur der Anwendung und dient als Grundlage für die Entwicklung und die Zusammenarbeit mit KI-Agents.

Die Architektur soll möglichst einfach, wartbar und erweiterbar gehalten werden.

## 1. Tech-Stack

| Bereich | Technologie |
|---|---|
| Zielplattform | iOS 27+ |
| Entwicklungsumgebung | Xcode |
| Programmiersprache | Swift |
| Benutzeroberfläche | SwiftUI |
| Datenpersistenz | SwiftData |
| Datenvisualisierung | Swift Charts |
| Tests | Swift Testing |
| Versionsverwaltung | Git / GitHub |
| Projektmanagement | GitHub Issues |

## 2. Architekturkonzept

Die Anwendung wird als native iOS-App entwickelt.

Für das MVP wird eine einfache Architektur mit einer Trennung zwischen Benutzeroberfläche, Datenmodellen, fachlicher Logik und Datenpersistenz verwendet.

- **Views:** Darstellung der Benutzeroberfläche und Verarbeitung von Benutzereingaben.
- **Models:** Definition der Datenmodelle.
- **Services:** Fachliche Logik und Berechnungen, beispielsweise Wochenstatistiken.
- **SwiftData:** Lokale Speicherung und Verwaltung der Daten.

Fachliche Berechnungen sollen möglichst unabhängig von der Benutzeroberfläche implementiert werden, damit diese separat getestet werden können.

Auf komplexe Architekturmuster und zusätzliche Abstraktionsschichten wird verzichtet, solange diese nicht benötigt werden.

## 3. Projektstruktur

Die folgende Projektstruktur ist vorgesehen:

- `Models/`: Datenmodelle und Entitäten.
- `Views/`: Benutzeroberflächen und wiederverwendbare UI-Komponenten.
- `Services/`: Fachliche Logik und Berechnungen.
- `Assets.xcassets/`: Bilder, Farben und weitere Ressourcen.
- Separates Test-Target: Automatisierte Tests.

Die Projektstruktur wird bei Bedarf während der Entwicklung erweitert.

## 4. Datenmodell

### PracticeSession

Repräsentiert eine einzelne Übungseinheit.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | UUID | Eindeutige Identifikation |
| date | Date | Datum der Übungseinheit |
| durationInMinutes | Int | Dauer der Übungseinheit in Minuten |

### Fachliche Regeln

- Die Übungsdauer muss größer als null sein.
- An einem Tag können mehrere Übungseinheiten erfasst werden.
- Übungseinheiten können erstellt, bearbeitet und gelöscht werden.
- Statistiken werden aus den vorhandenen Übungseinheiten berechnet.
- Berechnete Statistiken werden nicht separat gespeichert.
- Eine Kalenderwoche beginnt am Montag und endet am Sonntag.

## 5. Datenpersistenz

Die Daten werden mithilfe von SwiftData lokal auf dem Gerät gespeichert.

- Die Anwendung ist offline nutzbar.
- Gespeicherte Übungseinheiten bleiben nach dem Neustart der Anwendung erhalten.
- Für das MVP wird kein externes Backend benötigt.
- Eine Cloud-Synchronisierung ist nicht Bestandteil des MVP.

## 6. Benutzeroberfläche und Navigation

Die Benutzeroberfläche wird mit SwiftUI umgesetzt und orientiert sich an den Apple Human Interface Guidelines.

Für das MVP sind folgende Ansichten vorgesehen:

- **Dashboard:** Übersicht über die Übungsdauer und Übungshäufigkeit der aktuellen Woche.
- **Übungsverlauf:** Auflistung der gespeicherten Übungseinheiten.
- **Übungserfassung:** Erstellen und Bearbeiten von Übungseinheiten.

Die Visualisierung der Übungszeiten erfolgt mit Swift Charts.

Die Hauptnavigation erfolgt über eine native SwiftUI `TabView`
mit zwei Bereichen:

- Dashboard
- Übungsverlauf

Die Ansichten zur Erstellung und Bearbeitung von Übungseinheiten
sind über die Hauptansichten erreichbar.

Die konkrete visuelle Gestaltung wird während der Entwicklung
festgelegt.

## 7. Testkonzept

Automatisierte Tests werden mit Swift Testing umgesetzt.

Der Fokus liegt insbesondere auf:

- Validierung von Übungseinheiten.
- Berechnung der wöchentlichen Übungsdauer.
- Berechnung der Anzahl der Übungseinheiten.
- Korrekter Zuordnung von Übungseinheiten zu Kalenderwochen.

Die Benutzeroberfläche wird zusätzlich im iOS-Simulator oder auf einem physischen Gerät überprüft.

Für das MVP werden End-to-End-Tests manuell im iOS-Simulator
oder auf einem physischen Gerät durchgeführt.

Auf automatisierte UI- und End-to-End-Tests wird zunächst
verzichtet. Fachliche Logik wird weiterhin gemäß dem
TDD-Prinzip automatisiert getestet.

## 8. Architekturentscheidungen

| Entscheidung | Begründung |
|---|---|
| Native iOS-Entwicklung | Integration in das Apple-Ökosystem |
| SwiftUI | Einfache und deklarative UI-Entwicklung |
| SwiftData | Lokale Datenpersistenz ohne externes Backend |
| Swift Charts | Native Visualisierung ohne zusätzliche Dependencies |
| Lokale Datenhaltung | Geringe Komplexität und Offline-Nutzung |
| Einfache Architektur | Angemessener Entwicklungsaufwand für ein kleines Solo-Projekt |

Weitere relevante Architekturentscheidungen werden während der Entwicklung in diesem Abschnitt dokumentiert.

## 9. Abgrenzung des MVP

Folgende technische Erweiterungen sind zunächst nicht vorgesehen:

- Externes Backend
- Benutzerverwaltung und Authentifizierung
- Cloud-Synchronisierung
- Unterstützung mehrerer Plattformen
- Nicht notwendige externe Frameworks

Erweiterungen werden erst bei entsprechendem Bedarf berücksichtigt.
