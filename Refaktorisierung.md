Es wurde eine Refaktorisierung durchgeführt, da der Quellcode hinsichtlich der Qualitätskriterien der ISO/IEC 25010 Lücken aufwies. Zum einen wurden viele verschachtelte IF-Anweisungen verwendet und zum anderen weist der Quellcode eine hohe Redundanzen auf, welches die Softwarequalität beeinträchtigt. Dabei sind die Qualitätskriterien einfache Wartung, höchste Sicherheit und funktionale Software betroffen. In den folgenden Abschnitten werden Lösungen erarbeitet, indem Struktur geschaffen und die Funktionalitäten gekapselt werden. Dadurch ist die Trennung von Eingabe, Verarbeitung und Ausgabe garantiert, was das EVA-Prinzip charakterisiert. So können verschachtelte Schleifen und Redundanz minimiert werden und der Code bezüglich der genannten Qualitätskriterien verbessert werden.

## Objektorientierte Programmierung
Durch die objektorientierte Programmierung können einzelne Programmstücke strukturiert und unabhängig implementiert werden. Folglich kann dadurch die Wartung erheblich erleichtert werden. Zudem können einzelne Codes wiederverwendet werden, zum Beispiel Methoden oder andere Objekte. Aufgrund dessen lassen sich Redundanzen vermeiden und der Programmieraufwand wird reduziert. Die Klassen können sehr gut unabhängig voneinander erweitert, getestet und ausgetauscht werden. So ergibt sich ein deutlich flexibles und robustes Gesamtsystem. Zu den grundlegenden Prinzipien gehören Abstraktion, Kapselung, Modularisierung und Hierarchie.

Im ersten Schritt mussten die Klassen erzeugt werden, damit die Refaktorisierung durchgeführt werden kann. Dabei handelt es sich um diese Klassen: Config (Konfigurationsklasse), Cookie, DB, Hash, Input, Redirect, Session, Token, User und Validate. Einige Klassen werden im Abschnitt vorbereitung beschrieben, jedoch werden nicht alle Klassen ausführlich beschrieben, da es den Rahmen dieser Arbeit überschritten hätte. Um die Refaktorisierung des Codes zu verdeutlichen, wird der Deskriptiver- und Präskriptiver-Zustand in den kommenden Abschnitten verglichen.   

### Vorbereitung für die Refaktorisierung
Es wurde eine Klasse DB erstellt, die das Grundgerüst der Webanwendung bildet. Die Klasse stellt eine Verbindung zu dem Datenbankserver her und die Funktionen beinhalten allgemeine SQL-Abfragen und Verarbeitung von Ergebniszeilen, die von den Anfragen geliefert werden. So können in jeder Klasse und Verzeichnis die SQL-Abfragen und die Verarbeitung ihrer Ergebniszeile auf das Minimalste reduziert werden. Bei einer Veränderung muss nur an einer Stelle des Quellcodes aktualisiert werden. Somit wird die Wartbarkeit des Codes erhöht und die SOLID-Prinzipien von Martin C. Robert gewährleistet. Durch Einhalten dieser Prinzipien wird laut Martin C. Robert die Lebensdauer von Software und die Wartbarkeit erheblich erhöht. Zu den Prinzipien gehören:

* Single-Responsibility-Prinzip (SRP)
* Open-Closed-Prinzip (OCP)
* Liskovsches Substitutionsprinzip (LSP)
* Interface-Segregation-Prinzip (ISP)
* Dependency-Inversion-Prinzip (DIP)

Zudem helfen diese Prinzipien, den Programmcode einfacher zu gestalten und tragen zu einem effizienten und verständlichen Umgang mit technischen Details bei und stellen somit die wichtigste Fachlichkeit in den Vordergrund. Außerdem beschäftigen sie sich mit Aspekten der Aggregation sowie Komposition von Klassen, beispielsweise den Einsatz von Vererbung oder auch deren Auflösung durch die Komposition. Daher ist die Verständlichkeit automatisch eine Konsequenz aus Erweiterbarkeit und Wiederverwendbarkeit.

Eine Methode, die für die Klasse von Bedeutung ist, ist der Konstruktor. Anhand eines PHP Data Objects (PDO), der in einem Konstruktor bestimmt ist, wird die Verbindung zur Datenbank hergestellt. Durch PDO ist es möglich, eine Verbindung zwischen PHP und der Datenbanken herzustellen. Die Try-Catch Anweisung fängt den Fehler auf, wenn die Verbindung nicht aufgebaut werden kann und gibt eine Fehlermeldung aus. Der Konstruktor wurde implementiert, da die Verbindung zu der Datenbank nur einmal erstellt werden soll und die Verbindung nicht immer wieder implementiert werden muss. Da es nicht sinnvoll ist, für dieselbe Anwendung eine weitere Verbindung zur Datenbank herzustellen.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/db-construkt.PNG"></br></br>

Die Abbildung zeigt die Konstruktormethode der Klasse DB. Mithilfe der Config Klasse kann auf die Initialisierungsdatei zugegriffen werden, um von der Initialisierungsdatei die Zugangsdaten zu holen, die für die Datenbankverbindung nötig sind. Die Config Klasse sieht wie folgt aus:

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/config.PNG"></br></br>

Durch die Zugriffsfunktion kann leichter auf die Elemente der Initialisierungsdatei zugegriffen werden. Ohne diese Klasse wäre der Zugriff auf die Initialisierungsdatei unübersichtlich. Es müsste jedes Mal {\$Globals[`config`] [`mysql`] [`host`]} geschrieben werden, um in Abbildung 46 die Zugangsdaten zu erhalten. Anhand des Befehls \textbf{Config::get(‘mysql / host‘)} der Abbildung 46 wird die Zugriffsfunktion genauer betrachtet. Im ersten Durchlauf wird überprüft, ob in der config $mysql$ existiert. Falls es der Fall ist, wird config auf $mysql$ gesetzt. Im nächsten Durchlauf soll überprüft werden, ob in mysql $host$ existiert, falls es der Fall ist, endet die Schleife und $host$ wird ausgegeben. Die Initialisierungsdatei enthält ausschließlich Informationen, die für das Starten und Ausführen des jeweiligen Programms erforderlich sind. Dazu gehören auch Cookies und Sessions, diese werden im Abschnitt \ref{login} beschrieben. Die Zugangsdaten für die Datenbankverbindung, Cookies und Sessions können verwaltet werden, ohne in dem Code danach zu suchen, da diese in einer separaten Datei existieren, wie in Abbildung zu erkennen ist.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/init.PNG"></br></br>

Auf dieser Weise nehmen Änderungen und Ergänzungen weniger Zeit in Anspruch und die Wartbarkeit des Codes wird dadurch erhöht. In einem assoziativen Array sind die Daten deklariert und werden in einer Variablen abgespeichert, um auf den Inhalt zuzugreifen. Die Variablen befinden sich in einem Gültigkeitsbereich, da die Variablen nicht überall gültig sind. Die Variablen unterscheiden sich zwischen lokalen und globalen Variablen. Lokale Variable sind in Funktionen und Objekten gültig, wobei globale Variablen im kompletten PHP-Skript gültig sind. Die Zugangsdaten können in einer Datei verändert werden und die Aktualisierung erfolgt automatisch in allen anderen Dateien. Die Einbindung der Klassen kann mit der Funktion $spl\_autoload\_register$ umgesetzt werden, wie in Abbildung zu sehen ist.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/require.PNG"></br></br>

Die Funktion durchläuft alle Klassen und hat einen Zugriff darauf. Die Implementierung bestand aus einzelnen Befehlen, jedoch ist solch ein Vorgehen Ineffizienz zu pflegen. Da jede einzelne Klasse mit require\_once aufgerufen werden muss. Bei einer Namensänderung der Klasse oder Ergänzungen muss 
die Initialisierungsdatei jedes Mal aktualisiert werden, was zur Verletzung der SOLID-Prinzipien führt. In dem Deskriptiven-Zustand wurde einfach ein Verzeichnis für die Datenbankverbindung erstellt, dazu musste aber in jedem andern Verzeichnis die Verbindung eingebunden werden, um auf die Datenbank zuzugreifen. Ebenso musste in jedem Verzeichnis die Session Funktion aufgerufen werden. Die ganzen SQL-Abfragen und Verarbeitung von Ergebniszeilen mussten in jedem Verzeichnis erneut geschrieben werden und mit Schleifen verschachtelt werden, da der Code nicht wiederverwendet werden kann. Durch Beispiele in den kommenden Abschnitten wird dies verständlich.  

### Registrieren

Die Abbildung zeigt den Deskriptiven-Zustand. Die erste IF-Anweisung ist nötig, da sonst beim Laden der Seite eine Notiz ausgegeben wird, dass die Post-Variablen nicht definiert sind. Erst, wenn es einen Input gibt und alle diese Inputs nicht leer sind, kann die SQL-Abfrage ausgeführt werden. Die erste Abfrage kontrolliert, ob die eingegebene E-Mail bereits in der Datenbank existiert, ist es der Fall, so wird eine Fehlermeldung ausgeben, wenn nicht, dann wird der Nutzer registriert und in der Datenbank eingefügt. Durch die verschachtelte IF-Anweisungen ist der Code schlecht lesbar und nachvollziehbar.  

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/rigister_alt.PNG"></br></br>

Durch die objektorientierte Programmierung werden die IF-Anweisungen reduziert und übersichtlicher. Die Funktionen können in jedem Verzeichnis wiederverwendet werden. Die Abbildung zeigt den verbesserten Code. Durch die Klasse Validate kann die Eingabe des Benutzers überprüft werden, erst wenn alles korrekt ist, wird ein Benutzer erzeugt, was in dem alten Code nicht vorhanden war. Das $unique$ in Zeile 10 überprüft, ob die eingegebene E-Mail bereits existiert, fall ja, wird die Fehlermeldung, welche in der Klasse Validate festgelegt wurde ausgegeben. Zudem kann die Klasse Validate erweitert werden und muss in den jeweiligen Verzeichnissen, in der die Klasse verwendet wurde, nicht verändert werden, was für alle anderen Klassen auch gilt. Somit lassen sich die verschachtelten IF-Anweisungen des alten Codes auflösen.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/rigister_neu.PNG"></br></br>

Im Deskriptiven-Zustand konnte in der Datenbank das Passwort eingesehen werden, es war nicht geschützt. Die Klasse Hash wurde erstellt, um es den Angreifer schwieriger zu machen, die Daten zu verwenden, da diese durch den Hash geschützt werden. Es gibt mehrere Verfahren, wie ein Passwort geschützt werden kann. Ein Hash allein reicht allerdings nicht aus, da es mehrere Tools gibt, die den Hash umwandeln können (Beispiel: crackstation.net). Eine Variante wäre eine zufällige Zeichenfolge in dem Code zu definieren und mit dem Passwort zuhashen. Jedoch ist diese Variante in der Datenbank schnell zu erkennen, dass dem Passwort eine zufällige Zeichenfolge hinzugefügt wurde, aufgrund dessen kann der Hash wieder umgewandelt werden. Deshalb wurde entschieden, dass die zufällige Zeichenkette für jeden Benutzer unterschiedlich sein muss und mit dem Passwort gehasht werden soll. So ist die Sicherheit des Passwortes gewährleistet. Außerdem wurde eine Klasse Token erstellt, um die vom Benutzer übermittelte Daten zu schützen. Somit ist der Qualitätsmerkmal höchste Sicherheit gewährleistet.

### Anmelden und Abmelden

Die Abbildung zeigt den alten Quellcode der Anmeldung. Zu beachten ist, dass Passwort nicht geschützt ist und wenn der Benutzer eines der Input-Felder leer lässt, wird keine Fehlermeldung ausgeben. Zudem wird nur mit SESSION gearbeitet und in Zeile 9 mit der E-Mail des Benutzers gesetzt. Zudem hat der Benutzer die Möglichkeit angemeldet zu bleiben, was in der alten Version nicht implementiert wurde.   

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/login_alt.PNG"></br></br>

Die Abbildung zeigt den Präskriptiven-Zustand. Die Funktion $login$ der User-Klasse wird aufgerufen und mit den Eingaben des Benutzers befüllt. Zudem wird durch die Variable \$remember geprüft, ob der Benutzer angemeldet bleiben will oder nicht.   

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/login_neu.PNG"></br></br>

Somit sind die Funktionen der User-Klasse separat und werden in den benötigten Verzeichnissen aufgerufen und mit den Benutzereingaben weiterverarbeitet. Der Code ist dementsprechend strukturiert, übersichtlich und wiederverwendbar. Zudem kann bei Veränderungen oder Weiterentwicklung effektiv programmiert und getestet werden. Außerdem ist der Code für anderen Entwicklern verständlicher als der alte Code. Die Vorgehensweise für das Anmelden ist die $login$ Funktion in Klasse User zu implementieren und in der Initialisierungsdatei zu überprüfen, ob ein Cookie und Session bereits existieren. Denn wenn der Benutzer sich anmeldet und die Checkbox anklickt, wird ein Hash erzeugt und in der Datenbank mit der ID des Benutzers hinterlegt. So bleibt der Benutzer angemeldet, bis er sich selbst abmeldet. Daher ist ein Konstruktor mit der Instanz der DB-Klasse sowie die Überprüfung, ob der Benutzer angemeldet ist für die User-Klasse eine Voraussetzung, um in den anderen Verzeichnissen mit dem Objekt der Klasse User weiter arbeiten zu können. Dadurch wird der Code in den anderen Verzeichnissen minimiert. Die Instanz der DB-Klasse wird benötigt, weil in der Klasse User auf die bestehenden Methoden der Klasse DB zugegriffen werden soll, um Redundanz zu minimieren. Die Prüfung des Benutzers ist von großer Bedeutung, da die richtigen Daten des jeweiligen Benutzers weitergegeben werden müssen.

Bei der Abmeldung im Deskriptiven-Zustand wurde die Funktion session_destory verwendet. Jedoch muss bei dem Präskriptiven-Zustand noch der angemeldete Benutzer aus der User_Session Tabelle gelöscht werden.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/logoutneu.PNG"></br></br>

Hier muss die Funktion wie oben erwähnt, nicht neu geschrieben werden, sondern die Funktion von der DB-Klasse verwendet werden mithilfe der Instanz \$db.

### Profil

Die Abbildung zeigt den alten Code. Auch hier sind Redundanzen zu erkennen. 

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/profil_alt.PNG"></br></br>

Außerdem zieht sich die ganze IF-Anweisung bis Zeile 111, was den Code unübersichtlich macht. Damit aus der Datenbank die Daten des Benutzers ausgegeben werden, wurde print_r($row[]) verwendet. Da es ein Array ist, beginnt der Index bei 0. Die nullte Stelle in der Datenbank Tabelle User ist die ID des Benutzers. Durch die Bezeichnung ist unübersichtlich, welches Attribut des Benutzers ausgegeben wird. So müssten die Attribute immer abgezählt werden, was zum Problem führt. Sollte in der Tabelle Änderungen vorgenommen werden, wie das Ergänzen oder löschen eines Attributes, so ist man gezwungen, auch in dem Code die Indexe zu aktualisieren, da die Indexe sich ändern. Dies führt zu Komplikationen und die Wartbarkeit wird stark beeinflusst. Aufgrund dessen, dass die E-Mail des Benutzers als Session-Variable abgespeichert wird, ist die SQL-Abfrage wesentlich langsamer, als wenn die ID des Benutzers verwendet wird. Zudem kann die E-Mail von dem Benutzer selbst aktualisiert werden und die ID des Benutzers bleibt immer identisch. Die eben genannten Probleme werden durch den Präskriptiven-Zustand beseitigt in nächste Abbildung.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/profil_neu.PNG"></br></br>

Durch die Funktion data können die Datensätze des angemeldeten Benutzers aus der Datenbank ausgegeben werden. Als Beispiel würde für die Ausgabe des IDs $data-$>$idUser verwendet werden. Hier ist ersichtlich, dass nicht mit dem Index gearbeitet wird, sondern direkt die Atributte der Tabelle User aufgerufen werden. So ist die Ausgabe nachvollziehbar und beim Hinzufügen von Attributen muss in dem Quellcode nichts abgeändert werden, was die Wartbarkeit steigert. Die Schleifen wurden reduziert und der HTML-Code ist vom PHP-Code getrennt. Für die Ausgabe wurde außerdem eine Funktion geschrieben, damit die Ergebnisse auch korrekt angezeigt werden, wie beispielsweise Umlaute. Zusätzlich hat der Benutzer die Möglichkeit, seine Daten abzuändern oder sein Konto zu löschen, auch hier wurde der Code verbessert und ist im Anhang einzusehen. 

### Singleton

Es wurde ein Entwurfsmuster in dem Präskriptiven-Zustand eingebaut. Das Singleton hat drei Methoden, dabei sorgen die Privatisierung des Konstruktors und der Methode Clone lediglich dafür, dass keine Instanz der Klasse erstellt werden kann, ohne über die Methode $getInsance$ zu gehen. Grund für die Verwendung des Entwurfsmusters ist, dass nur eine Instanz der Klasse DB erzeugt werden soll, wie bereits im Abschnitt erläutert wurde. Zudem soll die DB-Klasse nicht geklont werden, denn das geklonte Objekt referenziert nicht im Speicher auf das gleiche Objekt wie die Instanz der DB-Klasse. Sollten beide Objekte verwendet werden und in der Zukunft eins der beiden verändert werden, so wird sich das andere Objekt nicht automatisch ändern, was in dem Quellcode zu Komplikationen führt. Aufgrund dessen, dass ein Entwurfsmuster nur bei objektorientierter Programmierung verwendet werden kann, konnten der Singleton implementiert werden, weil dieser ein Problem in der DB-Klasse gelöst hat.

## Minimierung der Code Duplikate

Bei der Implementierung der Webanwendung wurde an erster Stelle der frontend implementiert und darauffolgend der backend, dabei wurde keine Struktur für die Verzeichnisse festgelegt. 
Aus diesem Grund wurden identische Codes per Copy & Paste mehrfach bei den erforderlichen Verzeichnissen ergänzt. Dies führte dazu, dass es zu Code Duplikate kam. Code Duplikate entstehen, wenn in einem Programm in diverse Stellen gleichbleibende Code eingesetzt wird.
Allerdings können Code Duplikate zu längeren Programmen führen oder die Wartbarkeit von Programmcodes erschweren. Des Weiteren kann die Arbeit eines Programmierers bei zukünftigen Überarbeitungen zum Zeitverluste führen. Durch solche Programmierungen (Code Duplikate) wird das Prinzip „Don’t Repeat Yourself! (DRY)“ verletzt und dies wird als „Write Everthing Twice (WET)“ bezeichnet.
Um derartige Probleme vermeiden zu können, sollten bei der Implementierung Code Duplikate vermieden werden. Dies bezüglich können gleichbleibende Codes ausgelagert werden. Die ausgelagerten Dateien können in erforderlichen Verzeichnissen eingebunden und nachgeladen werden.
Eingebundene Verzeichnisse eignen sich gut für Elemente wie beispielsweise Navigationsleisten oder Fußzeilen.

So eine Refaktorisierung des Codes ermöglicht, dass Änderungen von wiederholendem Code nicht mehrmals durchgeführt werden müssen. Demzufolge ist es völlig ausreichend, wenn ein ausgelagerter Code einmal modifiziert wird. So finden die Änderungen gleichermaßen bei den eingebundenen Dateien statt. Hierdurch können die Qualitätskriterien der ISO 25010 eingehalten werden. Durch Vermeidung von Duplikaten ist der Code analysierbar, modifizierbar, stabil und prüfbar.

### Header

In diesem Projekt wurde der Header und Footer in den Verzeichnissen wiederkehrend implementiert. Dies führte dazu, dass bei der Entwicklung der Webanwendung Code Duplikate existieren. Aus diesem Grund sollte der Code vom Header und Footer ausgelagert werden, um die Duplikate vermeiden zu können. In dem Header sind die Elemente wie Navigationsleiste, Links und Skripte zu finden. In dem Footer ist der Datenschutz, Impressum und rechtliche Hinweise zu finden. Bei einer nicht Auslagerung von Header und Footer wird der Programmcode unübersichtlich. Das Wichtigste hierbei ist, dass bei Änderungen im Header oder Footer der Code in allen Quelldateien einzeln durchgeführt werden muss. Somit verlängert sich der Erweiterungs- oder Änderungszeit im späteren Zeitpunkte. Aus diesem Grund ist die Auslagerung von Header und Footer von höchster Bedeutung.

Anfänglich wurde eine Datei header.php erstellt, um den duplizierten Code auslagern zu können. Der mehrfach vorkommende Code wurde mit den Links, Skripten und Navigationsleiste in der erstellten Datei eingefügt. Und sieht wie folgt aus:

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/headerOhneVariable.PNG"></br></br>

Allerdings verfügt der Navigationsleiste einen Titel-Tag, damit beschrieben werden kann, worum es in dem URL handelt. Da der duplizierte Code von den Dateien entfernt werden muss, in dem es per Copy \& Paste eingefügt wurde, muss hier für eine Lösung gefunden werden. Dieses Problem wurde gelöst, indem eine Variable definiert und mit der Bezeichnung der Seiteninhalt deklariert wird. Die Variable $seiteninhalt muss bei den Verzeichnissen, indem der Header inkludiert wird, eingefügt werden. Des Weiteren ist in der Abbildung unten der inkludierte Footer zu erkennen. Die untere Abbildung soll die Lösung veranschaulichen.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/aussatkalenderNeu.PNG"></br></br>

Jedoch, da sich der Title-Tag in dem Header befindet, muss dieses per PHP-Code ausgegeben werden. Hierzu wurde in den Title-Tag ein PHP-Code geschrieben. Durch die untere Abbildung soll dies besser verständlich gemacht werden.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/phpCode.PNG"></br></br>

Bei der Wahl der Variable wurden einige Regeln berücksichtigt, da diese überall in Programmierung vorkommen. Die Variablen sollten selbsterklärend, kurz, aussprechbar und unterscheidbar definiert werden. Dadurch kann die Lesbarkeit und Wartbarkeit eines Programms verbessert werden. Die Variable für die Beschreibung des Inhalts wurde aus diesem Grund $seiteninhalt genannt, wie auch von der Benennung entnehmen werden kann, soll der Title-Tag den Inhalt des URLs beschreiben. Durch die Beschreibung des URLs können die Nutzer der Anwendung herleiten, auf welcher Seite die sich befinden und um was sich handelt.

Die Änderungen wurden in den folgenden Verzeichnissen durchgeführt:

* Aussaatkalender.php
* Bienenwissen.php
* index.php
* login.php
* merkliste.php
* pflanze.php
* pflanzenkatalog.php
* profil.php
* register.php
* updateProfil.php

### Verschiedene Sprachen in einer Quelldatei

In Programmierumgebungen können in einer Quelldatei mehrere Sprachen wie zum Beispiel JavaScript, PHP, HTML oder CSS zum Einsatz kommen. Dabei wäre eine ideale Lösung, wenn eine Datei nur aus einer Sprache bestehen könnte. Allerdings muss im größtenteils mehrere Programmiersprachen eingesetzt werden. Dennoch sollte ein Programmierer sich bemühen, in einer Datei so wenig wie möglich verschiedene Sprachen zu verwenden.

In diesem Projekt verfügt der Quelldatei pflanze.php die meisten Codezeilen, da es in der Datei die Sprachen wie HTML, PHP und JavaScript enthalten sind. Dies führt dazu, dass der Code unübersichtlich wird. Infolgedessen soll der JavaScript ausgelagert werden und in eine eigene Datei geschrieben werden. So wird der Programmcode in der Datei pflanze.php übersichtlicher und kann der ausgelagerte Code wiederverwendet werden.

Um den JavaScript auslagern zu können, muss der Code in eine externe JS-Datei eingefügt werden. Um das realisieren zu können, wird in eine Quelldatei namens favoriesiert.js geöffnet. Nun muss das Javascript aus dem pflanze.php kopiert und entfernet werden. Das kopierte JavaScript wird in das JS-Datei eingefügt. Hierbei ist zu beachten, dass die Befehle wie in der Abbildung unten aus der JS-Datei zu entfernen ist.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/javascript.PNG"></br></br>

Wurde der JavaScript ausgelagert, muss dieses in der Datei pflanze.php eingebunden werden. Das kann wie in der Abbildung unten durgeführt werden. Das Skript-Element kann im Body oder Head der Quelldatei geschrieben werden. Der Befehl src=“ “ referenziert auf das JS-Datei, somit muss die ganze Funktion nicht geschrieben werden.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/javascriptEinbinden.PNG"></br></br>

### Vorteile der Veränderungen

Durch die Veränderungen, welche in dieser Ausarbeitung durchgeführt wurden, wird im Allgemeinen die Wartbarkeit eines Programmcodes erhöht. Demzufolge wird der gesamte Programmcode verkürzt. Das führt dazu, dass die Lesbarkeit des Codes steigt. Bei den zukünftigen Revisionen ist der Programmcode übersichtlicher und strukturiert. Eine Strukturierte Programm sorgt dafür, dass weniger Programmierfehler existieren. Somit wird die Arbeit der Programmierer bei den kommenden Veränderungen oder Ergänzungen verkürzt und erleichtert.

## Auslagerung durch MVC

Das MVC-Konzept wurde als Entwurfsmuster ausgewählt und durchgeführt, um einen Clean Code zu schaffen. Der Grund hierfür ist es gewesen, dass zuvor keine Trennung der Logik, Datenquelle und Visualisierung gegeben hat. Durch das Muster konnten logische Klassen und eine agile Entwicklung geschaffen werden.

### Problemstelle

Bevor die eigentliche Trennung aufgezeigt wird, soll kurz erklärt werden, was genau am Code unerwünscht war.
In der Navigationsbar gibt es den Reiter Bienenwissen. Dort sind lange Texte enthalten, welche im Quellcode hineinkopiert wurden. Diese haben dafür gesorgt, dass viele redundate Zeilen an Code entstehen. Letztlich hat dies die Lesbarkeit gestört und soll eleganter gelöst werden.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/bspBienenwissen.png"></br></br>

 Wie vorhin erwähnt, führte dies dazu, dass mehrere Zeilen Code enstanden ist. Nun schaute dies Code-Technisch in der Datei Bienenwissen.php wie folgt aus:

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/codetexte.png"></br></br>

Der erste Schritt zum besserem Code ist es gewesen, diese Texte in die Datenbank zu verlagern und von dort zu entnehmen. Dafür wurde in der Datenbank eine weitere Tabelle bienenwissen erzeugt, worin die Inhalte gespeichert wurden. Insgesamt sind es vier verschiedene Texte gewesen.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/dbbienenwissen.png"></br></br>

Danach mussten diese Inhalte aus der Datenbank entnommen und ausgegeben werden. Dafür wurde eine Methode getInhalte() ganz am Anfang der Datei Bienenwissen.php in ein php-Block geschrieben. Darin ist ein SELECT-Befehl vorhanden, welches die Inhalte aus der Datenbank entnimmt. Die inkludierte Datei connection.php stellt eine Verbindung zur DB dar.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/loesungSchritt1.png"></br></br>

Anschließend wurde die Methode an der gewollten Stelle aufgerufen, mit der jeweiligen ID des gewünschten Textes. Somit wurden mehrere Zeile Code auf eine einzige minimiert.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/loesungSchritt1.1.png"></br></br>

Wie ersichtlich ist der PHP-Code und der HTML-Code (also der Frontend) in einer Datei Bienenwissen.php gemeinsam. Dabei sollte eine andere Komponente (model) die Daten entnehmen und verarbeiten. Diese sollten dann von einer anderen Komponente (view) zugreifbar sein. Im nächsten Kapitel wird dieses Thema behandelt.

### Model View Controller

Im vorherigen Kapitel wurde erkenntlich gemacht, dass keine Trennung aufzufinden ist. Der PHP-Code ist vollkommen in einer Datei mit HTML zusammen zu finden. Um dieses Problem zu lösen, wird ein model und eine view erstellt, welche diese Trennung verwirklichen werden.
Zunächst wird eine Datei für das model erstellt und nach BienenwissenModel.php benannt. Darin wird eine Klasse erzeugt, welches den Code aus vorletzte Abbildung beinhaltet.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/bwModel.png"></br></br>

Anschließend wird eine Datei für das view erstellt und nach BienenwissenView.php benannt. Dort wird ebenfalls eine Klasse erzeugt, welches einen Konstruktor besitzt. Als Parameter wird ein $model mit dem Typ BienenwissenModel übergeben. Eine weitere Methode showInhalte() wird erstellt, welches einen Rückgabewert liefert, was aus getInhalte() entnommen wird.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/bwView.png"></br></br>

Zusätzlich wurde ein Controller erstellt mit dem Dateinamen BienenwissenController.php. Darin ist derweil nur ein Konstruktor zu sehen, da es nicht für einen Einsatz gebraucht wurde.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/bwController.png"></br></br>

Nun werden die Dateien bei Bienenwissen.php inkludiert. Anschließend werden Objekte erzeugt. Hätte man den Controller gebraucht, würde es ebenfalls so eingefügt werden (diese sind als Kommentar zu sehen).

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/bwInitialisierungen.png"></br></br>

An der gewünschten Stelle wird nun die Methode showInhalte() mit einem bestimmten Parameter aufgerufen. 

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/bwShowInhalte().png"></br></br>

Der alte Code hat keine Trennung zwischen Logik, Datenquelle und Visualisierung aufgewiesen. Daher wurde eine sinvolle Auslagerung gemacht. Der Controller hatte auf der Seite Bienenwissen keine Aufgabe zu erfüllen, dh. es gibt keine Benutzereingaben, und wurde daher nur rein provisorisch betrachtet. Jedoch kann es Eingaben entgegennehmen und bei Bedarf den model aktualisieren.

