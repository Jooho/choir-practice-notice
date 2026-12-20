# Datenschutzerklärung

Version 11 — gültig ab 15. Dezember 2026

> Dieses Dokument wurde vom Entwickler in Anlehnung an frei lizenzierte Richtlinien verfasst. Es wurde nicht von einem Anwalt geprüft.

> Dieses Dokument ist eine Übersetzung der englischen Datenschutzerklärung. Sie soll dir das Verständnis erleichtern. Wenn diese Übersetzung vom englischen Text abweicht, gilt der englische Text.

## 1. Kurzfassung

ChoirNote hat keine Benutzerkonten und erstellt kein persönliches Profil. Deine Noten bleiben auf deinem Gerät. Ein Foto oder eine Seite einer PDF-Datei verlässt dein Gerät nur, um vom Erkennungsserver gelesen oder geprüft zu werden, und dieser löscht es, sobald er geantwortet hat. Um zu prüfen, ob auf einem Foto zwei Lieder gemischt sind, wird das Foto gleich nach dem Hinzufügen an den Server gesendet. Fotos werden nicht gespeichert. Der Erkennungsserver wird vom Entwickler betrieben. Die App zeigt Werbung, die von Google geliefert wird, und Google erhebt dafür einige Informationen von deinem Gerät (Abschnitt 7). Wenn in der App ein Fehler auftritt, wird ein kurzer Fehlerbericht ohne deine Noten oder Fotos über Google an den Entwickler gesendet (Abschnitt 5). Der Entwickler betreibt keine eigenen Analysen und verkauft deine Daten nicht.

## 2. Wer verantwortlich ist

ChoirNote wird von einer einzigen Person entwickelt und betrieben, einem Einzelentwickler, nicht von einer Firma. Der Entwickler ist für die hier beschriebenen Daten verantwortlich.

Kontakt: jay.lee.public@gmail.com

## 3. Was auf deinem Gerät gespeichert wird

- Die Lieder, die aus deinen Fotos erstellt wurden, und deine Korrekturen.
- Die Originalfotos, damit du beim Korrigieren vergleichen kannst.
- Lieder aus der Bibliothek, die du in deine eigenen Noten kopiert hast, und deine Änderungen daran.
- Eine Zahl, die die App zufällig erzeugt hat und anhand derer der Server deine Fotos zählt (siehe Abschnitt 5).
- Deine Einstellungen (Sprache, Farben, Klang, Sammlungen, Vibration beim Tippen, Sperre der Bildschirmdrehung).
- Deine Auswahl für jedes einzelne Lied, zum Beispiel das Tempo.
- Ton- und Videodateien, die du selbst speicherst, im Ordner „Download“ deines Geräts.
- Die Tatsache, das Datum und die Version deiner Zustimmung zu den Bedingungen.

Diese Daten bleiben im privaten Speicher der App, mit Ausnahme der Dateien, die du im Ordner „Download“ speicherst. Der Entwickler kann nichts davon sehen. Die App kopiert diese Daten weder zum Entwickler noch zu einem Cloud-Dienst.

Sicherungsdateien werden nur erstellt, wenn du eine anforderst, und gelangen nur dorthin, wohin du sie schickst. Eine Sicherungsdatei enthält deine Lieder und Fotos.

## 4. Was an den Erkennungsserver gesendet wird und warum

Wenn du Noten hinzufügst, wird jedes Foto oder jede Seite einer PDF-Datei, die in ein Bild umgewandelt wurde, über eine verschlüsselte Verbindung an den Erkennungsserver gesendet. Der Zweck ist, daraus Noten und Text für dich zu machen und ein Foto auf ein zweites Lied zu prüfen (siehe unten). Große Bilder werden vorher verkleinert. Ein Bild, das schon klein ist, wird unverändert gesendet. Daher werden Angaben, die dein Handy oder deine Kamera in der Datei gespeichert hat, zum Beispiel das Datum, das Gerätemodell oder, wenn deine Kamera ihn aufzeichnet, der Ort, mitgesendet; der Server liest und speichert diese Angaben nicht.

Um zu prüfen, ob auf einem Foto zwei Lieder gemischt sind, wird jedes Foto gleich nach dem Hinzufügen (einige Sekunden später) an den Server gesendet, bevor du es lesen lässt, und auch dann, wenn du es danach nicht lesen lässt. Der Server sucht nur, wo auf der Seite Liedüberschriften wie eine Liednummer und ein Titel stehen, antwortet und löscht das Foto sofort. Fotos werden nicht gespeichert.

Bei einer PDF-Datei wird auch der auf ihren Seiten gedruckte Text gesendet, zum Beispiel der Titel, der Liedtext und die Namen des Komponisten und des Textdichters, weil er dem Server hilft, den Text richtig zu lesen.

Abgesehen davon und vom eigenen Zugangscode der App wird nichts gesendet: kein Name, kein Konto und keine Kontaktdaten. Der Server:

- behält das Foto nur, solange es gelesen oder geprüft wird, und löscht es dann,
- sendet die erkannten Noten und Liedtexte an die App zurück,
- behält keine Kopie des Fotos oder des Ergebnisses,
- verwendet deine Fotos nicht zum Trainieren von KI-Systemen.

Fotos werden nur von Software gelesen; kein Mensch sieht sie an.

Ein Foto von Noten enthält normalerweise keine persönlichen Informationen. Bitte sende keine Fotos, auf denen Menschen zu sehen sind, und keine Seiten mit privaten handschriftlichen Notizen, die dein Gerät nicht verlassen sollen.

Die Bibliothek ist in der App enthalten. Wenn du Lieder aus der Bibliothek öffnest, abspielst, kopierst oder bearbeitest, wird nichts an den Server gesendet.

Beim Öffnen liest die App außerdem einen kurzen öffentlichen Hinweis von GitHub, einem Dienst zum Bereitstellen von Dateien. Der Hinweis nennt Lieder, die aus der Bibliothek entfernt wurden, und die älteste Version der App, die noch verwendet werden darf. Um ihn zu lesen, wird nichts über dich oder deine Lieder gesendet; wie bei jedem Download sieht GitHub die IP-Adresse der Anfrage.

## 5. Technische Angaben zu Anfragen

Wie bei jedem Internetdienst sehen der Server und das vorgeschaltete Netzwerk die technischen Angaben jeder Anfrage, zum Beispiel die Uhrzeit und die IP-Adresse. Der Server schreibt diese nicht auf. Er merkt sich nur für etwa eine Stunde in seinem Arbeitsspeicher, wie viele Fotos von einer Adresse gekommen sind, damit niemand ihn überlasten kann. Die Notizen, die er zur Fehlersuche schreibt, enthalten keine Adresse und keinen Teil deines Fotos. Mit jedem Foto sendet die App außerdem eine Zahl, die sie auf deinem Gerät zufällig erzeugt hat. Die Zahl sagt nichts über dich oder dein Gerät aus. Der Server verwendet sie nur, um die Fotos jedes Geräts getrennt zu zählen, damit Personen, die sich einen Internetanschluss teilen, einander nicht den Anteil wegnehmen, und er vergisst auch diese Zahl nach etwa einer Stunde.

Die Verbindung erreicht den Server über Cloudflare, ein Netzwerkunternehmen, das den Server vor Angriffen und Überlastung schützt. Die verschlüsselte Verbindung von deinem Gerät endet bei Cloudflare, das jede Anfrage, einschließlich des Fotos, an den Server weiterleitet. Die Systeme von Cloudflare verarbeiten das Foto daher auf seinem Weg und sehen die technischen Angaben der Anfrage. Cloudflare tut dies nach seiner eigenen Datenschutzerklärung: https://www.cloudflare.com/privacypolicy/

Dies dient nur dazu, den Dienst am Laufen zu halten und Missbrauch zu verhindern. Es wird nicht verwendet, um dich zu identifizieren, nicht mit anderen Daten zusammengeführt und nicht verkauft. Die Internetunternehmen, die die Verbindung übertragen, können nach ihren eigenen Regeln eigene Aufzeichnungen aufbewahren.

### Fehlerberichte

Wenn in der App etwas schiefgeht, sendet sie über Firebase Crashlytics, einen Dienst von Google, einen kurzen Fehlerbericht an den Entwickler, damit der Fehler gefunden und behoben werden kann. Ein Bericht sagt, was schiefgegangen ist und an welcher Stelle im eigenen Code der App, welche Version der App es war und welcher Bildschirm geöffnet war. Er sagt auch einiges über das Gerät: das Modell, die Systemversion, die Sprache, den freien Arbeitsspeicher und Speicherplatz und wie das Gerät gedreht war. Crashlytics gibt jeder Installation der App eine zufällige Nummer, damit Berichte vom selben Handy zusammen gezählt werden können; sie ist nicht dein Name und nicht deine Werbe-ID.

Ein Bericht enthält niemals deine Noten, Fotos, Liedtitel, Liedtexte, Dateinamen oder die Antworten des Servers. Text, der in einer Fehlermeldung zitiert wird, wird vor dem Senden entfernt.

Berichte werden erst gesendet, nachdem du diesen Bedingungen zugestimmt hast. Du kannst sie jederzeit in den Einstellungen der App unter „Fehlerberichte“ ausschalten; noch nicht gesendete Berichte werden dann gelöscht. Google bewahrt die Berichte 90 Tage lang auf und verarbeitet sie nach seiner eigenen Datenschutzerklärung: https://policies.google.com/privacy  Wie Firebase mit Daten umgeht: https://firebase.google.com/support/privacy

## 6. E-Mails, die du sendest

Wenn du dem Entwickler schreibst, zum Beispiel mit einer Frage oder einer Urheberrechtsmeldung, erhält der Entwickler deine E-Mail-Adresse und alles, was du schreibst. Dies wird nur verwendet, um dir zu antworten und dein Anliegen zu bearbeiten. Urheberrechtsmeldungen werden so lange aufbewahrt, wie sie möglicherweise benötigt werden, um zu zeigen, was gemeldet und was unternommen wurde. Andere Nachrichten werden gelöscht, wenn sie nicht mehr benötigt werden. Du kannst verlangen, dass deine Nachrichten gelöscht werden.

Der Inhalt einer Urheberrechtsmeldung kann an die Quelle des Materials weitergegeben werden, wie in der Urheberrechtsrichtlinie erklärt. Deine Kontaktdaten werden nur weitergegeben, wenn du zustimmst.

## 7. Werbung

Die App zeigt Werbung, die von Google AdMob geliefert wird, einem Dienst von Google. Eine Werbung im Vollbild kann erscheinen, wenn du die App öffnest und hin und wieder, wenn du zu deiner Notenliste zurückkehrst, nicht aber, während die App Noten liest, und nicht auf dem Bildschirm, auf dem du Noten liest und abspielst. Wenn du mehr kostenlose Seiten möchtest, kannst du dir freiwillig eine Werbung bis zum Ende ansehen; dafür liest die App weitere Seiten kostenlos für dich, und manche Werbung erscheint einige Stunden lang nicht. Die App zählt allein auf deinem Gerät, wie viele Seiten sie heute für dich gelesen hat, wie viele sie kostenlos lesen wird und wann zuletzt eine Werbung gezeigt wurde; diese Zählungen werden nirgendwohin gesendet. Deine Noten, Fotos und Liedtitel werden niemals an Google gegeben.

Um Werbung anzuzeigen und zu zählen und um Betrug zu verhindern, kann die Software von Google in der App Folgendes erheben:

- die Werbe-ID deines Geräts,
- deine IP-Adresse, aus der sich ein ungefährer Standort (Land oder Stadt) ermitteln lässt,
- Informationen über dein Gerät, zum Beispiel Modell, Systemversion, Sprache und Bildschirmgröße,
- welche Werbung angezeigt wurde und ob du sie angetippt hast,
- technische Informationen darüber, wie die Werbesoftware läuft, einschließlich Abstürzen.

Google erhält diese Informationen direkt; der Entwickler sieht sie nicht und erhält nur Gesamtzahlen, zum Beispiel wie viele Werbungen angezeigt wurden und was sie eingebracht haben. Google verwendet sie nach seiner eigenen Datenschutzerklärung: https://policies.google.com/privacy  Wie Google Informationen aus Apps verwendet, die seine Werbung anzeigen: https://policies.google.com/technologies/partner-sites

Deine Wahlmöglichkeiten:

- Wo das Gesetz es verlangt, fragt die App nach deiner Entscheidung, bevor Werbung angezeigt wird, und du kannst sie später in den Einstellungen der App ändern.
- In den Einstellungen deines Geräts (Google, dann Anzeigen) kannst du deine Werbe-ID zurücksetzen oder löschen. Ohne sie richtet sich die Werbung nicht nach deinen Interessen.
- Je nach deiner Entscheidung und deiner Region kann sich die Werbung nach deinen Interessen richten oder nur nach allgemeinen Dingen wie der App, die du gerade verwendest, und deinem ungefähren Standort.

Manche Gesetze bezeichnen die Weitergabe von Daten an einen Werbedienst als „Verkauf“ oder „Teilen“. Der Entwickler erhält kein Geld für deine Daten als solche, sondern nur für angezeigte Werbung. Wenn dir dein Recht erlaubt, eine solche Weitergabe abzulehnen, nutze die oben genannten Wahlmöglichkeiten oder schreibe dem Entwickler.

## 8. Wer sonst beteiligt ist

- **Hosting und Netzwerk.** Der Erkennungsserver läuft auf dem eigenen Computer des Entwicklers, nicht bei einem Hosting-Unternehmen. Die Internetunternehmen, die ihn verbinden, darunter Cloudflare, übertragen die Anfragen und sehen die in Abschnitt 5 beschriebenen technischen Angaben.
- **E-Mail.** Die Kontaktadresse ist eine Gmail-Adresse, daher werden Nachrichten, die du sendest, von Google als E-Mail-Anbieter verarbeitet.
- **App-Store.** Der Store, aus dem du die App installiert hast, führt nach seiner eigenen Datenschutzerklärung eigene Aufzeichnungen über Installationen und Updates. Der Entwickler kann Gesamtzahlen aus dem Store sehen, zum Beispiel die Zahl der Installationen und Absturzberichte, aber nicht, wer du bist.
- **Behörden.** Informationen werden nur an Behörden gegeben, wenn das Gesetz es verlangt. Der Entwickler hat nur sehr wenig, was herausgegeben werden könnte.

- **Werbung.** Google, wie in Abschnitt 7 beschrieben.
- **Fehlerberichte.** Google, über Firebase Crashlytics, wie in Abschnitt 5 beschrieben.
- **Der Hinweis.** GitHub, das den in Abschnitt 4 beschriebenen kurzen öffentlichen Hinweis bereitstellt.

Abgesehen davon verkauft, vermietet oder teilt der Entwickler keine Daten mit anderen.

## 9. Wo sich der Server befindet

Der Erkennungsserver kann sich in einem anderen Land befinden als du. Du kannst den Entwickler fragen, wo er sich gerade befindet.

ChoirNote wird auf der ganzen Welt verwendet. Wenn du Noten hinzufügst, gelangt dein Foto zum Server, um geprüft und gelesen zu werden, und wird dort jedes Mal gleich danach gelöscht. In dem Land, in dem sich der Server befindet, können andere Datenschutzregeln gelten als in deinem Land. Da das Foto nicht aufbewahrt und kein persönliches Profil erstellt wird, hält der Entwickler das Risiko für gering. Wenn du nicht möchtest, dass ein Foto dein Land verlässt, füge keine Noten per Foto hinzu; die Bibliothek und Lieder, die schon auf deinem Gerät sind, funktionieren ohne den Server.

## 10. Was nicht erhoben wird

Die App fragt nicht nach deinem Namen, deiner E-Mail-Adresse, deinen Kontakten oder deinem Standort. Der Entwickler betreibt keine eigenen Analysen. Die einzige fremde Software, die Informationen erhebt, sind die in Abschnitt 7 beschriebene Werbesoftware und die in Abschnitt 5 beschriebenen Fehlerberichte.

## 11. Berechtigungen und Gerätefunktionen

- **Kamera und Fotos:** Die App verwendet die Kamera oder die Bildauswahl deines Geräts. Sie erhält nur die Bilder von Noten, die du auswählst.
- **Netzwerk:** um den Erkennungsserver zu erreichen, den Hinweis zu lesen und Werbung zu laden.
- **Werbe-ID:** wird von der Werbesoftware verwendet, wie in Abschnitt 7 erklärt.
- **Vibration:** für die kurze Vibration beim Tippen. Du kannst sie in den Einstellungen ausschalten. Es werden keine Daten erhoben.
- **Im Hintergrund weiterarbeiten:** damit das Lesen deiner Fotos nicht abbricht, wenn du den Bildschirm verlässt. Es werden keine Daten erhoben.
- **Sperre der Bildschirmdrehung:** verhindert, dass sich der Bildschirm dreht, während du übst. Es werden keine Daten erhoben.

## 12. Dateien, die du teilst

Lieddateien, Tondateien, Videos und Sicherungsdateien verlassen die App nur, wenn du sie über die Teilen-Funktion deines Geräts exportierst oder teilst, und zwar an das Ziel, das du auswählst. Was dort mit ihnen geschieht, richtet sich nach diesem Dienst und nach der Person, die sie erhält. Eine Lieddatei, die du teilst, enthält nur die Noten und den Text; deine Fotos sind nicht darin enthalten. Eine Sicherungsdatei enthält deine Lieder und deine Fotos.

## 13. Wie lange Daten aufbewahrt werden

- **Auf deinem Gerät:** bis du das Lied löschst, die Daten der App löschst oder die App deinstallierst. Dateien im Ordner „Download“ und Sicherungsdateien bleiben, bis du sie selbst löschst.
- **Fotos auf dem Server:** nur für den Moment, in dem sie gelesen oder geprüft werden.
- **Technische Angaben einer Anfrage:** etwa eine Stunde, nur im Arbeitsspeicher; siehe Abschnitt 5.
- **E-Mail:** siehe Abschnitt 6.
- **Fehlerberichte:** werden von Google 90 Tage lang aufbewahrt; siehe Abschnitt 5.
- **Informationen für Werbung:** werden von Google nach seinen eigenen Regeln aufbewahrt; siehe Abschnitt 7.

## 14. Sicherheit

- Fotos werden über eine verschlüsselte Verbindung zu Cloudflare übertragen, das sie an den Server weiterleitet (Abschnitt 5).
- Der Server behält keine Fotos oder Ergebnisse, daher gibt es keinen Bestand an Noten von Nutzern, der nach außen gelangen könnte.
- Die Daten auf deinem Gerät befinden sich im privaten Speicher der App und werden durch dein Gerät geschützt. Verwende eine Bildschirmsperre, um sie zu schützen.
- Sicherungsdateien und exportierte Dateien werden von der App nicht verschlüsselt. Bewahre sie an einem sicheren Ort auf.

Kein System ist vollkommen sicher. Wenn der Entwickler von einem Problem erfährt, das die Daten von Nutzern betrifft, wird der Entwickler es beheben und die Nutzer auf geeignete Weise informieren, zum Beispiel in der App oder auf der Seite mit dem Quellcode.

## 15. Deine Wahlmöglichkeiten und deine Rechte

Die meisten deiner Daten hast du selbst in der Hand:

- **Ansehen und ändern:** Deine Lieder, Fotos und Einstellungen sind in der App, wo du sie ansehen und bearbeiten kannst.
- **Mitnehmen:** Erstelle eine Sicherungsdatei oder teile eine Lieddatei.
- **Löschen:** Lösche ein Lied in der App oder deinstalliere die App, um alles zu entfernen, was darin gespeichert ist.

Für das Wenige, das der Entwickler möglicherweise hat (E-Mails, die du gesendet hast, und Fehlerberichte), kannst du beim Entwickler Folgendes verlangen. Für Informationen, die Google für Werbung aufbewahrt, nutze die Wahlmöglichkeiten in Abschnitt 7 oder die eigenen Werkzeuge von Google.

- Auskunft, was über dich gespeichert ist,
- eine Kopie davon,
- die Berichtigung,
- die Löschung,
- die Beendigung oder Einschränkung der Verwendung.

Schreibe an jay.lee.public@gmail.com. Der Entwickler antwortet so schnell wie möglich, meist innerhalb weniger Tage und in jedem Fall innerhalb eines Monats. Der Server speichert keine Aufzeichnungen über Anfragen, daher gibt es normalerweise nichts über deine Nutzung der App, was der Entwickler nachsehen könnte.

Die Wahrnehmung dieser Rechte kostet nichts, und du wirst deswegen nicht anders behandelt. Je nachdem, wo du lebst, kannst du auch das Recht haben, dich bei deiner örtlichen Datenschutzbehörde zu beschweren.

## 16. Kinder

Die App ist für Erwachsene gemacht und richtet sich nicht an Kinder. Die Werbung ist auf Inhalte beschränkt, die für ein allgemeines Publikum geeignet sind. Der Entwickler verlangt von niemandem persönliche Daten. Kinder sollten die App mit dem Einverständnis eines Elternteils oder Vormunds verwenden, wie es in den Nutzungsbedingungen steht. Wenn du glaubst, dass ein Kind dem Entwickler per E-Mail persönliche Informationen gesendet hat, schreibe dem Entwickler, und sie werden gelöscht.

## 17. Änderungen

Diese Datenschutzerklärung kann aktualisiert werden. Die Versionsnummer und das Datum oben zeigen, welche Version gilt. Wenn Analysen, Benutzerkonten, Online-Sicherungen, ein Server, der Daten aufbewahrt, oder ein anderer Werbedienst hinzukommen, wird diese Datenschutzerklärung aktualisiert, bevor diese Versionen veröffentlicht werden, und die App wird erneut um Zustimmung bitten, wenn die Änderung wichtig ist.

## 18. Kontakt

Fragen, Anliegen und Beschwerden zum Datenschutz: jay.lee.public@gmail.com

Teilweise übernommen aus den Open-Source-Richtlinien von Basecamp (https://github.com/basecamp/policies) / CC BY 4.0
