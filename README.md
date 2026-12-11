jverein.rest
-----------

REST Schnitstelle für OpenJVerein
Benötigt [jameica.webadmin](https://www.willuhn.de/products/jameica/extensions.php#jameica.webadmin)

Alle verfügbaren Services können unter [https://localhost:8080/webadmin/rest.html](https://localhost:8080/webadmin/rest.html) aufgelistet werden. Anmeldung mit admin und Masterpasswort.

Bisher sind umgesetzt:
- Beitragsgruppen anzeigen
- Mitglieder anzeigen
- Eigenschaften, Zusatzfelder, Sekundäre Beitragsgruppen, Zusatzbeiträge von Mitgliedern anzeigen
- Erstellen und Ändern von Mitgliedern
- Zusatzbeiträge erstellen

Kompilierung + Paketierung
--------------------------

Das Projekt kann mit Maven gebaut und verpackt werden.

Für die Produktion der ausführbaren JAR-Datei dient:

```sh
mvn compile
```

Für die Kompilierung der JAR-Datei und Paketierung zusammen mit der plugin.xml dient:

```sh
mvn package
```

Das Paket liegt anschließend in `releases/<Versionsnummmer>/jverein.rest.zip`.

Installation
------------

Das Paket kann in Jameica manuell als Plugin installiert werden.

Lizenz
------

jverein.rest steht unter der [GPLv3](https://www.gnu.org/licenses/gpl-3.0.html).
