L'applicazione D.I.DO. sfrutta una classe scritta in Java, chiamata `PDFManager`, la quale permette di estrarre diverse informazioni dai documenti Pdf. La classe utilizza le librerie Open Source [iText](http://itextpdf.com/), grazie alle quali riesce a:

* leggere le firme digitali del documento;
* estrarre i metadati del pdf, tra cui il livello di conformità (PDF/A, PDF/A-1...);
* estrarre le eventuali annotazioni fatte su un documento