# Datenschutz

Mir ist bekannt, dass Datenschutz speziell im medizinischen Umfeld absolute Priorität hat. Daher wurde Mail Receptionist mit den besten Absichten und einem hohen Sicherheitsniveau seitens Datenschutz und Sicherheit entworfen ("Privacy bzw. Security by Design").

* Alle Berechnungen erfolgen **ausschließlich** auf dem ausführenden, lokalen Rechner - keine externen Server oder Cloud-Dienste werden in Anspruch genommen oder sind beteiligt in irgendeiner Form
* Mail Receptionist verhält sich wie ein regulärer eMail-Client - mit dem Unterschied, dass sowohl Verbindungen zum IMAP- wie auch zum SMTP-Server nur mittels verschlüsselter Verbindung (es wird TLS 1.2 bevorzugt) erfolgen können ("Ende-zu-Ende verschlüsselte Verbindung")
* Das Passwort wird bei jedem Start der Analyse erneut abgefragt - der Grund ist, dass das Passwort so kurz wie nötig im Speicher vorliegen soll und daher immer gelöscht wird, wenn die Analyse gestoppt wird (aus technischen Gründen der Laufzeitumgebung mit Python und externen Bibliotheken kann jedoch leider nicht ganz ausgeschlossen werden, dass es für die gesamte Dauer des Programms im Speicher vorliegt)
* das Passwort wird daher explizit **nicht** auf Datenträgern gespeichert

Da der gesamte Quelltext des Programm vorliegt, kann jederzeit von Externen geprüft werden, ob es etwaige Sicherheitslücken gibt. Sollte Ihnen diesbezüglich etwas auffallen, freue ich mich über eine Benachrichtigung selbstverständlich (oder einen Pull Request ;-)