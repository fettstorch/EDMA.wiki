Beispielhafte Queries, die in dem System benötigt werden

**Hole die letzten 5 messreihen zu projekt mit id 1**  
`SELECT * FROM messreihe WHERE projekt_id = 1 ORDER BY datum DESC LIMIT 5;`

**Hole alle metainfos zu alle messreihen von projekt mit id 1**  
`SELECT messreihe.messreihenname, metainfo.metaname, messreihe_metainfo.metawert FROM metainfo 
INNER JOIN messreihe_metainfo ON metainfo.id = messreihe_metainfo.metainfo_id
INNER JOIN messreihe ON messreihe_metainfo.messreihe_id = messreihe.id
WHERE messreihe.projekt_id = 1;`

**Hole alle sensoren der messreihen zu projekt mit id 1 von messreihen vom 14.10.2014 mit Material = PA6**  
`SELECT sensor.* FROM sensor
WHERE EXISTS (SELECT 5 FROM messung 
INNER JOIN messreihe on messung.messreihe_id = messreihe.id 
INNER JOIN messreihe_metainfo on messreihe.id = messreihe_metainfo.messreihe_id
INNER JOIN metainfo on messreihe_metainfo.metainfo_id = metainfo.id
WHERE messung.sensor_id = sensor.id 
AND messreihe.projekt_id = 1
AND messreihe.datum = '2014-10-14'
AND metainfo.metaname = 'Material'
AND messreihe_metainfo.metawert = 'PA6');`

**Alternative ohne exists**  
`SELECT sensor.* FROM sensor
INNER JOIN messung on sensor.id = messung.sensor_id
INNER JOIN messreihe on messung.messreihe_id = messreihe.id
INNER JOIN messreihe_metainfo on messreihe.id = messreihe_metainfo.messreihe_id
INNER JOIN metainfo on messreihe_metainfo.metainfo_id = metainfo.id
WHERE messreihe.projekt_id = 1
AND messreihe.datum = '2014-10-14'
AND metainfo.metaname = 'Material'
AND messreihe_metainfo.metawert = 'PA6'
GROUP BY id, sensorname;`

**Hole alle Metanamen und Metawerte zu einer Messreihe**  
`SELECT metainfo.metaname, messreihe_metainfo.metawert FROM metainfo INNER JOIN messreihe_metainfo ON metainfo.id = messreihe_metainfo.metainfo_id WHERE messreihe_metainfo.messreihe_id = X`