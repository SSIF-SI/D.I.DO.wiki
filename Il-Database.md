Il database DidoDB è un database Postgres che attualmente contiene le seguenti tabelle:

* **master_documents**
    * _id_md_: l'id univoco del documento master
    * _nome_: il nome del documento (= attributo "name" di masterdocument del modello xml)
    * _xml_: il modello xml (con path relativa) che mi definisce la struttura del documento master
    * _ftp_folder_: il path relativo del file salvato nel repository FTP
    * _closed_: un valore booleano che mi indica se il documento master è completo e corretto oppure no

* **master_documents_data**
    * _id_: l'id della coppia chiave valore associata al documento master
    * _id_md_: l'id univoco del documento master
    * _key_: il nome della chiave associata al documento master (valore del nodo input sotto il nodo masterdocument del modello xml) 
    * _value_: il valore associato alla chiave

