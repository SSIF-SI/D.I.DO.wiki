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

 `<masterDocument name="acquisto">` ...  `</masterDocument>` 

Definisce l'elemento di massimo livello che è masterDocument e il suo nome, che in questo esempio è acquisto. Il nome utilizzato da un indicazione sull'attività che si vuole modellare.

* `<inputs>`     
*   `<input>Richiedente</input>`
*   `<input type="data">data</input>`
*   `<input>...</input>`
* `</inputs>`

Definisce una lista di input da associare al Master Document. Vengono utilizzati per discriminare i differenti master document che vengono creati. Possono avere un attributo type che definisce il tipo del valore atteso.

* ` <list>`
*  `<document ...>`
*  `...`
*  `</document>`
*  `...`
*  `</list>`

Sempre all'interno del 'masterDocument' viene definita la lista dei documenti dai quali è composto il Master Document. 
_Attenzione: l'ordine d'inserimento dei documenti è importante per la definizione del flusso_

`<document name="proposta ordine" minOccur="1" maxOccur"1"/>`

I documenti all'interno alla lista hanno diversi attributi.
Gli attributi obbligatori:
- name= il nome del documento necessario.
- minOccur= il numero minimo dei documenti necessari.
opzionale:
- maxOccur=  il numero massimo dei documenti accettati.

_Attenzione: Se minOccur >=1 l'inserimento del documento è bloccante, non è possibile l'inserimento di documenti differenti finché non è raggiunto il numero necessario._

<document load="proposta ordine.xml" />

L'attributo "load=" permette di utilizzare un documento XML esterno per la definizione di un documento. Utile nel caso di documenti condivisi tra più Master Document.

* `<inputs>`
* `<input type="data">data</input>`
* `<input>codice</input>`
* `</inputs>`

All'interno del singolo documento possono essere inseriti ulteriori input da associare al documento durante il caricamento. 

* `		<signatures>`
* 			`<signature role="TF" />`
* 			`<signature role="DIR" />`
* 		`</signatures>`

Nel caso il documento necessiti di firme digitali possono essere definiti uno o più firmatari.
Ogni firma è associata ad un ruolo "role=" e richiesta seguendo l'ordine indicato.
I ruoli possono essere fissi o variabili. I firmatari variabili vengono dati come input, richiesti per ruolo, alla creazione del Master Document. I firmatari fissi sono condivisi da tutti i master document.
Il ruolo dei firmatari viene specificato utilizzando delle sigle definite nel sistema, nell'esempio: "TF" (titolare fondi), "DIR" (direttore). Questo permette al sistema di riuscire ha effettuare un controllo di coerenza tra le firme sul documento caricato e quelle presenti nel sistema, così da poter segnalare eventuali errori.

_Attenzione: I controlli sulle firme, che nel caso di documenti bloccanti, se negativi non permetteranno il procedere dell'attività._


