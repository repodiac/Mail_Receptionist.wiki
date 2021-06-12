# Konfiguration

Prinzipiell sind keine Einstellungen anzupassen (die eingestellten default-Werte sollten erstmal funktionieren) bis auf
* IMAP- (`imap server`)
* bzw. SMTP Server-Adresse (`smtp server`)
* und eMail-Adresse (`login mail address`).

![Settings](https://github.com/repodiac/Mail_Receptionist/blob/main/docs/images/mail_receptionist_settings.png)

Im folgenden werden alle Einstellungen aus dem Dialog "Einstellungen" im Detail erklärt.

### imap server

Hier wird die Adresse des IMAP-Servers für den eMail-Empfang angegeben. Typischerweise unterstützen alle eMail-Anbieter heutzutage das Format IMAP. Ein weiteres Format, jedoch hier nicht unterstützt, ist POP3.

### imap port

Hier ist der SSL/TLS-verschlüsselnde Port des obigen IMAP-Servers gemeint, i.A. 993 (default).

### smtp server

Hier analog die SMTP-Adresse des eMail-Servers zum Versenden von Mails (für die Auto-Responsemails benötigt) angeben.

### smtp port

Das ist der Port für SSL/TLS-verschlüsselnden eMail-Versand, i.A. 465 (default).

### login mail address

Hier die eMail-Adresse des Accounts eingeben, der von Mail Receptionist regelmäßig analysiert werden soll. Üblicherweise kann man sich mit der Adresse auch beim eMail-Account einloggen (natürlich wird zusätzlich noch das Passwort benötigt, welches explizit nicht gespeichert wird von Mail Receptionist, sondern jeweils neu eingegeben werden muss!).

### check mail every .. minutes

Hier wird die Minutenzahl angebeben, in welchem Abstand sich das Programm mit dem Mail-Server (siehe oben, `imap server`) verbinden soll, um nach neuen ("UNSEEN") eMails zu suchen, die in der Zwischenzeit im Postfach angekommen sind und analysiert werden sollen. Erforderliches Minimum ist 1 Minute, üblicherweise sind solche Intervalle 5 (default) bis 10 Minuten lang.

### default mail folder

Das Postfach (i.A. `INBOX` (default) oder "Eingang" genannt), welches im Intervall (siehe `check mail every .. minutes`) überprüft wird und von dem neue Mails analysiert werden. Prinzipiell kann hier jeder existierende IMAP-Ordner des eMail-Accounts angegeben werden, aber es empfiehlt sich, das Eingangs-Postfach zu wählen mit der Default-Einstellung `INBOX`.

### folder for positive examples

Ein IMAP-Ordner (kann auch eine Ordner-Hierarchie sein, wenn der IMAP-Server dies unterstützt), der bzw. die ggf. vom Programm erst erstellt wird, sollte er/sie noch nicht existieren. In diesem Ordner werden vom Nutzer *positive* Beispiele für COVID-19 Impfanfragen hinterlegt.

**Positive Beispiele** sind echte Mails von PatientInnen, die sich an die Praxis gewandt haben, um eine COVID-19 Impfung zu erhalten bzw. sich danach zu erkundigen etc. Diese Mails werden von Mail Receptionist als zutreffende (daher "positiv") Beispiele verwendet, um eine neue Mail, die ebenfalls eine COVID-19 Impfanfrage darstellt, richtig als solche zu klassifizieren.

### folder for negative examples

Ein IMAP-Ordner (kann auch eine Ordner-Hierarchie sein, wenn der IMAP-Server dies unterstützt), der bzw. die ggf. vom Programm erst erstellt wird, sollte er/sie noch nicht existieren. In diesem Ordner werden vom Nutzer *negative* Beispiele für COVID-19 Impfanfragen hinterlegt.

**Negative Beispiele** sind im Optimalfall echte Mails von PatientInnen, die sich an die Praxis gewandt haben und zwar Anfragen enthalten, die jedoch **nicht** mit einer COVID-19 Impfanfrage kontextuell in Verbindung stehen. Der Grund ist, dass das Programm diese Beispiele verwendet, um falsch-positive Ergebnisse zu vermindern (im besten Fall zu verhindern). Es gibt immer Grenzfälle, die semantisch *ähnlich* zu einer COVID-19 Impfanfrage sind, jedoch keine derartige darstellen. Z.B. könnte sich ein Patient zum Thema Corona informieren wollen oder wissen wollen, welcher Impfstoff der beste ist usw. Diese Art von Anfrage ist schwer von einer Impfanfrage **für Mail Receptionist** zu unterscheiden, wenn nur positive Beispiele vorliegen. Dazu sind diese Mail inhaltlich meistens zu ähnlich für eine KI. Daher - wenn verfügbar - ist es nützlich, wenn diese *negativen* Beispiele gesondert vorliegen und vom Programm verwendet werden können um sicherer zu sein, dass die vorliegende Mail entweder eine COVID-19 Impfanfrage darstellt oder vielleicht doch eher nicht bzw. als falsch-positive Klassifikation sich herausstellt.

Diese Option ist optional, im Gegensatz zu den positiven Beispielen, welche verpflichtend sind. Ggf. können beide (positive und negative) Beispielarten weggelassen werden, wenn ausschließlich die mitgelieferten (`built-in`) Modelle verwendet werden sollen (siehe weiter unten, `use built-in model`).

### filtered folder

Entweder `filered folder` oder `filter tag` muss angegeben werden - beide zusammen sind natürlich auch möglich.

Hier wird der IMAP-Ordner angegeben, in den positiv klassifizierte eMails einsortiert (d.h. verschoben) werden.

### filter tag

Entweder `filered folder` oder `filter tag` muss angegeben werden - beide zusammen sind natürlich auch möglich.

Der Text stellt das Präfix dar, das vor jeder Betreffzeile einer positiv klassifizierten eMail eingefügt wird, ähnlich einem SPAM-Filter. D.h. bspw. wenn der Text `COVID-19 Impfanfrage` heißt, wird der beispielhafte Betreff einer eMail `Impfen?`, die als COVID-19 Impfanfrage von Mail Receptionist erkannt wurde, in `[COVID-19 Impfanfrage] Impfen?` geändert.

### use built-in model

Ist diese Checkbox aktiv, wird das mitgelieferte ("built-in") Vergleichs-Modell verwendet. Dies kann sowohl **zusammen** mit eigenen Beispielen (sowohl positive als auch negative) wie oben beschrieben verwendet werden, als auch **alleine** ohne eigene Beispiele. In jedem Fall handelt es sich um eine kleine Auswahl von künstlichen Beispielen für COVID-19 Impfanfragen (positive und negative), die im Entwicklungsprozess zu stabilen und präzisen Klassifikationen geführt haben. Im Alltag empfiehlt es sich ggf. als Unterstützung von eigenen Beispielen, aber vermutlich nicht als alleinige Quelle zum Vergleichen - allerdings sollte dies am besten einfach testweise überprüft werden in der Anfangsphase der Nutzung, um hier ein "Gefühl" für die Qualität zu bekommen im konkreten Anwendungsfall.

### threshold

Der Regler beschreibt den internen Grenzwert (engl. `threshold`), der entscheidet, ob eine eMail als COVID-19 Impfanfrage (positive Klassifikation) oder nicht (negative Klassifikation) eingestuft wird. Bei der Berechnung entsteht für jede Mail ein Score, der zwischen 0 und 100% liegt. Liegt der Wert über dem Grenzwert, erfolgt die Klassifikation als COVID-19 Impfanfrage - das schließt falsch-positive Klassifikationen ein, also Mails, die *keine* COVID-19 Impfanfrage beinhalten, aber fälschlicherweise vom Programm als solche eingestuft wurden.

Die Reglereinstellung sollte i.A. nicht geändert werden, da sie einen guten Kompromiss darstellt wie die Erfahrungen während der Entwicklung von Mail Receptionist gezeigt haben. Hat man jedoch trotz guter Qualität bei den positiven und ggf. auch negativen Beispielen (schließt eine ausreichende Anzahl mit ein) zu viele falsch-positive oder falsch-negative Klassifikationen im Ergebnis, so kann man versuchen, die Trennschärfe dadurch zu erhöhen, dass man den Regler entweder weiter nach rechts (vermindert falsch-positive Ergebnisse i.A.) oder weiter nach links (vermindert falsch-negative Ergebnisse i.A.) schiebt.

Generell muss dies aber als "Experiment" verstanden werden, allgemeingültige Regeln lassen sich hier nicht ableiten und es muss immer im Zusammenspiel mit den Beispielen (Qualität und Anzahl müssen stimmen) verstanden werden.

### send auto-response mail

Mit dieser Checkbox wird festgelegt, ob dem Absender automatisch eine vorgefertigte eMail ("Auto-Response") zurückgeschickt wird, wenn er sich mit einer eMail an die Praxis gewendet hat **und** diese von Mail Receptionist als COVID-19 Impfanfrage klassiifiziert wurde.

Der Inhalt der Mail wird über den Dialog mit Klick auf Button `Antwort-Mail (Auto-Response) konfigurieren...` eingestellt, ein einfaches Textfeld, in den beliebiger Text eingegeben werden kann.