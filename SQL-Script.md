Da wir die Datenbank nicht via Git verwalten, sollte ein SQL Script angelegt werden, welches das Setup für die Datenbank der einzelnen Entwickler durchführt.

Das Script liegt unter **[wo?]/[Scriptname].sql**

Dies erstellt die Datenbank **[Name?]**, alle notwendigen Tabellen und fügt automatisch einige Testdaten ein.

Um das Script auf der lokalen Datenbank auszuführen müssen folgende Schritte durchgeführt werden:

1. Auf der Startseite von PHPMyAdmin den Eintrag "SQL" in der oberen Navigationsleiste auswählen
2. Den **gesamten** Inhalt des SQL Scripts in das Eingabefeld kopieren und auf "OK" klicken

Damit wird das Setup durchgeführt und die Testdaten werden in die Datenbank eingefügt.