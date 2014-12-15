Da wir die Datenbank nicht via Git verwalten, sollte ein SQL Script angelegt werden, welches das Setup für die Datenbank der einzelnen Entwickler durchführt.

Das Script zu Erstellung der Datenbank liegt **[hier](../blob/master/02_Entwurf/re_create_EDMA.sql)**.  
Das Script zum importieren der Testdaten ligt **[hier](../blob/master/02_Entwurf/testdaten.sql)**.

Diese erstellen die Datenbank **EDMA**, alle notwendigen Tabellen und fügen automatisch einige Testdaten ein.

Um die Scripte auf der lokalen Datenbank auszuführen, müssen folgende Schritte durchgeführt werden:

1. Auf der Startseite von PHPMyAdmin den Eintrag "Importieren" in der oberen Navigationsleiste auswählen
2. Das **re_create_EDMA.sql** auswählen und "OK" klicken. Dadurch wird die Datenbank angelegt.
3. Um auch die Testdaten zu importieren zu Erst auf die erstellte EDMA-Datenbank gehen und dann wieder auf "Importieren" gehen und **testdaten.sql** auswählen und "OK" klicken.

Damit wird das Setup durchgeführt und die Testdaten werden in die Datenbank eingefügt.