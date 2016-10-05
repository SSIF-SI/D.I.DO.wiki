# Java e PHP

L'applicazione D.I.DO. per il controllo delle firme digitali di un documento PDF sfrutta un componente esterno scritto in Java, chiamato `SignatureManager`.

L'interazione tra questi due linguaggi è garantita da una libreria ester

`SignatureManager` prende in input la path del file pdf, lo analizza e restituisce un array contenente le firme del documento, dettagliate come segue:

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