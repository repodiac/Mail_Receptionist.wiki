# Technologie und Funktionsweise

In diesem Abschnitt soll die NLP- bzw. "KI"-Technologie und Funktionsweise hinter Mail Receptionist kurz erläutert werden. Für den interessierten Leser ergibt ggf. eine Internet-Suche weitere tiefergehende Einzelheiten.

## Embeddings

Mail Receptionist benutzt sogenannte "Embeddings", um beliebige Texte aus Mails so zu kodieren, dass sie untereinander vergleichbar sind. Dabei handelt es sich um "KI"-Technologie, die Texte in Vektoren umwandelt. Diese i.A. mehrere hundert Komponenten umfassenden Vektoren werden mittels tiefer neuronaler Netze ("Deep Learning") gebildet - welche wiederum mit sehr großen Textmengen, z.B. aus Common Crawl oder Wikipedia trainiert wurden.

Dabei wurde diese neuronalen Netze so trainiert, dass sie - bis zu einem gewissen Grad - die Semantik von Text verstehen können, das heißt mittels dieser Embeddings können Sätze und auch (kurze) Dokumente nun semantisch verglichen werden, d.h. nicht nur auf Wort- oder Textgleichheit, sondern auch kontextuell und inhaltlich. Dies ist ein großer Fortschritt für den Bereich Text Mining und NLP (Natural Language Processing).

Die verwendete externe Bibliothek zur Berechnung dieser Embeddings kommt von Google und heißt [Universal Sentence Encoder](https://ai.googleblog.com/2019/07/multilingual-universal-sentence-encoder.html). Wer sich für Embeddings und Text-Klassifikation im Detail interessiert, [hier](https://www.tensorflow.org/hub/tutorials/text_cookbook) eine ganz gute (technische) Erklärung von Tensorflow Hub.