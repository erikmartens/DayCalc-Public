<!--
Generated from DayCalc app legal JSON.
Do not edit manually.
Version: 1.6
Last updated: 2026-11-12
-->

# Datenschutzerklärung

---

🌍 **Dieses Dokument ist in anderen Sprachen verfügbar:**

[🇺🇸 English](../en-US/privacy-policy.md) | 🇩🇪 Deutsch

---



**Version:** 1.6

**Zuletzt aktualisiert:** 2026-11-12

## 1. Überblick

DayCalc respektiert Ihre Privatsphäre. Die App stellt Kalender-, Erinnerungs- und Datumsberechnungsfunktionen bereit und verarbeitet Ihre app-spezifischen Daten grundsätzlich auf Ihrem Gerät.

## 2. Konten, Tracking und Werbung

DayCalc erfordert kein Benutzerkonto. Die App verkauft keine personenbezogenen Daten, verwendet keine Werbe-IDs und erstellt keine Werbe- oder Trackingprofile.

## 3. Lokale Datenspeicherung

DayCalc kann folgende Daten lokal auf Ihrem Gerät speichern:

- lokale Kalender, Erinnerungslisten, Ereignisse und Erinnerungen einschließlich Namen, Farben, Titeln, Notizen, Datumsangaben, Zeitzonen, URLs, Orten, Wiederholungen, Hinweisen, Erledigungsverlauf und konkurrierenden Versionen
- unterstützte Deadline-Archive aus Version 2.3.6 bis zur geprüften automatischen Übernahme in lokale Erinnerungen sowie Abschluss- und Wiederherstellungsbelege
- Übertragungsfortschritt und Prüfnachweise einschließlich Quell- und Zielkennungen, Revisionen und schlüsselgebundener Inhaltsfingerabdrücke
- zuletzt verwendete Berechnungsergebnisse
- Kalender-Sichtbarkeits-, Darstellungs-, Sprach- und andere App-Einstellungen
- technische Zustände, die für die App-Installation und die einmalige Migration vorhandener DayCalc-Daten benötigt werden

Wenn der Zugriff auf einen Kalender oder eine Erinnerungsliste während der Bearbeitung nicht mehr verfügbar ist, können Sie einen Wiederherstellungsentwurf auf Ihrem Gerät speichern. Dieser kann Ihre Eingaben und die zum Erkennen widersprüchlicher Änderungen benötigten ursprünglichen Werte enthalten, etwa Titel, Notizen, Datumsangaben, Listen- oder Kalenderkennungen, URLs und Orte. Das Öffnen eines Entwurfs speichert ihn nicht automatisch in Kalender oder Erinnerungen. Sie können einen Entwurf löschen. Nach einer bestätigten erfolgreichen Speicherung versucht DayCalc, ihn zu entfernen; schlägt das Entfernen fehl, kann er bis zur späteren Bereinigung erhalten bleiben. Entwürfe mit einem ungeklärten Speicherergebnis bleiben auf dem Gerät, ohne die Speicherung automatisch zu wiederholen. Diese Entwürfe sind keine Kopie Ihrer Kalender- oder Erinnerungsdatenbank und werden nicht auf einen DayCalc-Server hochgeladen.

Die App und ihre Widgets teilen sich auf diesem Gerät die lokalen Organizer-Daten. Mitteilungswarteschlangen, Übertragungswiederherstellung, App-Einstellungen und Synchronisierungszustimmung bleiben gerätelokal. Diese App-Daten werden nicht für den Betrieb von DayCalc auf einen DayCalc-Server hochgeladen. Die optionale iCloud-Synchronisierung wird unten beschrieben.

## 4. Zugriff auf Kalender und Erinnerungen

Wenn Sie Kalenderzugriff erlauben, liest DayCalc die für die ausgewählten Funktionen benötigten Kalender-, Ereignis- und Kalender-Metadaten über Apples EventKit-Schnittstelle und schreibt die von Ihnen bestätigten Änderungen. Daten verbundener Kalender verbleiben im von iOS verwalteten Kalenderbestand; DayCalc kopiert nicht den gesamten Kalenderbestand in eine eigene dauerhafte Datenbank.

Wenn Sie den Zugriff auf Erinnerungen erlauben, liest und schreibt DayCalc Ihre Erinnerungen über EventKit: Liste, Titel, Notizen, URL, Ort, Beginn und Fälligkeit, Priorität, Abschlussstatus, Alarme und Wiederholungsregeln der Erinnerungen, die Sie in DayCalc ansehen oder bearbeiten. iOS gewährt den Zugriff auf Erinnerungen nur als vollen Zugriff. DayCalc verwendet ihn ausschließlich, um Erinnerungen anzuzeigen, zu erstellen, abzuschließen, zu bearbeiten und zu löschen, wenn Sie dies in der App tun. Verbundene Erinnerungen verbleiben im von iOS verwalteten Erinnerungsbestand; DayCalc kopiert den Erinnerungsbestand nicht in eine eigene dauerhafte Datenbank. Die oben beschriebenen Wiederherstellungsentwürfe können einzelne bearbeitete Werte und ihre ursprünglichen Fassungen lokal enthalten.

Wenn Sie in DayCalc einen Ort für ein Kalenderereignis oder eine Erinnerung suchen, sendet DayCalc den von Ihnen eingegebenen Suchtext über MapKit an Apples Kartendienst, um passende Orte und Adressen abzurufen. DayCalc fordert für diese Suche nicht den aktuellen Standort Ihres Geräts an. Beim Speichern kann der ausgewählte Ort über EventKit in das Ereignis oder die Erinnerung übernommen werden, bei Erinnerungen einschließlich einer von Ihnen gewählten Ankunfts- oder Verlassen-Bedingung. Apple verarbeitet die Suchanfrage nach seinen Datenschutzbestimmungen.

DayCalc wertet Kalender- oder Erinnerungsinhalte nicht für Analysen, Diagnosen, Produktentscheidungen oder Support aus und übermittelt bestehende Kalender- oder Erinnerungsinhalte nicht zu diesen Zwecken. Die oben beschriebene, von Ihnen gestartete Adresssuche sendet Ihren Suchtext an Apple Karten. Kartenvorschauen für Ereignis- und Erinnerungsorte verwenden ebenfalls Apple Karten, um das betreffende Gebiet anzuzeigen; sie fordern nicht den aktuellen Standort Ihres Geräts an.

Lokale Kalender und Erinnerungen funktionieren ohne diese EventKit-Berechtigungen. Wenn Sie ein Ereignis oder eine Erinnerung ausdrücklich zwischen einem verbundenen und dem lokalen Account kopieren oder verschieben, überträgt DayCalc die geprüften unterstützten Werte zwischen diesen Accounts. Eine in den lokalen Account importierte Kopie wird zu app-eigenem Inhalt und kann an der optionalen iCloud-Synchronisierung teilnehmen. Übertragungen mit geprüften Kopien behalten die Originale bis zu einer gesonderten Löschbestätigung. Ein CSV-Export erstellt eine temporäre Datei mit den ausgewählten oder allen lesbaren Inhalten für das von Ihnen im Systemdialog gewählte Ziel. Abbrechen ändert keine Quelle; DayCalc entfernt anschließend seine temporäre Datei. Kalender- und Erinnerungskonten sowie deren synchronisierte Dienste werden von Apple oder dem jeweiligen Kontenanbieter verwaltet und unterliegen deren Datenschutzbestimmungen. Die Berechtigungen für Kalender und Erinnerungen können jederzeit in den iOS-Einstellungen geändert werden.

## 5. Lokale Benachrichtigungen

DayCalc plant lokale Benachrichtigungen für unterstützte Hinweise lokaler Ereignisse und Erinnerungen sowie für Timer im Mitteilungsmodus. Die Anfragen können Eintragstitel und Zeitangaben enthalten und werden auf dem Gerät von iOS verwaltet. DayCalc verwendet keine Remote-Push-Benachrichtigungen zur Zustellung dieser lokalen Hinweise. Die gespeicherte Warteschlange teilt sich bis zu 64 eingeplante Anfragen und wird bei App-Ausführung nachgefüllt; Nachfüllen im Hintergrund und Zustellung sind nicht garantiert. Jedes synchronisierte Gerät verwaltet seine Hinweise selbst; ein Gerät ohne Verbindung kann noch einen älteren eingeplanten Hinweis anzeigen. Verbundene Kalender- und Erinnerungsaccounts nutzen die jeweiligen systemeigenen Mitteilungsdienste. Sie können die Mitteilungsberechtigung in den iOS-Einstellungen ändern.

## 5a. Optionale iCloud-Synchronisierung

Die Synchronisierung ist auf jedem Gerät zunächst ausgeschaltet. Wenn Sie unter Einstellungen → Präferenzen die iCloud Synchronisierung einschalten, überträgt DayCalc seine lokalen Kalender- und Erinnerungsdaten, Erledigungsverläufe, konkurrierenden Versionen sowie die für Änderungen und Löschungen erforderlichen Metadaten über Apple CloudKit in Ihre private iCloud-Datenbank. Dazu gehören unterstützte Inhalte, die Sie bewusst in den lokalen Account kopiert haben. Apple stellt diesen Speicher unter seinen iCloud-Bedingungen bereit. DayCalc synchronisiert darüber weder Ihren gesamten EventKit-Bestand noch andere App-Einstellungen, Wiederherstellungsentwürfe, Übertragungsjournale oder gerätespezifische Mitteilungsbelege. CloudKit kann stille Änderungsmitteilungen zum Aktualisieren synchronisierter Inhalte verwenden; diese sind von den lokalen Hinweisen oben getrennt.

Das Ausschalten behält lokale und Cloud-Daten; andere aktivierte Geräte können weiter synchronisieren. Abmelden, Wechseln des iCloud-Accounts oder erkanntes Entfernen von DayCalcs Cloud-Daten schaltet die Synchronisierung aus und erfordert eine neue ausdrückliche Zustimmung. Lokale Einträge bleiben verfügbar. Eindeutige Änderungen werden automatisch zusammengeführt; ungeklärte Versionen bleiben zur Prüfung erhalten. Lokales Speichern garantiert keine sofortige Cloud-Zustellung.

## 6. Diagnose- und Fehlerberichte

DayCalc speichert ein begrenztes technisches Fehlerprotokoll auf Ihrem Gerät, um Fehler untersuchen zu können. Einträge enthalten Zeitpunkt, Fehlerkategorie und -code, einen fest vorgegebenen Vorgangsnamen, Gerätemodell, Betriebssystemversion sowie App-Version und Buildnummer. Lokale Absturzeinträge können vom System bereitgestellte Absturzcodes und begrenzte Informationen zur Build- und Symbolzuordnung enthalten. iOS bestimmt, ob und wann diese Absturzberichte verfügbar werden; das Protokoll erfasst nicht jeden Absturz vollständig. DayCalc schließt Ihre Eingaben, Kalender-, Erinnerungs- und Kommunikationsinhalte, ursprüngliche Fehlermeldungen, Dateipfade, URLs, Gerätenamen sowie Nutzer- oder Installationskennungen aus seinen eigenen Protokolleinträgen aus.

Der lokale Verlauf umfasst höchstens 512 Einträge und 1 MiB codierte Protokolldaten zuzüglich des Datenbankaufwands. Einträge, die älter als sieben Tage sind, werden beim nächsten Schreiben oder Lesen des Protokolls entfernt. Die lokale Protokollierung bleibt auch bei ausgeschalteter automatischer Berichterstattung verfügbar. In der Ansicht zum Melden von Fehlern können Sie einen lesbaren JSON-Bericht öffnen. Beim Erstellen werden außerdem der gesamte und der verfügbare Gerätespeicher ermittelt, soweit verfügbar, um Speicherprobleme einzugrenzen. Diese Speicherangaben sind nur im Bericht enthalten, den Sie ansehen oder anhängen möchten; DayCalc fügt sie nicht zu automatischen Fehlermeldungen hinzu.

Ein separater Abschnitt mit ausführlichen Diagnoseinformationen erfasst fest vorgegebene Ansichts- und Aktionskategorien mit Zeitstempeln, ausgewählte inhaltsfreie Einstellungen (etwa Ansichtsmodus und Sichtbarkeitsschalter) sowie die Anzahl von Sichtbarkeitsanpassungen. Bildschirminhalte, Suchtexte, Kalender- oder Erinnerungskennungen, ausgewählte Datumsangaben und persönliche Inhalte werden nicht erfasst. Dieser Kontext bleibt ausschließlich auf Ihrem Gerät und wird niemals an Firebase gesendet. Er umfasst höchstens 200 Einträge und 256 KiB codierte Daten; Einträge, die älter als 24 Stunden sind, werden beim nächsten Schreiben oder Lesen des Kontexts entfernt. Sobald die erste Alters-, Anzahl- oder Größengrenze erreicht wird, werden die ältesten Einträge vollständig entfernt. Kontext und Fehlerverlauf haben unabhängige Grenzen. App und Widgets teilen sich den begrenzten lokalen Fehlerverlauf; Widget-Fehler werden lokal gespeichert und später nicht durch die App hochgeladen. Ausführliche Diagnoseinformationen sind im JSON-Bericht enthalten, wenn Sie ihn ansehen oder einer E-Mail anhängen.

Wenn Firebase Crashlytics in der verteilten App verfügbar ist, ist die automatische Berichterstattung standardmäßig eingeschaltet. Sie können sie unter Datenschutz oder Hilfe ausschalten. Neue von der App gemeldete Fehler werden dann nicht mehr gesendet; starten Sie die App wie angezeigt neu, um eine bereits konfigurierte Firebase-Laufzeit vollständig zu beenden. Ohne verfügbares Firebase oder dessen Konfiguration bleibt die automatische Berichterstattung deaktiviert. Durch das Ausschalten werden bereits an Google übermittelte Berichte nicht gelöscht.

Bei eingeschalteter Berichterstattung werden die gefilterten Fehlereinträge der App auch an Firebase Crashlytics gesendet. Crashlytics erfasst native Abstürze und eigenen technischen Kontext separat, darunter Aufrufstapel, Ausnahmeinformationen, Geräte-, Betriebssystem- und App-Informationen sowie Arbeitsspeicher- oder Speicherzustand. Firebase verwendet seine eigene Crashlytics-Installations-UUID, Firebase-Installations-ID und Sitzungskennungen zur Verarbeitung. Diese Berichte werden deshalb nicht als vollständig anonym bezeichnet. DayCalc übermittelt keine Nutzer-ID, Werbe-ID, Kontoprofile oder zusätzliche Installationskennung und erstellt kein app- oder geräteübergreifendes Tracking. Firebase Analytics wird nicht zur Erfassung der Produktnutzung eingesetzt.

Google verarbeitet Crashlytics-Berichte zur Fehleranalyse und Verbesserung der Stabilität. Laut Google beträgt die Aufbewahrungsfrist für Absturzinformationen und zugehörige Kennungen 90 Tage, bevor die Löschung beginnt. Einzelheiten finden Sie unter [Datenschutz und Sicherheit bei Firebase](https://firebase.google.com/support/privacy) und in [Firebases Angaben zu Apple-Plattformen](https://firebase.google.com/docs/ios/app-store-data-collection). Firebases eigene Absturzerfassung ist vom gefilterten lokalen Protokoll getrennt; beide enthalten daher nicht zwingend dieselben Informationen.

## 7. Support und externe Dienste

Wenn Sie in der Ansicht zum Melden von Fehlern „E-Mail“ wählen, fragt DayCalc, ob der JSON-Diagnosebericht angehängt werden soll. Sie können ihn anhängen, ohne ihn fortfahren oder abbrechen. Es wird keine E-Mail automatisch gesendet. Ein angehängter Bericht enthält die oben beschriebenen technischen Informationen und aktuellen Speicherangaben; Ihre E-Mail enthält außerdem die von Ihnen verwendete Absenderadresse. Prüfen Sie Bericht und Nachricht vor dem Senden.

Wenn Sie den Support per E-Mail oder über GitHub kontaktieren, werden Ihre Nachricht und alle Informationen, die Sie freiwillig beifügen, von dem jeweiligen externen Dienst verarbeitet. Fügen Sie keine Informationen bei, die Sie nicht teilen möchten.

DayCalc kann die Suche von Apple Maps verwenden oder Websites, E-Mail-Programme, GitHub oder iOS-Systemoberflächen öffnen. Diese externen Dienste liegen außerhalb der Kontrolle von DayCalc und unterliegen ihren eigenen Datenschutzbestimmungen.

## 8. Aufbewahrung und Löschung

Sie können lokale Organizer-Einträge, Wiederherstellungsentwürfe, Berechnungsverläufe und Einstellungen über die verfügbaren App-Funktionen entfernen. Die Synchronisierung behält Änderungs- und Löschbelege sowie ungeklärte Versionen für einen sicheren Abgleich. Das Löschen eines sichtbaren Eintrags entfernt nicht sofort jede historische Version. Das Löschen der App entfernt die lokal von DayCalc gespeicherten Daten vorbehaltlich des normalen iOS-Backup-Verhaltens, löscht aber keine vorhandenen DayCalc-iCloud-Inhalte. Nach einer Neuinstallation ist die Synchronisierung ausgeschaltet; ausdrückliches Einschalten kann erhaltene Cloud-Inhalte abrufen. Verwalten Sie das Entfernen von DayCalcs Cloud-Daten gesondert in den iCloud-Einstellungen von iOS. Nach Erkennen der Entfernung bleiben lokale Inhalte erhalten und benötigen vor dem erneuten Hochladen eine neue Zustimmung.

In Apple Kalender exportierte Ereignisse werden beim Entfernen von DayCalc nicht automatisch gelöscht. Verbundene Erinnerungen und geprüfte Kopien bleiben ebenfalls in ihrem Account, bis sie dort oder über eine autorisierte DayCalc-Aktion ausdrücklich gelöscht werden. Außerhalb von DayCalc gespeicherte oder geteilte Dateien unterliegen der Kontrolle des jeweiligen Ziels.

## 9. Sicherheit

Sie sind dafür verantwortlich, Ihr Gerät und Ihre verbundenen Kalender- und Erinnerungskonten mit den verfügbaren Systemschutzmaßnahmen wie Gerätecode, Touch ID oder Face ID zu schützen. Kein Speicher- oder Übertragungssystem kann vollständig sicher garantiert werden.

## 10. Kinder

DayCalc richtet sich nicht gezielt an Kinder und sammelt wissentlich keine personenbezogenen Daten von Kindern.

## 11. Änderungen

Diese Datenschutzerklärung kann aktualisiert werden, wenn sich Funktionen oder Datenverarbeitung ändern. Die aktuelle Fassung wird in der App und in den öffentlichen rechtlichen Dokumenten bereitgestellt.

## Kontakt

Bei Fragen kontaktieren Sie: [erikmartens.developer@gmail.com](mailto:erikmartens.developer@gmail.com)
