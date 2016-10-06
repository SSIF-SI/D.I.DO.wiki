Tutti i documenti sono archiviati su un repository FTP esterno,

La struttura delle cartelle, sottocartelle e files contenuti seguono un pattern ben definito e così schematizzabile:

![](https://github.com/liparig/D.I.DO/blob/wiki-resource/folder.png) `categoria-documento`<br/>
`+-`![](https://github.com/liparig/D.I.DO/blob/wiki-resource/folder.png) `anno-mese`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`    +-`![](https://github.com/liparig/D.I.DO/blob/wiki-resource/folder.png) `nome-masterDocument_<id_md>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`    +-`![](https://github.com/liparig/D.I.DO/blob/wiki-resource/pdf-document.png) `nome-document_<id_doc>.pdf`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`    +-`![](https://github.com/liparig/D.I.DO/blob/wiki-resource/pdf-document.png) `nome-document_<id_doc>.pdf`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`    +-`![](https://github.com/liparig/D.I.DO/blob/wiki-resource/pdf-document.png) `nome-document_<id_doc>.pdf`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`    +-`...<br/>

I folder di tipo `nome-masterDocument_<id_md>` e i files `nome-document_<id_doc>.pdf` avranno associato un record nel [database](https://github.com/liparig/D.I.DO/wiki/Il-Database), rispettivamente nelle tabelle [master_documents](https://github.com/liparig/D.I.DO/wiki/Il-Database#master_documents) e [documents](https://github.com/liparig/D.I.DO/wiki/Il-Database#documents).

Ad esempio, una missione di Febbraio 2016 sarà archiviata come segue:

![](https://github.com/liparig/D.I.DO/blob/wiki-resource/folder.png) `missioni`<br/>
`+-`![](https://github.com/liparig/D.I.DO/blob/wiki-resource/folder.png) `2016-02`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`    +-`![](https://github.com/liparig/D.I.DO/blob/wiki-resource/folder.png) ```missione_12```<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`    +-`![](https://github.com/liparig/D.I.DO/blob/wiki-resource/pdf-document.png) `proposta_ordine_666.pdf`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`    +-`![](https://github.com/liparig/D.I.DO/blob/wiki-resource/pdf-document.png) `richiesta_di_anticipo_692.pdf`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`    +-`![](https://github.com/liparig/D.I.DO/blob/wiki-resource/pdf-document.png) `autodichiarazione_701.pdf`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`    +-`...<br/>

### Tabella master_documents

<table>
<tr>
<th>id_md</th>
<th>nome</th>
<th>type</th>
<th>xml</th>
<th>ftp_folder</th>
<th>closed</th>
</tr>
<tr>
<td>12</td>
<td>missione</td>
<td>con anticipo</td>
<td>missioni/missione.xml</td>
<td>missioni/2016-02/missione_12</td>
<td>0</td>
</tr>
</table>

### Tabella documents

<table>
<tr>
<th>id_doc</th>
<th>id_md</th>
<th>nome</th>
<th>closed</th>
<th>file_name</th>
</tr>
<tr>
<td>666</td>
<td>12</td>
<td>proposta ordine</td>
<td>1</td>
<td>proposta_ordine_666.pdf</td>
</tr>
<tr>
<td>692</td>
<td>12</td>
<td>richiesta di anticipo</td>
<td>1</td>
<td>richiesta_di_anticipo_692.pdf</td>
</tr>
<tr>
<td>701</td>
<td>12</td>
<td>autodichiarazione</td>
<td>1</td>
<td>autodichiarazione_701.pdf</td>
</tr>
<tr><td colspan="5">...</td></tr>
</table>