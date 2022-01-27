![](https://raw.githubusercontent.com/liparig/D.I.DO/Logo/LOGO%20DIDO%20fede.png)

# Cosa è 
D.I.DO. è un'applicazione web che permette di creare, gestire e archiviare tutta la documentazione dell'ISTI. L'applicazione accessibile, tramite un browser, all'indirizzo `http://servsup.isti.cnr.it:8080/dido-php-test/`. 

# Alcuni dati tecnici
Il server su cui risiede l'applicazione è una macchina virtuale Debian (versione 7.11) con web server Apache Tomcat (versione 7.0.28.0) 

L'applicazione è scritta in PHP e Java. La comunicazione tra questi due linguaggi, apparentemente "impossibile", si risolve grazie alla libreria esterna [php/java bridge](http://php-java-bridge.sourceforge.net/pjb/) che permette sia di interpretare codice php su application server Java-oriented, sia di richiamare, da PHP, classi scritte in Java.

L'applicazione utilizza un database di tipo Postgres (versione 9.4).


