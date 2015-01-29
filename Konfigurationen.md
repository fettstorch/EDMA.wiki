MySQL:
* max_allowed_packet = 18M für Insert von Projektbeschreibungen
* innodb_file_format = Barracuda Eventuell um Tabelle ROW_FORMAT=COMPRESSED bei create Table
* innodb_log_file_size = 160M siehe:
http://stackoverflow.com/questions/25246074/row-size-too-large-8126-exception-on-adding-appcenter-application

PHP:
* max_execution_time für den Parser 
