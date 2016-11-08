# Autorizzazioni, Permessi e Ruoli:

***
## Autorizzazioni
I Master Document e i Documenti conterranno attributi per autorizzare la loro gestione agli Utenti.
Gli attributi possono essere: statici quindi acquisiti dal XML di configurazione del Master Document o dinamici inseriti in input dall'utente o da un produttore dati (ex. Geco). 

### Autorizzazioni sul Master Document:

**Da XML:**
* Autorizza il servizio proprietario dei documenti (owner).
* Autorizzazioni in visualizzazione per altri servizi( visibile da, non visibile da), se assente è visibile da tutti i servizi.

**Da input:**
* Laboratorio

### Documenti:

**Da XML:**
* Autorizza in lettura "Utente Associato".
* Autorizza la modifica di visibilità Occultabile (default falso).
* Autorizza i Firmatari.

**Da input**
* Nascondi (se solo se occultabile) se vero nega la visualizzazione a chi non ha permessi di Modifica/Creazione e Autorizzazioni.


***
## Permessi
Di seguito sono elencate le possibili operazioni sui dati in base al relativo permesso.

### Visualizzazione: 

* Permette la visualizzazione di un documento e il master document di appartenenza.
### Modifica/Creazione: 

* Permette il download e l'import di un documento all'interno di un master document oltre alla visualizzazione

***
## Ruoli

Agli utenti utilizzatori del sistema potrà venire associato un Ruolo. Ad ogni Ruolo è associato un permesso utilizzabile sui dati per i quali è autorizzato. Verranno elencati in ordine decrescente, ogni ruolo eredita i permessi e le autorizzazioni del ruolo sottostante.

### Amministratore di Sistema:
* Autorizzazione e permesso di modifica di tutti i dati.

### Gestore dei Dati:
* "Modifica/Creazione" dei Master Document e Documenti su cui il servizio dell'utente è autorizzato come owner.
* "Visualizzazione" di Master Document e Documenti su cui non è owner e dove il servizio dell'utente non è presente nella lista restrizioni.

### Consultatore:
* "Visualizzazione" di Master Document e Documenti nei quali il servizio dell'utente o il laboratorio dell'utente è autorizzato.

### Utente:
* "Visualizzazione" di Master Document e Documenti dove l'utente è autorizzato come "Utente Associato" (richiedente, proprietario).

