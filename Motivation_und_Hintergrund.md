# Motivation und Hintergrund

Mit der kürzlich erfolgten Freigabe der Impfpriorisierung sehen sich (Haus-)Ärzte einer wachsenden Flut von eMail- oder Telefonanfragen von Patienten, die sich gegen COVID-19 ("Corona") impfen lassen möchten, ausgesetzt. Im Allgemeinen besitzen Hausarzt-Praxen nicht das technische Know-How, um hier mit bestehenden IT-Tools effektive Prozesse selber aufzusetzen.

Desweiteren muss weiterhin jede Mail manuell geprüft werden, ob diese ggf. eine Impfanfrage enthält und ein Patient sich z.B. auf eine Warteliste setzen lassen möchte. Teilweise berichten Ärzte, dass Patienten für normale Sprechstunden oder medizinische Belange nicht mehr durchdringen bei Telefon- oder eMail-Anfragen.

Aus eigener Erfahrung weiß ich, dass hier derzeit ein Problem besteht, bei dem ich gerne helfen möchte. Aus meiner Sicht kann mittels moderner Machine Learning-Methoden ("KI" oder auf Englisch "AI") hier eine Lösung des Problems angeboten werden, die dem Arzt oder Praxisteam wieder mehr Zeit für die "wichtigen Dinge" in der Patientenversorgung lässt. Das ist das Programm Mail Receptionist.

## Vorteile

* Verringerte (im besten Fall: keine) manuelle Sichtung der "Mailflut" anlässlich der aktuellen COVID-19 Impfungen
* Automatische Antwort an den Absender wählbar
* Zeit- und Geldersparnis für den Arzt und das Praxisteam
* "KI" ohne Trainieren, keine Datenweitergabe nötig (Zero oder Few Shot Learning)
* lässt sich mit jedem eMail-Anbieter und IMAP-Account nutzen - unabhängig vom Mail-Programm (Outlook, Thunderbird, o.ä.) oder Webbrowser
* läuft automatisch im Hintergrund und prüft/analysiert in festgelegten Zeitintervallen selbstständig
* Hoher Datenschutz: Alle Analysen und Berechnungen laufen auf dem LOKALEN Rechner (keine Server, Cloud o.ä.), verschlüsselte Verbindungen zum Mail-Server, keine Speicherung des Passwortes ("Security by Design")

## Feedback

Ich freue mich jederzeit über Fragen oder Anregungen bzw. Feedback, entweder per [Issues](https://github.com/repodiac/Mail_Receptionist/issues) oder per Mail an mail-receptionist@web.de