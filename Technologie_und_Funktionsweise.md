# Technologie und Funktionsweise

In diesem Abschnitt soll die NLP- bzw. "KI"-Technologie und Funktionsweise hinter Mail Receptionist kurz erläutert werden. Für den interessierten Leser ergibt ggf. eine Internet-Suche weitere tiefergehende Einzelheiten.

## Embeddings

Mail Receptionist benutzt sogenannte "Embeddings", um beliebige Texte aus Mails so zu kodieren, dass sie untereinander vergleichbar sind. Dabei handelt es sich um "KI"-Technologie, die Texte in Vektoren umwandelt. Diese i.A. mehrere hundert Komponenten umfassenden Vektoren werden mittels tiefer neuronaler Netze ("Deep Learning") gebildet - welche wiederum mit sehr großen Textmengen, z.B. aus Common Crawl oder Wikipedia trainiert wurden.

Dabei wurde diese neuronalen Netze so trainiert, dass sie - bis zu einem gewissen Grad - die Semantik von Text verstehen können, das heißt mittels dieser Embeddings können Sätze und auch (kurze) Dokumente nun semantisch verglichen werden, d.h. nicht nur auf Wort- oder Textgleichheit, sondern auch kontextuell und inhaltlich. Dies ist ein großer Fortschritt für den Bereich Text Mining und NLP (Natural Language Processing).

Die verwendete externe Bibliothek zur Berechnung dieser Embeddings kommt von Google und heißt [Universal Sentence Encoder](https://ai.googleblog.com/2019/07/multilingual-universal-sentence-encoder.html). Wer sich für Embeddings und Text-Klassifikation im Detail interessiert, [hier](https://www.tensorflow.org/hub/tutorials/text_cookbook) eine ganz gute (technische) Erklärung von Tensorflow Hub.

## Text-Klassifikation oder Semantic Textual Similarity

Mail Receptionist nutzt nun die Embeddings von Universal Sentence Encoder als Eingabeschicht. Danach sind sowohl die zu analysierenden eMails als auch die Beispiele oder die eingebauten Embeddings ("built-in model") in der gleichen Form eines 512-Komponentenvektors.

Danach ist der Vergleich leicht: Zwei Vektoren (d.h. eMails!) können per Skalarprodukt auf textuelle Ähnlichkeit verglichen werden. Da die Vektoren bereits normiert sind auf Länge 1, ergibt sich ein Ähnlichkeitsscore, der zwischen 0 (absolute Ungleichheit) und 1 (textuelle Gleichheit, damit auch semantisch gleich) liegt. Dies ist die sogenannte [Kosinus-Ähnlichkeit](https://de.wikipedia.org/wiki/Kosinus-%C3%84hnlichkeit), eine weitverbreitete Metrik im Machine Learning und speziell beim Textvergleich.

Das Programm vergleich nun zwei Mails jeweils über Kosinus-Ähnlichkeit miteinander und bei Überschreiten des (in den Einstellungen bzw. per default) festgelegten Grenzwerts werden die Mails als "ähnlich" bzw. semantisch gleich klassifiziert. Wenn die eine Mail nun aus einer "Bibliothek" von Beispielen für COVID-19 Impfanfragen kommt, so kann man damit jegliche Mail mit einer "prototypischen" Impfanfrage vergleichen und im besten Fall andere Impfanfragen finden! Das ist die Idee und Methodik hinter Mail Receptionist.