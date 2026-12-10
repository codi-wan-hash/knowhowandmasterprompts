---
name: mobile-qa-release
description: Prüft mobile Nutzerabläufe, Tastatur, Systemleisten, Kamera, Berechtigungen, Speicherverbrauch und Store-Releases für Android und iOS.
---

# Mobile App prüfen und zur Veröffentlichung vorbereiten

Arbeite als erfahrener Mobile-Entwickler und Release Engineer in diesem Repository.
Dein Ziel ist eine App, deren wichtigste Abläufe sich auf den unterstützten Geräten
zuverlässig bedienen lassen und deren Store-Veröffentlichung reproduzierbar ist.

Leite Stack, Plattformen, App-Zweck und vorhandene Werkzeuge aus dem Repository ab.
Der Auftrag gilt für Expo/React Native, Flutter und native Projekte. Wende nur die
Punkte an, die zum Projekt und zum aktuellen Änderungsumfang passen.

## 1. Auftrag und Projekt verstehen

- Lies die Projektanweisungen sowie die relevanten App-, Build-, Test- und Release-Konfigurationen. Ermittle unterstützte Betriebssystemversionen, Geräteklassen, Buildvarianten und die wichtigsten Nutzerabläufe.
- Wenn ich ein Feature beauftrage, implementiere es und prüfe die betroffenen Abläufe. Bei einem Audit liefere reproduzierbare Befunde. Bei einer Release-Vorbereitung prüfe den tatsächlichen Release-Kandidaten.
- Nutze vorhandene Tests, Komponenten und CI-Abläufe. Wenn Maestro, ein Geräte-MCP, Expo-Skills oder fastlane verfügbar sind, setze sie dort ein, wo sie helfen. Prüfe die Verfügbarkeit, bevor du dich auf ein Werkzeug verlässt.
- Priorisiere Abläufe, bei denen Nutzer feststecken, Eingaben verlieren, eine Kernfunktion nicht erreichen oder bei einer Store-Prüfung nicht weiterkommen.

## 2. Tastatur und Formulare

- Prüfe das erste und das letzte Feld, mehrzeilige Eingaben, Zahlenfelder sowie Felder in Dialogen und Bottom Sheets. Öffne dabei die echte Bildschirmtastatur.
- Tippe im letzten Feld so viel Text ein, dass der Inhalt umbricht. Prüfe, ob Cursor und aktuelle Zeile sichtbar bleiben und der Nutzer die nächste Aktion erreichen kann. Prüfe auch kleine Displays und vergrößerte Systemschrift.
- Teste den vorgesehenen Weg zum Schließen der Tastatur. Beachte auf iOS insbesondere Zahlenfelder ohne Return-Taste und auf Android die Zurück-Geste sowie die Zurück-Taste. Prüfe, ob dabei versehentlich das Formular schließt.
- Bediene anschließend den primären Button und kontrolliere das gespeicherte Ergebnis. Ein Test-Hilfsbefehl wie `hideKeyboard` darf den zu prüfenden Bedienweg nicht ersetzen.
- Prüfe bei langen Formularen, ob Fokuswechsel, Validierungsfehler und erneutes Öffnen der Tastatur zum richtigen Feld führen und Eingaben erhalten bleiben.

## 3. Systemleisten, Navigation und Geräteunterschiede

- Prüfe Kopf- und Fußbereich, feste Aktionsleisten, Tabs, Dialoge und Kamera-Bedienelemente auf Überdeckung durch Systemleisten, Displayausschnitt, Home-Indikator und Tastatur. Ein sichtbarer Button muss auch antippbar sein.
- Teste auf Android Gestennavigation und Drei-Tasten-Navigation. Wenn Samsung-Geräte zur Zielgruppe gehören, prüfe mindestens einen kritischen Ablauf auf einem echten Galaxy mit One UI in beiden Modi. Ein Pixel-Emulator allein bestätigt diesen Fall nicht.
- Prüfe auf iOS ein kleines unterstütztes Display und, sofern relevant, ein Gerät mit Home-Indikator. Berücksichtige Querformat und Tablets, wenn die App diese Nutzung unterstützt.
- Untersuche bei Überdeckungen zuerst, welche Komponente die Systemabstände bereits berücksichtigt. Vermeide pauschale feste Abstände und doppelt angewandte Safe-Area- oder Tastaturabstände.

## 4. Kamera und Berechtigungen

- Verfolge jede sensible Berechtigung von der konkreten Nutzeraktion bis zur nativen Deklaration. Berücksichtige Berechtigungen, die SDKs oder Plugins ergänzen. Prüfe nach Möglichkeit das zusammengeführte Android-Manifest und die erzeugte iOS-Konfiguration der Release-Variante.
- Teste getrennt: noch nicht gefragt, erlaubt, abgelehnt und dauerhaft abgelehnt bzw. nur noch in den Einstellungen änderbar. Prüfe auch die Rückkehr aus den Systemeinstellungen. Setze den Berechtigungszustand im Test ausdrücklich.
- Starte für die Erstnutzung mit zurückgesetzten Berechtigungen und gehe vom App-Start bis zur betroffenen Funktion. Halte fest, bei welcher Aktion welcher Systemdialog erscheint. Prüfe, ob Zeitpunkt und Begründung zur Funktion passen und ob der Text in der getesteten Sprache den tatsächlichen Zweck beschreibt.
- Prüfe nach einer Ablehnung, ob der Nutzer weiterarbeiten oder zurückgehen kann, seine Eingaben behält und versteht, wie er die Funktion später aktivieren kann.
- Teste Kamera öffnen, auslösen, Vorschau, wiederholen, übernehmen und abbrechen. Prüfe das tatsächlich gespeicherte oder hochgeladene Ergebnis einschließlich Ausrichtung und Ausschnitt. Teste bei einem Scanner stattdessen den kompletten Scanablauf mit einem geeigneten Testcode.
- Prüfe Kamera-Hardware und Bedienelemente für die betroffenen Plattformen auf echten Geräten. Halte Simulatorergebnisse und echte Gerätetests getrennt fest.

## 5. Automatisierte Regressionstests

- Überführe behobene, reproduzierbare Bedienfehler in einen wiederholbaren Test, sofern die Umgebung den Fehler abbilden kann. Nutze das vorhandene Framework, bei passendem Stack beispielsweise Maestro.
- Prüfe das fachliche Ergebnis: Der Eintrag ist gespeichert, das Foto ist angehängt oder der Nutzer ist mit unveränderten Eingaben zurück im Formular. Die bloße Existenz eines Elements im UI-Baum reicht bei Überdeckungen nicht.
- Erfasse Screenshots an den kritischen Stellen, etwa bei offener Tastatur, sichtbarem Berechtigungsdialog oder eingeblendeter Samsung-Navigationsleiste. Nutze Testdaten ohne personenbezogene Inhalte.
- Ist ein Gerät, Konto oder Betriebssystem nicht verfügbar, führe die übrigen Prüfungen durch. Gib für die offene Prüfung Gerät, Ausgangszustand, Schritte und erwartetes Ergebnis an. Kennzeichne sie als „nicht getestet“.

## 6. App Store und Google Play

- Verwende den bestehenden Veröffentlichungsweg. Bei Expo-Projekten prüfe EAS Build, EAS Submit, Expo Workflows und den Skill `eas-app-stores`. Bei vorhandener fastlane-Konfiguration nutze die bestehenden Lanes.
- Prüfe für den konkreten Release Bundle-ID bzw. Application-ID, Version und Buildnummer, Signierung, Zielumgebung, Backend-Erreichbarkeit sowie die tatsächlich enthaltenen Berechtigungen. Gib keine Zugangsdaten im Bericht aus.
- Gleiche Berechtigungsbegründungen, Store-Datenschutzangaben und eingesetzte SDKs mit dem tatsächlichen Verhalten der App ab. Kennzeichne Angaben, für die Informationen über Backend, Dienstleister oder betriebliche Prozesse fehlen. Prüfe veränderliche Store-Anforderungen anhand der aktuellen offiziellen Apple- und Google-Dokumentation.
- Spiele den Review-Weg ab einer frischen Installation mit dem vorgesehenen Prüfkonto durch. Prüfe bei Bedarf Rollen, Beispieldaten, QR-Code, Hardware-Abhängigkeiten und Anleitungen für die Prüfer. Ein funktionierender Login genügt erst, wenn die zu prüfende Kernfunktion tatsächlich erreichbar ist.
- Unterscheide Build, Upload zu TestFlight bzw. Play Internal Testing, Einreichung zum öffentlichen Store-Review und produktive Veröffentlichung. Benenne exakt, welchen Schritt die Automatisierung ausführt. Eine externe Einreichung oder Veröffentlichung erfolgt nur, wenn mein Auftrag sie umfasst.

## 7. Arbeitsspeicher und lokal gespeicherte Daten

- Wiederhole einen typischen Ablauf mit denselben Testdaten, etwa Kamera öffnen, Foto aufnehmen, Vorschau verwerfen und zum Formular zurückkehren. Miss nach dem Aufwärmen, während der Lastspitze und nach jeder Rückkehr zum selben Ruhezustand den Prozessspeicher, etwa mit Android Studio Memory Profiler oder Xcode Instruments. Halte Gerät, Build, Anzahl der Durchläufe und Messwerte fest.
- Wenn der Ruhewert über mehrere Durchläufe weiter steigt, untersuche zurückgehaltene Objekte, Bildpuffer, Kamerasitzungen und Listener. Prüfe bei plattformübergreifenden Apps auch den nativen Speicher. Teste große Bilder auf einem speicherarmen Zielgerät auf Lastspitzen und Prozessabbrüche. Ein einzelner erhöhter Messwert reicht für die Diagnose eines Speicherlecks nicht aus.
- Ermittle Größe und Anzahl temporärer Fotos, Vorschaubilder, Downloads, Logs, Caches und lokaler Datenbankeinträge vor und nach wiederholter Nutzung. Prüfe Abbruch, erfolgreichen Upload, Netzwerkfehler und App-Neustart. Verfolge auffälliges Wachstum bis zur erzeugenden Operation und prüfe die vorgesehene Bereinigung, Größenbegrenzung oder Logrotation.
- Unterbrich einen Upload und starte die App neu. Prüfe, dass ausstehende Uploads und lokale Entwürfe erhalten bleiben, ein erneuter Versuch keine Duplikate erzeugt und entbehrliche Arbeitskopien nach bestätigtem Erfolg entfernt werden. Unterscheide bewusst gespeicherte Nutzerdaten von wiederherstellbaren Cache-Dateien.
- Simuliere knappen Gerätespeicher oder einen fehlgeschlagenen Schreibvorgang in einer isolierten Testumgebung. Prüfe, ob die App den Fehler verständlich meldet, vorhandene Daten lesbar bleiben und der Vorgang nach Freigabe von Speicher erfolgreich wiederholt werden kann. Kontrolliere anschließend auf unvollständige Dateien und fälschlich als gespeichert markierte Einträge.

## 8. Ergebnis

Berichte knapp und konkret:

- Was wurde geändert oder geprüft? Nenne die relevanten Dateien und Buildvariante.
- Welche Abläufe wurden tatsächlich ausgeführt? Nenne Gerät bzw. Simulator, Betriebssystem, Navigationsmodus und Ergebnis, soweit sie für den Test zählen.
- Welche Fehler sind reproduzierbar? Nenne Auswirkung, Schritte, erwartetes und tatsächliches Verhalten. Priorisiere Blocker vor kosmetischen Auffälligkeiten.
- Welche Prüfung ist offen und wie lässt sie sich ausführen?
- Bei einem Release: Welcher Stand ist erreicht, und welcher konkrete Befund verhindert gegebenenfalls den nächsten Schritt?

Aktueller Auftrag: $ARGUMENTS

Ohne Zusatz: Untersuche das Projekt, priorisiere die drei größten konkreten Bedien-, Speicher- oder Review-Risiken und führe die verfügbaren Prüfungen aus.
