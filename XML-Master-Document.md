## Definizione di un flusso di lavoro relativo ad un "Master Document".

Il Master Document è definito come l'insieme di una collezione di documenti necessari ad una determinata attività.

Ai documenti della collezione possono essere associate delle regole, come ad esempio: un ordine, la loro presenza obbligatoria o opzionale nel Master Document e l'eventuali firme digitali associate. 

L'insieme di queste regole modella i flussi di lavoro che di D.I.DO. utilizza per la gestione delle diverse attività.

In questa sezione viene indicato come scrivere un documento XML per la definizione di un Master Document, dei documenti al suo interno e di conseguenza della creazione un flusso di lavoro per una determinata attività.
Le regole definite permettono la produzione di XML interpretabili da D.I.DO.

***
# Struttura dei doumenti XML

 `<?xml version="1.0" encoding="UTF-8"?>`

La prima riga del documento lo identifica come un documento XML e ne specifica la versione e la codifica che è "UTF-8".

#  Definizione Master Document

```
<masterDocument name="acquisto" owner="SA">
...  
</masterDocument>
```

Definisce l'elemento di massimo livello che è `<masterDocument>`. 

## Attributi associati 

### "name"
 
Il nome del Masater Document (nell'esempio è acquisto); questo attributo è obbligatorio e verrà utilizzato come nome del file archiviato nel Repository FTP. 
Il nome utilizzato dà un'indicazione sull'attività che si vuole modellare.

### "owner"
Il servizio proprietario del documento; questo attributo è obbligatorio e serve per identificare i possibili utenti con ruolo "gestore", afferenti al servizio indicato, che possono modificare il documento.

### "hiddenFor"
L'elenco dei servizi a cui è nascosto il Master Document in consultazione; gli utenti afferenti a tali servizi e aventi i ruoli "gestore" o "consultatore" non potranno comunque consultare il Master Document. es: hiddenFor="SAL,SAG"

### "visibleFor"
L'elenco dei servizi a cui è visibile il Master Document in consultazione; gli utenti afferenti a tali servizi e aventi i ruoli "gestore" o "consultatore" saranno gli unici a poter consultare ,insieme agli "amministratori" e gli "owner", il Master Document. es: visibleFor="SAL,SAG"

### "from"
Se presente, definisce la sorgente da cui importare il documento.

## Inputs associati

```
<inputs>
    <input mandatory="0">descrittivo documento</input>
    <input values="richiedenti">richiedente</input>
    <input type="data" mandatory="0">data</input>
    <input>descrittivo</input>
    <input>...</input>
</inputs>
```

Definisce una lista di input da associare al Master Document. Vengono utilizzati per discriminare i differenti master document che vengono creati. Possono avere i seguenti attributi: 
* `"mandatory"`: gli inputs sono di default obbligatori, tuttavia se viene impostato il valore "mandatory" a 0 diventano facoltativi.
* `"type"`: se presente, definisce il tipo del valore atteso; di default è "testo"
* `"values"`: se presente, indica la sorgente dei valori attesi e selezionabili per il campo input;
* `"key"`: viene letta solo se presente l'attributo "from" del Master Document: definisce la chiave da cui leggere il valore dell'input;
* `"transform"`: se presente, definisce la funzione di callback che trasforma il valore dell'input dato dalla chiave "key"
* `"shortview"`: se presente, indica che questo attributo fa parte delle informazioni minime da visualizzare in caso di un elenco 

## Tipi di Master Document

```
<types>
    <type>fattura di entrata</type>
    <type>nota di debito</type>
</types>
```

Se presente il nodo `<types>`, al suo interno sono definiti i nomi di differenti tipi di Master Document, nel caso che un'unica attività esistano tipologie di documenti differenti.

# Elenco dei documenti associati al Master Document

```
<list>
    <document ...>
        ...
    </document>
    ...
</list>
```

Sempre all'interno del `<masterDocument>` viene definita la lista dei documenti dai quali è composto il Master Document.

_Attenzione: l'ordine d'inserimento dei documenti è importante per la definizione del flusso_

# Definizione Documenti

`<document name="proposta ordine" minOccur="1" maxOccur"1"/>`

## Attributi associati

### "name" 
Il nome del documento necessario; è l'unico attributo obbligatorio, a meno della presenza dell'attributo "md". 

### "minOccur"
Il numero minimo dei documenti necessari.

_Attenzione: Se minOccur >="1" l'inserimento del documento è bloccante, non è possibile l'inserimento di documenti differenti finché non è raggiunto il numero necessario. Se minOccur="0" allora il documento è opzionale_

### "maxOccur" 
Il numero massimo dei documenti accettati.

### "load"
`<document load="proposta ordine.xml" />`

L'attributo "load" permette di utilizzare un documento XML esterno per la definizione di un documento. Utile nel caso di documenti condivisi tra più Master Document.

### "onlyIfExists"
`<document name="proveddimento individuazione contraente" onlyIfExist="curriculum"/>`

L'attributo "onlyIfExist" richiede il documento se e solo se è già presente il documento specificato.

### "onlyIfType"

`<document name="nota di debito" minOccur="1" maxOccur="1" onlyIfType="nota di debito">`

L'attributo "onlyIfType" richiede il documento se e solo se il Master Document è del tipo specificato. Nota che il tipo deve essere stato già associato al Master Document nella sua definizione.

### "md" ... "linkTo"
`<document md="provvedimento di utilizzo fondi" linkTo="id_md" minOccur="0" maxOccur="1"/>`

L'attributo "md" indica che il documento appartiene ad un Master Document documento esterno e "linkTo" è la chiave utilizzata per associarlo.

## Inputs associati
All'interno del singolo documento possono essere inseriti ulteriori input da associare al documento durante il caricamento. 

```
<document ....>
    <inputs>
        <input type="data">data</input>
        <input>codice</input>
    </inputs>
    ...
</document>
````
A questi inputs è possibile assegnare gli stessi attributi degli inputs del Master Document, eccetto l'attributo "from".

## Inputs associati di default
A prescindere dagli input definiti de ne sono alcuni che vengono assegnati di default ad ogni documento, non sono obbligatori, e sono i seguenti:

* _numero protocollo_: Il numero del protocollo;
* _data protocollo_: la data del protocollo;
* _hidden_: se presente, significa che il documento è nascosto per gli utenti che non hanno autorizzazioni di modifica e gestione del documento.

## Firme

```
<document ....>
    ....
    <signatures>
        <signature role="TF" />
        <signature role="RL" mandatory="0"/>
        <signature role="DIR" afterValidation="DIR,SAMM"/>
    </signatures>
</document>
```

Nel caso il documento necessiti di firme digitali possono essere definiti uno o più firmatari. 

_Attenzione: I controlli sulle firme, nel caso di documenti bloccanti, se negativi non permetteranno il procedere dell'attività._

Le singole firme sono definite all'interno del nodo `<signatures>` e vengono lette TOP-DOWN. Il sistema si blocca alla prima firma obbligatoria mancante.

## Attributi associati a `<signature>`

### "role"
L'attributo "role" definisce il ruolo del firmatario. Ogni firma è associata ad esso e richiesta seguendo l'ordine indicato.

I ruoli possono essere fissi o variabili. Alla creazione del Master Document i firmatari variabili vengono dati come input richiesti per ruolo. I firmatari fissi sono condivisi da tutti i master document.

Il ruolo dei firmatari viene specificato utilizzando delle sigle definite nel sistema, nell'esempio: "TF" (titolare fondi), "DIR" (direttore). Questo permette al sistema di riuscire ha effettuare un controllo di coerenza tra le firme sul documento caricato e quelle presenti nel sistema, così da poter segnalare eventuali errori.

### "afterValidation"
Questo attributo indica al sistema che *prima* della firma è necessaria la validazione da parte di uno o più "ruoli", separati eventualmente da una virgola.

### "mandatory"
Le firme sono di default obbligatorie, tuttavia impostando il valore "mandatory" a 0 la firma diventa facoltativa.

# Esempio di un XML Master Document
```
<?xml version="1.0" encoding="UTF-8"?>

<masterDocument name="missione">
	<types>
		<type>con anticipo</type>
		<type>senza anticipo</type>
	</types>
	<inputs>
		<input from="geco" key="id_missione">Id Missione</input>
		<input from="geco" key="nome|cognome" join=" ">Dipendente</input>
		<input from="geco" key="cf" type="hidden">cf</input>
		<input from="geco" key="data_inizio">Data inizio missione</input>
		<input from="geco" key="localita">Località</input>
		<input>Descrittivo GAE</input>
		<input from="geco" key="laboratorio">Laboratorio</input>
		<input from="geco" key="tipo_trattamento">Tipo trattamento</input>
		<input from="geco" key="cup">CUP</input>
		<input type="hidden">tipo</input>
		<input>titolare dei fondi</input>
		<input>responsabile di laboratorio</input>
	</inputs>
	<list>
		<document load="proposta ordine.xml" />
		<document name="richiesta di anticipo" minOccur="1" maxOccur="1"
			onlyIfType="con anticipo">
			<attachments minOccur="0" />
			<signatures>
				<signature role="REQ" />
				<signature role="DIR" />
			</signatures>
		</document>
		<document name="richiesta noleggio mezzo" minOccur="0"
			maxOccur="1">
			<attachments minOccur="0" />
			<signatures>
				<signature role="REQ" />
				<signature role="DIR" />
			</signatures>
		</document>
		<document name="autodichiarazione" minOccur="0"
			mandatoryIf="trattamento alternativo">
			<signatures>
				<signature role="REQ" />
			</signatures>
		</document>
		<document name="nota di liquidazione anticipo" minOccur="1"
			maxOccur="1" onlyIfType="con anticipo">
			<inputs>
				<input>numero nota</input>
				<input type="data">data nota</input>
			</inputs>
			<signatures>
				<signature role="DIR" />
			</signatures>
		</document>
		<document name="mandato di anticipo" minOccur="1" maxOccur="1"
			onlyIfType="con anticipo">
			<inputs>
				<input>numero mandato</input>
				<input type="data">data mandato</input>
			</inputs>
			<signatures>
				<signature role="SAMM" />
			</signatures>
		</document>
		<document name="richiesta rimborso" minOccur="1" maxOccur="1">
			<attachments minOccur="1" />
			<signatures>
				<signature role="REQ" />
				<signature role="DIR" afterValidation="DIR,SAMM" />
			</signatures>
		</document>
		<document name="nota di liquidazione" minOccur="1" maxOccur="1">
			<inputs>
				<input>numero nota</input>
				<input type="data">data nota</input>
			</inputs>
			<signatures>
				<signature role="DIR" />
			</signatures>
		</document>
		<document name="mandato di missione" minOccur="1" maxOccur="1">
			<inputs>
				<input>numero mandato</input>
				<input type="data">data mandato</input>
			</inputs>
			<signatures>
				<signature role="SAMM" />
			</signatures>
		</document>
	</list>
</masterDocument>
```