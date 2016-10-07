L'applicazione D.I.DO. per il controllo delle firme digitali di un documento PDF sfrutta una classe scritta in Java, chiamata `SignatureManager`. La classe utilizza le librerie Open Source [iText](http://itextpdf.com/), grazie alle quali riesce ad estraree dal documento pdf le firme digitali e, per ogni firma, restituisce seguenti dettagli (esemplificati):

```
[name] => Signature1
[revision] => 1
[totalREvisions] => 1
[complete] => 1
[invisible] => 
[hashAlgorithm] => SHA256
[encryptionAlgorithm] => RSA
[filterSubtype] => /ETSI.CAdES.detached
[signer] => Montani Claudio
[signType] => approval
[signDate] => 2016-04-26 14:40:08.00
[publicKey] => 9a6a1f751a8e7eb785b470a024b694f40178789e74dffb6f65f...
```

L'applicazione D.I.DO. attualmente sfrutta solo la `publicKey` per effettuare i controlli necessari, incrociandola con i dati presenti nel [database](https://github.com/liparig/D.I.DO/wiki/Il-Database)