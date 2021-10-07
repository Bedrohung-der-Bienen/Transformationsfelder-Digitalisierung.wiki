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

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/img/db-construkt.PNG"></br></br>

Die Abbildung 46 zeigt die Konstruktormethode der Klasse DB. Mithilfe der Config Klasse kann auf die Initialisierungsdatei zugegriffen werden, um von der Initialisierungsdatei die Zugangsdaten zu holen, die für die Datenbankverbindung nötig sind. Die Config Klasse sieht wie folgt aus:

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/img/config.PNG"></br></br>

Durch die Zugriffsfunktion kann leichter auf die Elemente der Initialisierungsdatei zugegriffen werden. Ohne diese Klasse wäre der Zugriff auf die Initialisierungsdatei unübersichtlich. Es müsste jedes Mal {\$Globals[`config`] [`mysql`] [`host`]} geschrieben werden, um in Abbildung 46 die Zugangsdaten zu erhalten. Anhand des Befehls \textbf{Config::get(‘mysql / host‘)} der Abbildung 46 wird die Zugriffsfunktion genauer betrachtet. Im ersten Durchlauf wird überprüft, ob in der config $mysql$ existiert. Falls es der Fall ist, wird config auf $mysql$ gesetzt. Im nächsten Durchlauf soll überprüft werden, ob in mysql $host$ existiert, falls es der Fall ist, endet die Schleife und $host$ wird ausgegeben. Die Initialisierungsdatei enthält ausschließlich Informationen, die für das Starten und Ausführen des jeweiligen Programms erforderlich sind. Dazu gehören auch Cookies und Sessions, diese werden im Abschnitt \ref{login} beschrieben. Die Zugangsdaten für die Datenbankverbindung, Cookies und Sessions können verwaltet werden, ohne in dem Code danach zu suchen, da diese in einer separaten Datei existieren, wie in Abbildung 30 zu erkennen ist.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/img/init.PNG"></br></br>

Auf dieser Weise nehmen Änderungen und Ergänzungen weniger Zeit in Anspruch und die Wartbarkeit des Codes wird dadurch erhöht. In einem assoziativen Array sind die Daten deklariert und werden in einer Variablen abgespeichert, um auf den Inhalt zuzugreifen. Die Variablen befinden sich in einem Gültigkeitsbereich, da die Variablen nicht überall gültig sind. Die Variablen unterscheiden sich zwischen lokalen und globalen Variablen. Lokale Variable sind in Funktionen und Objekten gültig, wobei globale Variablen im kompletten PHP-Skript gültig sind. Die Zugangsdaten können in einer Datei verändert werden und die Aktualisierung erfolgt automatisch in allen anderen Dateien. Die Einbindung der Klassen kann mit der Funktion $spl\_autoload\_register$ umgesetzt werden, wie in Abbildung 31 zu sehen ist.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/img/require.PNG"></br></br>

Die Funktion durchläuft alle Klassen und hat einen Zugriff darauf. Die Implementierung bestand aus einzelnen Befehlen, jedoch ist solch ein Vorgehen Ineffizienz zu pflegen. Da jede einzelne Klasse mit require\_once aufgerufen werden muss. Bei einer Namensänderung der Klasse oder Ergänzungen muss 
die Initialisierungsdatei jedes Mal aktualisiert werden, was zur Verletzung der SOLID-Prinzipien führt. In dem Deskriptiven-Zustand wurde einfach ein Verzeichnis für die Datenbankverbindung erstellt, dazu musste aber in jedem andern Verzeichnis die Verbindung eingebunden werden, um auf die Datenbank zuzugreifen. Ebenso musste in jedem Verzeichnis die Session Funktion aufgerufen werden. Die ganzen SQL-Abfragen und Verarbeitung von Ergebniszeilen mussten in jedem Verzeichnis erneut geschrieben werden und mit Schleifen verschachtelt werden, da der Code nicht wiederverwendet werden kann. Durch Beispiele in den kommenden Abschnitten wird dies verständlich.  

### Registrieren

Die Abbildung zeigt den Deskriptiven-Zustand. Die erste IF-Anweisung ist nötig, da sonst beim Laden der Seite eine Notiz ausgegeben wird, dass die Post-Variablen nicht definiert sind. Erst, wenn es einen Input gibt und alle diese Inputs nicht leer sind, kann die SQL-Abfrage ausgeführt werden. Die erste Abfrage kontrolliert, ob die eingegebene E-Mail bereits in der Datenbank existiert, ist es der Fall, so wird eine Fehlermeldung ausgeben, wenn nicht, dann wird der Nutzer registriert und in der Datenbank eingefügt. Durch die verschachtelte IF-Anweisungen ist der Code schlecht lesbar und nachvollziehbar.  

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/img/rigister_alt.PNG"></br></br>

Durch die objektorientierte Programmierung werden die IF-Anweisungen reduziert und übersichtlicher. Die Funktionen können in jedem Verzeichnis wiederverwendet werden. Die Abbildung zeigt den verbesserten Code. Durch die Klasse Validate kann die Eingabe des Benutzers überprüft werden, erst wenn alles korrekt ist, wird ein Benutzer erzeugt, was in dem alten Code nicht vorhanden war. Das $unique$ in Zeile 10 überprüft, ob die eingegebene E-Mail bereits existiert, fall ja, wird die Fehlermeldung, welche in der Klasse Validate festgelegt wurde ausgegeben. Zudem kann die Klasse Validate erweitert werden und muss in den jeweiligen Verzeichnissen, in der die Klasse verwendet wurde, nicht verändert werden, was für alle anderen Klassen auch gilt. Somit lassen sich die verschachtelten IF-Anweisungen des alten Codes auflösen.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/img/rigister_neu.PNG"></br></br>

Im Deskriptiven-Zustand konnte in der Datenbank das Passwort eingesehen werden, es war nicht geschützt. Die Klasse Hash wurde erstellt, um es den Angreifer schwieriger zu machen, die Daten zu verwenden, da diese durch den Hash geschützt werden. Es gibt mehrere Verfahren, wie ein Passwort geschützt werden kann. Ein Hash allein reicht allerdings nicht aus, da es mehrere Tools gibt, die den Hash umwandeln können (Beispiel: crackstation.net). Eine Variante wäre eine zufällige Zeichenfolge in dem Code zu definieren und mit dem Passwort zuhashen. Jedoch ist diese Variante in der Datenbank schnell zu erkennen, dass dem Passwort eine zufällige Zeichenfolge hinzugefügt wurde, aufgrund dessen kann der Hash wieder umgewandelt werden. Deshalb wurde entschieden, dass die zufällige Zeichenkette für jeden Benutzer unterschiedlich sein muss und mit dem Passwort gehasht werden soll. So ist die Sicherheit des Passwortes gewährleistet. Außerdem wurde eine Klasse Token erstellt, um die vom Benutzer übermittelte Daten zu schützen. Somit ist der Qualitätsmerkmal höchste Sicherheit gewährleistet.

### Anmelden und Abmelden

Die Abbildung zeigt den alten Quellcode der Anmeldung. Zu beachten ist, dass Passwort nicht geschützt ist und wenn der Benutzer eines der Input-Felder leer lässt, wird keine Fehlermeldung ausgeben. Zudem wird nur mit SESSION gearbeitet und in Zeile 9 mit der E-Mail des Benutzers gesetzt. Zudem hat der Benutzer die Möglichkeit angemeldet zu bleiben, was in der alten Version nicht implementiert wurde.   

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/img/login_alt.PNG"></br></br>

Die Abbildung zeigt den Präskriptiven-Zustand. Die Funktion $login$ der User-Klasse wird aufgerufen und mit den Eingaben des Benutzers befüllt. Zudem wird durch die Variable \$remember geprüft, ob der Benutzer angemeldet bleiben will oder nicht.   

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/img/login_neu.PNG"></br></br>

Somit sind die Funktionen der User-Klasse separat und werden in den benötigten Verzeichnissen aufgerufen und mit den Benutzereingaben weiterverarbeitet. Der Code ist dementsprechend strukturiert, übersichtlich und wiederverwendbar. Zudem kann bei Veränderungen oder Weiterentwicklung effektiv programmiert und getestet werden. Außerdem ist der Code für anderen Entwicklern verständlicher als der alte Code. Die Vorgehensweise für das Anmelden ist die $login$ Funktion in Klasse User zu implementieren und in der Initialisierungsdatei zu überprüfen, ob ein Cookie und Session bereits existieren. Denn wenn der Benutzer sich anmeldet und die Checkbox anklickt, wird ein Hash erzeugt und in der Datenbank mit der ID des Benutzers hinterlegt. So bleibt der Benutzer angemeldet, bis er sich selbst abmeldet. Daher ist ein Konstruktor mit der Instanz der DB-Klasse sowie die Überprüfung, ob der Benutzer angemeldet ist für die User-Klasse eine Voraussetzung, um in den anderen Verzeichnissen mit dem Objekt der Klasse User weiter arbeiten zu können. Dadurch wird der Code in den anderen Verzeichnissen minimiert. Die Instanz der DB-Klasse wird benötigt, weil in der Klasse User auf die bestehenden Methoden der Klasse DB zugegriffen werden soll, um Redundanz zu minimieren. Die Prüfung des Benutzers ist von großer Bedeutung, da die richtigen Daten des jeweiligen Benutzers weitergegeben werden müssen.

Bei der Abmeldung im Deskriptiven-Zustand wurde die Funktion session_destory verwendet. Jedoch muss bei dem Präskriptiven-Zustand noch der angemeldete Benutzer aus der User_Session Tabelle gelöscht werden.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/img/logoutneu.PNG"></br></br>

Hier muss die Funktion wie oben erwähnt, nicht neu geschrieben werden, sondern die Funktion von der DB-Klasse verwendet werden mithilfe der Instanz \$db.

### Profil

Die Abbildung zeigt den alten Code. Auch hier sind Redundanzen zu erkennen. 

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/img/profil_alt.PNG"></br></br>

Außerdem zieht sich die ganze IF-Anweisung bis Zeile 111, was den Code unübersichtlich macht. Damit aus der Datenbank die Daten des Benutzers ausgegeben werden, wurde print_r($row[]) verwendet. Da es ein Array ist, beginnt der Index bei 0. Die nullte Stelle in der Datenbank Tabelle User ist die ID des Benutzers. Durch die Bezeichnung ist unübersichtlich, welches Attribut des Benutzers ausgegeben wird. So müssten die Attribute immer abgezählt werden, was zum Problem führt. Sollte in der Tabelle Änderungen vorgenommen werden, wie das Ergänzen oder löschen eines Attributes, so ist man gezwungen, auch in dem Code die Indexe zu aktualisieren, da die Indexe sich ändern. Dies führt zu Komplikationen und die Wartbarkeit wird stark beeinflusst. Aufgrund dessen, dass die E-Mail des Benutzers als Session-Variable abgespeichert wird, ist die SQL-Abfrage wesentlich langsamer, als wenn die ID des Benutzers verwendet wird. Zudem kann die E-Mail von dem Benutzer selbst aktualisiert werden und die ID des Benutzers bleibt immer identisch. Die eben genannten Probleme werden durch den Präskriptiven-Zustand beseitigt in nächste Abbildung.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/img/profil_neu.PNG"></br></br>

Durch die Funktion data können die Datensätze des angemeldeten Benutzers aus der Datenbank ausgegeben werden. Als Beispiel würde für die Ausgabe des IDs $data-$>$idUser verwendet werden. Hier ist ersichtlich, dass nicht mit dem Index gearbeitet wird, sondern direkt die Atributte der Tabelle User aufgerufen werden. So ist die Ausgabe nachvollziehbar und beim Hinzufügen von Attributen muss in dem Quellcode nichts abgeändert werden, was die Wartbarkeit steigert. Die Schleifen wurden reduziert und der HTML-Code ist vom PHP-Code getrennt. Für die Ausgabe wurde außerdem eine Funktion geschrieben, damit die Ergebnisse auch korrekt angezeigt werden, wie beispielsweise Umlaute. Zusätzlich hat der Benutzer die Möglichkeit, seine Daten abzuändern oder sein Konto zu löschen, auch hier wurde der Code verbessert und ist im Anhang einzusehen. 

### Singleton

Es wurde ein Entwurfsmuster in dem Präskriptiven-Zustand eingebaut. Das Singleton hat drei Methoden, dabei sorgen die Privatisierung des Konstruktors und der Methode Clone lediglich dafür, dass keine Instanz der Klasse erstellt werden kann, ohne über die Methode $getInsance$ zu gehen. Grund für die Verwendung des Entwurfsmusters ist, dass nur eine Instanz der Klasse DB erzeugt werden soll, wie bereits im Abschnitt erläutert wurde. Zudem soll die DB-Klasse nicht geklont werden, denn das geklonte Objekt referenziert nicht im Speicher auf das gleiche Objekt wie die Instanz der DB-Klasse. Sollten beide Objekte verwendet werden und in der Zukunft eins der beiden verändert werden, so wird sich das andere Objekt nicht automatisch ändern, was in dem Quellcode zu Komplikationen führt. Aufgrund dessen, dass ein Entwurfsmuster nur bei objektorientierter Programmierung verwendet werden kann, konnten der Singleton implementiert werden, weil dieser ein Problem in der DB-Klasse gelöst hat.


> "" 

> "" 



**Beispiele:** </br>

<img width="500" alt="" src=""></br></br>




## Organisation