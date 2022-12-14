# Baumkataster

Hier entsteht eine interaktive Webseite zum Betrachten der Baumdaten der Stadt Bielefeld.

## Quick Setup
Die readme.md führt die notwendigen Schritte auf und ist in folgendem Link enthalten: [readme.md](https://github.com/codeforbielefeld/baumkataster#readme)

## App starten nach dem Quick Setup

Im Quick Setup wurde eine virtuelle Umgebung erstellt. Zum Starten dieser Umgebung nutzen Sie diesen Befehl aus dem geklonten Repository.
`source ./venv/bin/activate`

Anschließend kann das Backend über folgenden Befehl gestartet werden.
`python3 manage.py runserver`

Sollten die Schemata für die Modelle in der Datenbank (Models) in ihrer Datenstruktur verändert worden sein, so müssen die neuen Datenstrukturen migriert werden. Nutzen Sie dazu folgende Befehle:
`python3 manage.py makemigrations`
`python3 manage.py migrate`