## User Experience / UI
Das User-Interface der Anwendung muss schnell und einfach zu verstehen sein, damit die eingebauten Funktionalitäten vom Nutzer auch optimal genutzt werden können. In der Gestaltung der Bedienoberfläche (UI) geht es explizit um die Anordnung von Gestaltungselementen wie Icons, Eingabe-Feldern, Buttons, Navigationen oder auch Texten. Diese sollten so platziert und gestaltet werden, wie es der Nutzer aus anderen Applikationen oder Anwendungen gewohnt ist und daher auch von der Funktion des jeweiligen Elementes erwartet. Das UI-Design ist also eher funktionsorientiert. Damit der Nutzer aber auch von der emotionalen Seite angesprochen wird, spielt die User Experience (Nutzererfahrung) eine wichtige Rolle. Diese zeichnet sich zum einen durch die Ästhetik der Anwendung aus, aber auch durch spielerische Elemente, die den "Joy of Use" der Anwendung steigern und ein positives Nutzererlebnis schaffen. Dafür sollen negative Gefühle wie Ärger und Frustration vermieden und ein Gefühl von Persönlichkeit erzeugt werden, um die Motivation des Nutzers langfristig aufrecht zu erhalten (https://bit.ly/2OkMZ4M). Eine emotionale Ansprache der Nutzer kann zum Beispiel durch Feedback-Aktionen zu den Handlungen des Nutzers, wie mit Hilfe von Animationen gestaltet werden. Auch der Einsatz von visuellen Elementen wie Bildern, Grafiken, Icons oder Filmen kann ein positives Erlebnis beim Nutzer hervorrufen. Außerdem ist eine Form der Personalisierung ebenso wichtig, indem der Nutzer zum Beispiel eigenen Einstellungen in der Anwendung vornehmen kann.

Um eine intuitiven Bedienung und ein ansprechendes Design der Anwendung umzusetzen, wurde u.a. das Material Design von Bootstrap (https://getbootstrap.com/) zur Orientierung herangezogen. Besonders in der Gestaltung und Ausrichtung der einzelnen Elemente wie Buttons, Icons, Überschriften, usw. wurden daraus wichtige Informationen entnommen, die für ein übersichtliches Layout wichtig sind und von Nutzern bereits "erlernt" wurden. Wiederkehrende Elemente wie z.B. Überschriften, verschiedene Buttons oder die Navigationsleiste sind in einem einheitlichen Design gestaltet und werden immer an der selben Position platziert, damit der Nutzer sich einfacher orientieren und seine Bedürfnisse schnell verfolgen kann, ohne darin behindert zu werden. Die verwendeten Icons wurden so ausgewählt, dass sie zum Einen leicht verständlich und intuitiv, zum Anderen aber auch visuell anschaulich sind. Die verwendeten Farben in der Anwendung sind eher gedeckt gehalten und wurden als ästhetisch ansprechend empfunden, da sie eine ruhige Ausstrahlung haben und das Design dadurch nicht zu aufdringlich, sondern schlicht, einfach und trotzdem stilvoll wirkt. </br>

Außerdem wird mit möglichst kurzen und prägnanten Überschriften und Texten gearbeitet, sodass der Nutzer alle relevanten Informationen auf einen Überblick schnell erhält und sich besser zurechtfindet.

Es wurde darauf geachtet, dass im Frontend die Usability Heuristiken für Interaction Design von Jacob Nielsen berücksichtigt werden.</br>

> "The system should always keep users informed about what is going on, through appropriate feedback within reasonable time." (https://bit.ly/1OmnAgZ) 

> "Error messages should be expressed in plain language (no codes), precisely indicate the problem, and constructively suggest a solution." (https://bit.ly/1OmnAgZ) 

Aus diesem Grund werden den Nutzer innerhalb der unterschiedlichen Prozesse Error- bzw. Succes-Meldungen mit dem entsprechenden Feedback angezeigt. Diese Error- und Success- Meldungen wurden außerdem einheitlich gestalten.</br>

**Beispiele:** </br>

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/Ansichten/Fehler-Medung.png"></br></br>

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/Ansichten/Success-%20registieren.png"></br></br>

Die Anwendung handelt es sich um eine Responsive Website, basierend auf der Bildschirmauflösung des genutzten Endgeräts, benutzerfreundlich angezeigt werden. Das Layout der Anwendung wurde dabei so flexibel gestaltet, dass es auf Computern, Tablets und Smartphones eine gleichbleibende Benutzerfreundlichkeit bietet und die Inhalte vom Nutzer schnell und barrierearm aufgenommen werden können.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/Ansichten/Responsive.jpg"></br></br>


## Organisation
Bei der Implementierung wurden die Kenntnisse der Gruppenmitglieder berücksichtigt und die Aufgabenverteilung durchgeführt. Daraus ergab sich das zwei der Teammitglieder Kenntnisse in der Frondent Entwicklung und zwei Teammitglieder Frontend und backend Entwicklung beherrschen. Demnach wurden die Issues so verteilt, dass zwei Mitglieder sich mit dem Frontend beschäftigen und zwei Mitglieder mit dem Backend. Die Isseus wurden in der ersten Phase des Projektes (Vision und Konzept) in dem Modul „Design Sprint“ durch die Teammitglieder erstellt. Diese beinhalten die notwendigen Funktionen und Anforderungen. Die Issues wurden nach Notwendigkeit und Wichtigkeit sortiert und durchgeführt, d. h. als erstes wurde beispielsweise ein Navigationsbar implementiert, damit nach der Reihe die einzelnen Funktionen implementiert werden können. Somit wurde als erstes Frontend implementiert und darauffolgend das backend. Gab es ein Problem bei einem Issue, so wurde in GitHub anhand Kommentare diskutiert. 
Bei der Sortierung der Issues wurde darauf geachtet, ob es ein Backburner oder Frontburner ist und ob die sich in der Bearbeitung (in Progress) befindet oder noch für die Implementierung warten müssen (Ice Box). In Frontburner wurden die Issues eingefügt, die primär umgesetzt werden müssen und in Backburner wurden die Issues eingefügt, die nach den Frontburner umgesetzt werden können. Um die Implementierung rechtzeitig durchführen zu können, wurde festgelegt, dass vier Issues in der Woche abgeschlossen werden müssen.

## Projektplan
Das Projektplan wurde so erstellt, dass als Erstes eine Revision stattfindet. Darauffolgend wurden die Artefakte einkalkuliert, die bei der Implementierung behilflich sein werden oder notwendig sind. Dazu gehört ein ER-Diagramm oder ein Klassendiagramm für die Anwendung. Des Weiteren wurden die Details berücksichtigt, die für die Implementierung notwendig sind, wie zum Beispiel Datenbank anlegen oder Datenbank mit Inhalten befüllen. Als Nächstes wurde die Implementierung nach Startseite, Bienenwissen, Pflanzenkatalog, Merkliste, Anmeldung und Registrierung und Profil eingegliedert.Somit wurde zur erst die Startseite implementiert, folgend das Bienenwissen und dies wurde nach der Reihenfolge der Punkte durchgeführt. Letztendlich sollte die Dokumentation für das Projekt angefertigt werden und die Präsentationsfolien erstellt werden. In den Meilensteinen wurde ein Treffen mit den Gruppenmitglieder organisiert und das Projekt besprochen und die Teammitglieder wurden untereinander über den aktuellen Stand informiert.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/Projektplan.PNG"></br></br>

## Sitemap
Es wurde eine Sitemap erstellt, indem die hierarchische Struktur der Webanwendung dargestellt wird. Dadurch soll eine Übersicht über die Beziehungen der Dateien wiedergegeben werden. 
In der Sitemap wurde die Navigationsbar in einem Kästchen dargestellt. Diese enthält die Dateien wie „index.php“, „Bienenwissen.php“, „Pflanzenkatalog.php“, „pflanze.php“, „Aussaatkalender.php“ und „login.php“. Des Weiteren wird die Navigationsbar bei einer Anmeldung um „Merkliste.php“ erweitert. Das bedeutet, die Merkliste erscheint nur dann in der Navigationsbar, wenn eine Anmeldung oder Registrierung erfolgt. Somit können nur angemeldete Benutzer eine Pflanze in die Merkliste einfügen. Eine Pflanze kann von der Pflanzenkatalog oder nach der Ansicht einer Pflanze gemerkt werden. Jedoch um eine Pflanze von der Merkliste entfernen zu können, muss der Benutzer die Merkliste öffnen und die Pflanze entfernen. Hat sich ein Benutzer angemeldet, kann das Profil aufrufen werden. Folglich kann ein Profil bearbeitet oder gelöscht werden. Die Abmeldung kann jederzeit von der Navigationsbar durchgeführt werden.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/sidemap.PNG"></br></br>

## Startseite

Zunächst wurde die Navigationsbar dargestellt. Die Navigationsbar wurde mit Hilfe vordefinierter Klassen in Bootstrap-Dokumenten komplett und voll responsive für alle Geräte erstellt. Links das Logo und rechts die Seitentitel wurden platziert.  mit Bewegung des Maus über den Seitentitel, ändert sich die Farbe des Seitentitels in Orange, um unsere Platzierung auf der Seite besser erkennen zu können, sowie die in der Menüleiste verwendeten Icons zeigen gut ihre Übereinstimmung mit den Seitentiteln.

Zu dem wurden mehrere Bilder von Wildbienen nebeneinander mit einer Carousel (Das Karussell ist eine Diashow zum Durchlaufen einer Reihe von Inhalten, die mit CSS-3D-Transformationen und etwas JavaScript erstellt wurde. Es funktioniert mit einer Reihe von Bildern, Text oder benutzerdefiniertem Markup. Es umfasst auch Unterstützung für vorherige/nächste Steuerelemente und Anzeigen) hinzugefügt, um das Auge mehr anzusprechen. Dabei wurde das Ziel der Webseite, darüber platziert.

Darunter ist ein Vorschlag für das Aussäen einer Pflanze (in diesem Fall der Thymian) zu sehen. Dieses wurde mit zwei Bildern ausgestaltet, die einen Hyperlink zu der Pflanze beinhalten. Die Texte neben den Bildern wurden verkürzt, damit es zu keiner Flut von Informationen kommt und diese tatsächlich durchgelesen werden können.

Der Footer der Seite wurde auch in Farbe und Stil komplett in Übereinstimmung mit der Navigationsbar mit dem Logo am unteren Rand der Seite platziert.

<img width="500" alt="Startseite" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/Ansichten/Startseite.jpg"> </br>

## Bienenwissen

Hier wurde eine weiteres Element ” Bienenwissen“ implementiert und wurden alle Themen mit verschiedenen Bildern unterstützt. Außerdem sind Links zu externen Seiten hinzugefügt worden, um mehr Wissen aneignen zu können oder dieses zu vertiefen. Dort sind umfangreiche und bedeutende Informationen über Bienen vorhanden. Folgende Themen sind aufzufinden:

* __Schutz der Bienen.__ Wie ersichtlich ist, wurde hier die Bedeutung des Erhalts der Biodiversität und die Rolle der Wildbienen für die Artenvielfalt und Biodiversität betont. Für weitere Informationen wurde auch einen Link zur Website des Bundesministerium für Ernährung und Landwirschaft platziert, über die diesbezüglich weitere Informationen eingeholt werden kann.

<img width="500" alt="Bienenwissen" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/Ansichten/bienenwissen.PNG"> </br>
    
* __Bedrohung.__ Hier ist eine kurze Beschreibung der Faktoren, die Bienen bedrohen.  Unter dieser Beschreibung befindet sich auch ein Link zu dieser Erklärung.

<img width="500" alt="Bienenwissen" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/Ansichten/Bedrohung.jpg"> </br>

* __Hilf mit!__ Hier ist ersichtlich, dass die Darstellung der Informationen einem Grid ähneln. Grund hierfür ist es gewesen, die Hilfsmöglichkeiten möglichst kompakt darzustellen.

<img width="500" alt="Startseite" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/Ansichten/Hilf%20mit.png"> </br>

* __Faszination Wildbienen.__ Hier sind fesselnde Informationen über Wildbienen, welches u. a. über die Lebensweisen der Bienen erklärt.   

<img width="500" alt="Bienenwissen" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/Ansichten/Faszination%20Wildbienen.jpg"> </br>

* __Erstaunliche Fakten über Bienen.__ Hier wurde verschiedene (insgesamt 10) Fakten über Bienen aufgelistet.

<img width="500" alt="Bienenwissen" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/Ansichten/Fakten.jpg"> </br>

## Pflanzenkatalog

Das nächste implementierte Element in der Navigationsbar ist das Pflanzenkatalog. Die Suchleiste für Pflanzen wurde direkt über dem Filter und breiter implementiert, damit es nicht übersehen wird. Der Filterbereich ist in fünf Schaltflächen unterteilt.  Vier Schaltflächen beziehen sich auf die Jahreszeiten und eine Schaltfläche bezieht sich auf Filter zurücksetzen. Mit Anklicken auf die gewünschte Jahreszeit werden die Pflanzen dieser Jahreszeit angezeigt. Auf den jeweiligen Cards einer Pflanze sind Icons zu sehen, welche die Monate darstellt, wann die Pflanze angebaut werden kann, die Art und Methode der Bepflanzung, die benötigte Licht- und Sonnenmenge sowie die Menge der Bewässerung. Durch Klicken auf die Schaltfläche Filter zurücksetzen werden die gefilterten Elemente zurückgesetzt.

Neben den Namen der jeweiligen Pflanze sind Bookmark-Icons zu sehen, um es in die Merkliste hinzufügen zu können. Dies kann jedoch nur passieren, wenn man angemeldet ist. Außerdem können Benutzer nun sehen, wie die Bewertung zu dieser Pflanze ist. Dabei kann gesehen werden wie viele Bewertungen gemacht worden sind und wie viele Sterne es im Durchschnitt hat. Dieses ist nur provisorisch vorhanden und hat (noch) keine Funktionalität.

<img width="500" alt="Pflanzenkatalog" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/Ansichten/pflanzenkatalog.PNG"> </br>

## Pflanze
Über den Pflanzenkatalog gelangt man nun zu einer bestimmten Pflanze. Dort können verschiedene Informationen über die jeweilige Pflanze eingesehen werden. Falls wieder zum Pflanzenkatalog gewechselt werden will, gibt es einen \enquote{Zurück}-Icon der benutzt werden kann. Auch hier ist neben dem Namen der Pflanze ein Bookmark-Icon zu sehen, um es bei Wunsch in die Merkliste einfügen zu können. Außerdem ist immer rechts vom Namen ein kleines dazugehöriges Bild enthalten.  Darunter ist eine kleine Navigationsbar mit jeweils drei Elementen zu finden, die dazu dient, die verschiedenen Inhalte voneinander zu trennen, um einen Überblick zu schaffen. Es handelt sich dabei, um die Beschreibung, den Steckbrief und die Kommentare.

<img width="500" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/pflanzeoben.png"> </br>

Dabei ist die Beschreibung automatisch das aktive Element, wenn die Pflanze geöffnet wird.

### Beschreibung, Steckbrief und Kommentare
Bei der Beschreibung ist zunächst ein Karousell zu sehen, in dem Maximal drei Bilder der jeweiligen Pflanze nacheinander angeschaut werden können. Das erfolgt entweder automatisch oder durch die Pfeile rechts und links kann dieses auch manuell bedient werden. Unter dessen ist eine Beschreibung zur Pflanze zu finden die u.a. auch eine Anleitung beinhaltet, wie die Pflanze zu säen ist. Außerdem eine Erklärung, was bei der Pflege zu beachten ist.

<img width="500" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/pflanzebeschreibung.png"> </br>

Wenn zum Steckbrief gelangt wird, sind alle Informationen nochmals kurz und bündig aufgelistet. Dadurch können schnell und sicher die relevanten Informationen durchgelesen werden.

<img width="500" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/pflanzesteckbrief.png"> </br>

Als nächstes kann zu den Kommentaren gelangt werden, um zu lesen, was andere Benutzer über die Pflanze denken. Dabei kann gesehen werden welcher Benutzer, wann und was kommentiert hat. Falls man selbst etwas zu kommentieren hat, gibt es einen Eingabefeld, welches auch durch zwei diagonale Linien unten rechts zu vergrößern ist. Durch den Button \enquote{Kommentieren} kann der Kommentar veröffentlicht werden. Falls kein eigenes Profilbild hochgeladen wurde, gibt es für diesen einen Platzhalter-Bild.

<img width="500" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/pflanzekommi.PNG"> </br>

## Merkliste

Hier werden die gemerkte(n) Pflanze(n) in der Merkliste aufgelistet. Wie bereits erwähnt, durch das Anklicken auf den Bookmark-Icon, wird dieses schwarz gefärbt. Dies symbolisiert, dass es letztlich gespeichert wurde.

Das Hinzufügen geschieht nur, wenn sich der Benutzer angemeldet hat. Ist dies geschehen, ändert sich die Menüleiste und ein Element namens \enquote{Merkliste} erscheint darin.

<img width="500" alt="Merkliste" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/Ansichten/Merkliste.jpg"> </br>


## Registieren

Um sich anmelden zu können, muss der Benutzer sich zunächst im System registrieren. Aus diesem Grund wurde das Registierungselement implementiert, in dem der Benutzer seine Daten, wie: Vorname, Nachname, Benutzername, E-Mail-Adresse und ein Passwort in das System eingeben muss. Schließlich muss dieser auf die Schaltfläche Registrieren klicken.  Auf diese Weise erhält er nach Eingabe der korrekten persönlichen Daten eine Success-Meldung, dass er im System registriert ist.

Wenn der Benutzer  bereits im System registriert ist, kann er auf das Anmelden unterhalb des Registrierungsbuttons klicken, um sich letztendlich anzumelden.

<img width="500" alt="Regiestieren" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/Ansichten/register.PNG"> </br>


## Anmelden und Abmelden

Hier wurde ein Login-Screen implementiert, in welchem der Benutzer sich mittels E-Mail-Adresse und Passwort einloggen kann. Darüber hinaus wurde eine Checkbox unterhalb des Passworts platziert, das aktiviert werden kann, um im System angemeldet zu bleiben.

Wenn der Benutzer sein Passwort vergessen hat, kann er sein Passwort zurücksetzen, indem er auf Passwort  vergessen? klickt.

Nach einem erfolgreichen Login wird der Benutzer auf die Profilseite weitergeleitet, wo es für den Benutzer möglich wird, dieses zu bearbeiten.

<img width="500" alt="Anmelden und Abmelden" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/Ansichten/login.PNG"> </br>

## Profil
Ist die Anmeldung erfolgt, so erscheint in der Navigationsleitse zusätzlich das Element Profil. Dort ist ein Dropdown-Menü integriert, welches zwei Elemente besitzt: Profil und Abmelden.

<img width="250" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/profildrop.png"> </br>

Wird auf das Profil gedrückt, gelangt man zu seinem eigenen Profil. Dort ist das eigene hochgeladene Profilbild mit seinem Namen als erstes zu erkennen. Darunter kann der Benutzername, die E-Mail und das Passwort gesehen werden. Dabei wird das Passwort aber nur verschlüsselt angezeigt. Will der Benutzer seine Angaben modifizieren, so kann es auf den Bearbeiten-Button drücken.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/profilll.png"> </br>

Danach können die Daten geändert und gespeichert werden. Daten wie, der Vor- und Nachname, der Benutzername, sowie das Passwort. Das Ändern der E-Mail ist ausgeschlossen, da dies sowas wie die ID des Benutzers ist. 

<img width="250" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/profilbearbeiten.png"> </br>

Entscheidet der Benutzer sich dafür, dass angelegte Konto zu löschen, so kann er dies durch den Konto löschen-Button machen, der anstatt des anderen Buttons Bearbeiten erscheint. Jedoch erscheint erst eine Warnmeldung mithilfe von JavaScript, ob dieses tatsächlich durchgeführt werden soll.

<img width="500" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Refaktorisierte%20FeedBee/img/profilloschen.png"> </br>







