# Nutzung und Anleitung

Die Nutzung von Mail Receptionist ist denkbar einfach - es gibt zwei Schritte zur Vorbereitung sowie als dritten Schritt die Durchführung der Analyse.

![Main Screen](https://github.com/repodiac/Mail_Receptionist/blob/main/docs/images/mail_receptionist_main_screen.png)

## 1. Einstellungen

Wie bereits im Abschnitt [Konfiguration](Konfiguration) im Detail erläutert, muss minimal der IMAP-Server, der SMTP-Server und der eMail-Accounnt (d.h. die verwendete eMail-Adresse) angegeben werden. Alle anderen Einstellungen können mit den Default-Einstellungen übernommen werden erstmal und immer noch nachträglich angepasst werden, wenn notwendig.

Was allerdings ebenfalls **geändert werden sollte**, ist der Antworttext, der jedem Absender automatisch gesendet wird. Dazu auf den Button `Einstellungen...` klicken und am unteren Rand des sich öffnenden Dialogs dann auf den Button `Antwort-Mail (Auto-Response) konfigurieren...` als nächstes klicken.

Es ist per default ein Text als Beispiel vorgegeben - dieser sollte jedoch nicht so übernommen werden, da z.B. der Praxisname, die Telefonnr. oder die Signatur allgemein fehlen. Hier können beliebige Texte eingefügt oder geschrieben werden - je nachdem was die "Standardantwort" der Praxis bei COVID-19 Impfanfragen zurzeit ist.

## 2. Positive und negative Beispiele definieren

Im zweiten Schritt sollten noch positive und - wenn möglich - negative Beispiele festgelegt werden, die der "KI" als Vergleichsmöglichkeit für COVID-19 Impfanfragen (positives Beispiel) oder keine Impfanfrage (negatives Beispiel) dienen sollen.

Dazu bietet es sich an eine "repräsentative" Auswahl von 10-20 eMails von PatientInnen als positive Beispiele auszuwählen und in den festgelegten Ordner zu kopieren. Falls gute negative Beispiele existieren (siehe Erklärung im Abschnitt [Konfiguration](https://github.com/repodiac/Mail_Receptionist/wiki/Konfiguration#folder-for-negative-examples)), sollten diese analog in den festgelegten Ordner für negative Beispiele kopiert werden. Auch hier reicht eine kleinere Anzahl vollkommen aus.

**WICHTIG**: Es muss darauf geachtet werden, dass keine falsch-positiven oder falsch-negativen Beispiele in die entsprechenden Ordner kopiert werden - dies würde dazu führen, dass die "KI" systematisch falsche Klassifikationen hervorbringt!

Unabhängig von den eigenen Beispielen, die der Nutzer festlegt, existiert ein eingebautes, mitgeliefertes Modell für sowohl positive wie negative Beispiele, welches als "Start-Konfiguration" oder Unterstützung der eigenen Beispiele dienen kann (siehe wieder [Konfiguration](https://github.com/repodiac/Mail_Receptionist/wiki/Konfiguration#use-built-in-model)). Die dort festgelegten Daten beruhen auf "künstlichen" Anfragen, d.h. keine echten eMails wurden verwendet. Dies hat bei der Entwicklung von Mail Receptionist gut funktioniert, könnte allerdings nur bedingt "praxistauglich" sein ggf. Also am besten ein paar Testläufe mit und ohne eingebautes Modell durchführen und das Ergebnis vergleichen! Das eingebaute Modell kann über den Einstellungs-Dialog jederzeit ab- oder hinzugewählt werden.

## 3. Analyse durchführen (Start und Stop)

Sind alle Einstellungen sowie Beispiele vorgenommen und ausgewählt, kann die Analyse gestartet werden. Dies geschieht durch einfachen Klick auf Button `Analyse starten`. Die Analyse kann jederzeit durch Klick auf den gleichen Button (dann mit Label `Analyse STOPPEN`) angehalten werden.

Generell ist es so angedacht, dass z.B. morgens oder bei Start des Rechners das Program gestartet wird - und dann bis zum Herunterfahren des Rechners fortlaufend im Hintergrund läuft! Es ist also nicht so konzipiert, dass mehrmals gestartet und gestoppt wird (auch wenn das natürlich möglich ist). Der Vorteil von Mail Receptionist ist ja gerade, dass das Praxisteam oder der Arzt möglichst nicht mehr mit Beantwortung und/oder Sichtung der Mails sich beschäftigen muss, sondern sich anderen Aufgaben widmen kann - Mail Receptionist werkelt die ganze Zeit im Hintergrund lautlos.

Bei Klick auf `Analyse starten` muss jeweils das eMail-Passwort neu eingegeben werden - das ist Absicht, aus Sicherheitsgründen wird das Passwort nirgends gespeichert und befindet sich ausschließlich im Arbeitsspeicher. Dort wird es nach Klick auf `Analyse STOPPEN` auch nach bester technischer Möglichkeit wieder (im Speicher) gelöscht, so dass die größtmögliche Sicherheit gewährleistet ist.

### Funktionsweise und Ablauf

Im Anhang [Technologie](technologie_und_Funktionsweise) wird genauer auf die verwendete Technologie und Funktionsweise eingegangen. Es wird jedoch, vereinfacht formuliert, folgendes bei jeder Iteration durchgeführt (abhängig vom eingestellten Zeitintervall in den Einstellungen):

1. Mail Receptionist verbindet sich mit dem eMail-Account (über IMAP)
2. Es überprüft, ob im eingestellten eMail-Ordner neue (UNSEEN) Mail vorliegen; wenn nicht, endet die Iteration, siehe 11.
3. Mail Receptionist lädt diese Mails herunter und kodiert diese, so dass diese mit bekannten Beispielen verglichen werden können
4. Es werden im eMail-Order für positive und - wenn vorhanden - im Ordner für negative Beispiele alle Mails heruntergeladen und analog zu 3. kodiert, damit diese zum Vergleich im richtigen Format vorliegen
5. Jede (neue) eMail wird einzeln mit allen positiven Beispielen auf einen Ähnlichkeitsscore mit dem eingestellten Grenzwert verglichen
6. Liegt der Score bei einem Einzelvergleich über dem Grenzwert, so wird die Mail mit allen negativen Beispielen einzeln verglichen
7. Gibt es dort einen Match, der über dem gleichen Grenzwert liegt, so wird die Mail als "falsch-positiv" betrachtet und aussortiert als NEGATIV - d.h. auch wenn es einen Match mit den positiven Beispielen gab, so wird die Mail trotzdem als "keine COVID-19 Impfanfrage" angesehen
8. Sollte es bei den negativen Beispielen KEINEN Match geben, der über dem Grenzwert liegt, so wird diese Mail als COVID-19 Impfanfrage betrachtet
9. Gemäß den Einstellungen wird diese Mail nun in den Ordner für COVID-19 Impfanfragen verschoben und/oder mit dem definierten Filter Tag im Betreff versehen
10. Ist die Einstellung aktiv, so wird dem Absender der Impfanfrage eine Auto-Response mit dem entsprechenden Text geschickt (per SMTP-Verbindung)
11. Sind alle neuen (UNSEEN) Mails entsprechend abgearbeitet, endet die aktuelle Iteration; Die Verbindung zum eMail-Server wird geschlossen
12. Es wird wieder die eingestellte Anzahl Minuten gewartet, bis die nächste Analyse bei 1. startet (dies setzt sich so lange fort, bis der Benutzer mit Klick auf Button "Analyse STOPPEN" beendet)
 