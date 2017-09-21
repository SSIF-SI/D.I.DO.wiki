# DidoDB

DidoDB è un database con engine Postgres, organizzato in diversi gruppi di tabelle e viste.

## Tabelle per le ricerche sui vari Master Document e loro componenti

* <h3>master_documents</h3>

    * _id_md_: l'id univoco del Master Document
    * _nome_: il nome del Master Document (= attributo "name" del nodo `<masterDocument>` del modello xml)
    * _type_: il tipo di Master Document (se definito tra i tipi del modello xml)
    * _xml_: il modello xml (con path relativa) che mi definisce la struttura del Master Document
    * _ftp_folder_: il path relativo della cartella contenente il Master Document salvata nel repository FTP
    * _closed_: un valore booleano che mi indica se il Master Document è completo e corretto oppure no

Nella tabella master_documents vegono mappate le cartelle del [Repository FTP](https://github.com/liparig/D.I.DO/wiki/Il-repository-FTP) contenenti i documenti che compongono il Master Document.

* <h3>master_documents_data</h3>

    * _id_masterdata_: l'id della coppia chiave valore associata al Master Document
    * _id_md_: l'id univoco del Master Document
    * _key_: il nome della chiave associata al Master Document (valore del nodo `<input>` sotto il nodo `<masterDocument>` del modello xml) 
    * _value_: il valore associato alla chiave

Nella tabella master_documents_data vegono memorizzati tutti gli [inputs](https://github.com/liparig/D.I.DO/wiki/XML-Master-Document#inputs-associati) associati al Master Document.

* <h3>master_document_links</h3>

    * _id_link_: l'id del link al master document esterno
    * _id_md_father_: l'id del master document padre
    * _id_md_child_: l'id del master document linkato

Un master document al suo interno potrebbe "contenere" altri master document al posto di documenti normali. Nella tabella master_document_links vegono memorizzati tutti i collegamenti frea un master document "padre" e i master document ad esso collegati.

* <h3>documents</h3>

    * _id_doc_: l'id univoco del documento componente
    * _id_md_: l'id univoco del Master Document
    * _nome_: il nome del documento componente (= attributo "name" del nodo `<document>` del modello xml)
    * _closed_: un valore booleano che mi indica se il documento è completo e firmato oppure no
    * _file_name_: il nome reale del file salvato nel repository FTP
    * _imported_file_name_: se presente, indica il file contenente i dati del documento importato

Nella tabella documents vegono mappati i documenti pdf archiviati nel [Repository FTP](https://github.com/liparig/D.I.DO/wiki/Il-repository-FTP) che compongono il Master Document.

* <h3>documents_data</h3>

    * _id_docdata_: l'id della coppia chiave valore associata al documento componente
    * _id_doc_: l'id univoco del documento componente
    * _key_: il nome della chiave associata al documento componente (valore del nodo `<input>` sotto il nodo `<document>` del modello xml) 
    * _value_: il valore associato alla chiave

Nella tabella documents_data vegono memorizzati tutti gli [inputs](https://github.com/liparig/D.I.DO/wiki/XML-Master-Document#inputs-associati-1) associati al documento.

## Tabelle e viste per la gestione delle firme e dei firmatari

* <h3>signers</h3>

    * _id_persona_: l'id univoco della persona firmataria
    * _pkey_: la chiave pubblica associata alla firma digitale

* <h3>signers_roles</h3>

    * _id_sr_: l'id univoco del ruolo del firmatario
    * _sigla_: la sigla del ruolo del firmatario ( = attributo "role" del nodo `<signature>` del modello xml)
    * _descrizione_: la descrizione del ruolo del firmatario
    * _fixed_role_: Indica se il ruolo è attribuibile ad un firmatario fisso o no

* <h3>fixed_signers</h3>

    * _id_fs_: l'id univoco del firmatario fisso
    * _id_sr_: l'id univoco del ruolo del firmatario
    * _id_persona_: l'id univoco della persona firmataria
    * _id_delegato_: l'id univoco della persona delegata a firmare al posto del firmatario

* <h3>variable_signers</h3>

    * _id_vs_: l'id univoco del firmatario variabile, cioé definito in ogni Master Document
    * _id_sr_: l'id univoco del ruolo del firmatario
    * _id_persona_: l'id univoco della persona firmataria

* <h3>signers_view</h3>

    * _id_item_: id del firmatario (sia esso fisso o variabile)
    * _descrizione_: la descrizione del ruolo del firmatario
    * _sigla_: la sigla del ruolo del firmatario (sia esso fisso o variabile)
    * _id_persona_: l'id univoco della persona firmataria
    * _pkey_: la chiave pubblica associata alla firma digitale del firmatario
    * _id_delegato_: l'id univoco della persona delegata a firmare al posto del firmatario (se presente)
    * _pkey_delegato_: la chiave pubblica associata alla firma digitale del delegato (se presente)
    * _fixed_role_: intero che indica la tipologia di firma: 1 firmatario fisso, 0 firmatario variabile.

## Tabelle per la Gestione dei Ruoli

* <h3>roles</h3>

    * idRuolo: l'id univoco del ruolo
    * ruolo: nome del ruolo

* <h3>users_roles</h3>

    * idPersona: l'id univoco dell'utente
    * idRuolo: id del ruolo da associare all'utente

* <h3>users_roles_view</h3>

    * _idpersona_:  l'id univoco della persona alla quale è riferito il ruolo.
    * _ruolo_: il tipo di ruolo autorizzativo associato alla persona
    * _id_ruolo_: l'id univoco del ruolo