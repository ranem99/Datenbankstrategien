ILP – Datenbankstrategien


1. Relationale vs. NoSQL Datenbanken
Szenario A: Echtzeit-Chat-Anwendung

Für eine Chat-Anwendung würde ich eine dokumentenorientierte Datenbank wie MongoDB verwenden.

Der Hauptgrund ist die Flexibilität des Schemas. In einer Chat-App können neue Funktionen wie Emojis, Reactions oder Anhänge schnell hinzugefügt werden. MongoDB erlaubt es, neue Felder ohne große Änderungen zu speichern.

Außerdem hat MongoDB hohe Schreib- und Lesegeschwindigkeit, was für viele Nachrichten pro Sekunde wichtig ist. Die Datenbank kann auch durch Sharding gut skaliert werden.

Deshalb ist MongoDB eine gute Wahl für Echtzeit-Chat-Systeme.



Szenario B: Finanztransaktionssystem

Für ein Bankensystem würde ich eine relationale Datenbank wie PostgreSQL wählen.

Der wichtigste Grund sind die ACID-Eigenschaften. Finanztransaktionen müssen korrekt und konsistent sein. Wenn eine Transaktion fehlschlägt, muss sie komplett zurückgesetzt werden.

Relationale Datenbanken unterstützen außerdem komplexe SQL-Abfragen, die für Berichte und Audits wichtig sind.



2. Polyglot Persistence

Polyglot Persistence bedeutet, dass man mehrere Datenbanken in einem System verwendet.

Zum Beispiel könnte eine E-Commerce-Plattform:

PostgreSQL für Bestellungen und Zahlungen nutzen

MongoDB für Produktkatalog und Bewertungen

Der Vorteil ist bessere Performance und Flexibilität.
Eine Herausforderung ist die höhere Systemkomplexität.
