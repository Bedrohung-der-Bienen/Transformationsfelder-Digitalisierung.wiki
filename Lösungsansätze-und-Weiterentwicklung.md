Für einen Gesamtüberblick über die Ergebnisse aller durchgeführten Methoden und das Ausmaß der Verbesserungen sowie den Aufwand einschätzen zu können, wurde letztlich ebenfalls eine Analyse durchgeführt. Um die Analyse durchführen zu können, wurden die aus Kapitel _Auswertung_ entstandenen Ergebnisse bewertet. Bei der Analyse wurde die Höhe der Verbesserung und Aufwand der Verbesserungsvorschläge bewertet. Ähnlich wie bei Kapitel _Interviews_. Die rot markierten Probleme wurden aus Sicht des Teams in den jeweiligen vier Abschnitten eingeteilt und priorisiert.
Dabei wurden zwei Prioritäten festgelegt, die im Projekt noch durchgeführt werden sollen. Die Priorität 1 ist unten rechts in der Abbildung zu sehen, welches eine rote Umrandung ausweist. Zunächst sollten mit einem kleinen Aufwand große Verbesserungen erfolgen. Dadurch können Verbesserungen schnell erfolgen. Die Priorität 2 (gelbe Umrandung) soll ebenfalls große Verbesserungen erzielen, jedoch mit größerem Aufwand. Da dies aufwändiger ist, vom zeitlichen Aspekt, ist dies als zweite Priorität eingestuft worden. Die anderen beiden Abschnitte wurden des Weiteren nicht betrachtet, weil es im Rahmen des Projekts nicht mehr möglich war, es umzusetzen.

<img width="1000" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Bilder%20f%C3%BCr%20Evaluation/prio.png"></br></br>

Im Folgenden wird aufgelistet, welche Probleme in der Priorität 1 \& 2 stehen.

* Priorität 1:
   - (Profil) Dropdown nicht optimal
   - Es fehlt eine allgemeine Erklärung, was dieser Katalog ist und was er tut
   - Was sind das denn für Pflanzen? Allgemein oder für Wildbienen oder Honigbienen?
   - Keine Verlinkungen bei Bienenwissen (Hilf mit!)
   - Direkt „Schutz der Bienen“ -> Eher erst auf die Bedrohung eingehen
   - Beim Speichern springt das System direkt zur Merkliste immer wieder zurück
   - Icon Besen und Kalender nicht eindeutig identifizierbar
*  Priorität 2:
   - Kommentar kann nicht wieder gelöscht oder überarbeitet werden
   - Wissen über Wildienenarten aufzeigen (deutlich machen, dass Fokus auf Wildbienen liegt)
   - Mehr Informationen über einsäen oder einpflanzen (Videos usw.)
   - Design sehr schlicht gehalten, Bilder nicht einheitlich
   - Warum gibt es keine Auskunft über einzelne Wildbienen mit Fotos etc.? --> Statt _Bienenwissen_ eventuell nur Bienen oder Bienenarten.

## Weiterentwicklung

Nun soll aufgezeigt werden, wie die Probleme in Priorität 1 gelöst worden sind. Die Erläuterungen werden in den nächsten Abschnitten wiederzufinden sein.

### Dropdown-Menü

Das in der Navigationsbar vorhandene Dropdown-Menü, wurde als ein großes Usability Problem eingestuft, da es nicht fixiert war. Das heißt, es hat sich immer wieder zugeklappt, trotz das die Maus sich auf dem Element befindet. Der User konnte dadurch sich weder abmelden, noch auf sein Profil gelangen. Es hat erst durch mehrmaligen Versuchen letztlich geklappt. Das Problem wurde beim Usertest 2 in Kapital Think Aloud und der heuristischen Evaluation identifiziert und als sehr störend eingestuft. Die Änderungen wurde durch eine kleine Ergänzung im Code erfolgt. Dafür wurde das Menü fixiert, wenn die Maus sich auf dem Element befindet. Außerdem wurde der Inhalt bzw. Funktionalität ebenfalls verändert. Im Dropdown befanden sich zwei Möglichkeiten: Profil und Abmelden. Da jedoch aber die Überschrift des Navigationselements _Profil_ heißt, wurde der Unterpunkt _Profil_ entfernt, um überflüssige Informationen zu vermeiden. Stattdessen kann man nun auf _Bearbeiten_ klicken, um das Profil schneller anpassen zu können.

<img width="1000" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Bilder%20f%C3%BCr%20Evaluation/dropdownvorhernachher.png"></br></br>

Für den Code diesbezüglich siehe die [Navigationsleiste-Code](https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/wiki/Navigationsleiste-Code).


### Verlinkungen

_Hilf mit!_ befindet sich auf der Seite _Bienenwissen_ und fordert Nutzer aktiv auf, mitzuhelfen. Aus der heuristischen Evaluation und den Usertests 2 \& 3 ist dieses Problem identifiziert worden. Es wird als großes Usability Problem eingestuft und ist aus Sicht des Teams als hohe Priorität angesehen worden. Dort sollten Links zu externen Webservices sein, die auf verschiedene Hilfsmöglichkeiten verweisen. Nun wurde nach Recherchen geeignete Seiten gesucht und im Code ([_siehe Hilf mit Überarbeitung_](https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/wiki/Navigationsleiste-Code)) eingefügt. 

### Pflanzenkatalog bearbeiten

Hier ist das Problem gewesen, dass der Besen und Kalender Icon nicht eindeutig identifizierbar war. Aus der heuristischen Evaluation und den Usertests 2 \& 3 ist dieses Problem identifiziert worden. Nun wurden diese geändert und zusätzlich wurden Tooltips hinzugefügt. Wenn also mit der Maus auf das Icon navigiert und dort verweilt, sieht man die Bedeutung dessen.

<img width="1000" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Bilder%20f%C3%BCr%20Evaluation/iconvorhernachher.png"></br></br>

Zudem war es nicht eindeutig, was der Pflanzenkatalog ist und wofür es eingesetzt werden kann. Daher wurde am Anfang zunächst ein Text verfasst, welches dieses Problem eliminiert. Zum Beispiel war nicht klar, was genau das für Pflanzen sind in dem Katalog. Sind das allgemeingültige Pflanzen, speziell für Wildbienen oder Honigbienen? Solche Fragen wurden beantwortet, damit für mehr Verständnis gesorgt wird.
Für den Code diesbezüglich siehe ([_Pflanzenkatalog-Code_](https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/wiki/Navigationsleiste-Code)). 

### Bienenwissen bearbeiten

Auf der Seite _Bienenwissen_ wird erstmals direkt Informationen über den Schutz der Bienen übermittelt. Jedoch sollte für eine bessere Verständnis erklärt werden, dass die Bienen bedroht sind und dementsprechend auch geschützt werden müssen. Daher wurde die Reihenfolge der Inhalte geändert. Das Problem resultierte aus der heuristischen Evaluation.
Für den Code diesbezüglich siehe ([_Bienenwissen-Code_](https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/wiki/Navigationsleiste-Code)).

### Merkliste

Bezüglich des Speicherns von verschiedenen bienenfreundlichen Pflanzen gab es das Problem, dass nach jeder Speicherung das System zu Merkliste gesprungen ist. Das heißt, der User muss immer wieder zum Katalog zurückkehren, wenn er bzw. sie noch weitere Pflanzen merken möchte. Das Problem resultierte aus der heuristischen Evaluation sowie beim Usertest 3 und wurde als großes Usability Problem eingestuft. Es wurde dadurch gelöst, dass nach jedem Speichern, keine Weiterleitung zur Merkliste mehr stattfindet.
Für den Code diesbezüglich siehe ([_Merkliste-Code_](https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/wiki/Navigationsleiste-Code)). 

## Lösungsansätze für die Priorität 2

In diesem Abschnitt werden die Lösungsansätze für die Prio 2 beschrieben. Wie bereits erwähnt, wurden diese Probleme als große Verbesserung und großer Aufwand eingestuft. Aufgrund des Zeitmangels wurde von dem Team beschlossen, für diese Probleme nur Lösungsansätze zu entwerfen, statt diese zu implementieren. Im Folgenden werden die Lösungsansätze in jedem Abschnitt ausführlich beschrieben.

### Kommentare kann nicht wieder gelöscht oder überarbeitet werden

Ein Benutzer hat die Möglichkeit, seine Erfahrung über eine Pflanze anhand von Kommentare mitzuteilen. Jedoch können diese nicht bearbeitet oder gelöscht werden. Für das Problem, dass die Kommentare nicht bearbeitet bzw. gelöscht werden können, wurden zwei Lösungsvorschläge entwickelt. 

* Die erste Variante:

  - Bei dieser Lösungsansatz wurden bei den Kommentaren Icons für das Bearbeiten und Löschen eingefügt. Somit hat ein Benutzer die Möglichkeit, in der Pflanze auf sein Kommentar zugehen und dies durch die beiden Icons zu bearbeiten oder zu löschen. Des Weiteren kann der Benutzer nach eigene Kommentare suchen, um diese schneller zu finden.

* Die zweite Variante:

  - Hier soll das Problem durch eine Funktion, welches die eigenen Kommentare in dem Profil anzeigt, gelöst werden. So wird einem Benutzer all seine Kommentare nach der Anmeldung im Profil angezeigt und diese können dort bearbeiten oder gelöscht werden, ohne nach diese in den Pflanzen suchen zu müssen.

<img width="1000" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Bilder%20f%C3%BCr%20Evaluation/l1.png"></br></br>

### Design sehr schlicht gehalten, Bilder nicht einheitlich

Bei der Evaluation wurde das Problem identifiziert, dass das Design sehr schlicht ist und die Bilder nicht einheitlich dargestellt wurden. Dieses Problem ist für die Nutzung der Webanwendung sehr wichtig, da ein Benutzer die Anwendung uninteressant finden kann und diese nicht nutzen würde. Bei diesem Lösungsansatz soll das Design für die Startseite umgeändert werden. Dafür soll ein anderes Hintergrundbild verwendet werden, wie zum Beispiel ein Bild, welches eine Wildbiene und Blume enthält. Des Weiteren wurden weitere Bilder von Wildbienen eingefügt, welche einheitlich abgebildet sind. Außerdem entschied sich das Team, den Navigationsstab _Bienenwissen_ mit _Die Wildbienen_ zu ersetzen, da es in der Anwendung speziell um Wildbienen handelt. Somit soll das Design farbiger und attraktiver erscheinen und die Interesse der Benutzer steigern.

<img width="1000" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Bilder%20f%C3%BCr%20Evaluation/l1-1.png"></br></br>

### Keine Informationen über die Wildbienen

Bei diesem Problem wurde kritisiert, warum es keine Auskunft über die einzelnen Wildbienen und Bilder gibt. Demnach wurde das Problem wie in dem vorherigen Abschnitt _Design sehr schlicht gehalten, Bilder nicht einheitlich_ mit Design und Bilder, welches unterschiedliche Bilder von Wildbienen enthält und das Design geändert wurde, gelöst. Des Weiteren können mehr Informationen über die Wildbienen erlangt werden, wenn _Die Wildbienen_ aufgerufen wird. Denn zuvor wurden allgemein Informationen über Bienen bereitgestellt, nun werden dort nur Informationen über die Wildbienen übermittelt. Zusätzlich wurde ein Bilderkarussell eingefügt, in dem einzelne Wildbienenarten mit dessen Namen dargestellt werden.

<img width="1000" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Bilder%20f%C3%BCr%20Evaluation/l3.png"></br></br>

### Wissen über Wildbienenarten aufzeigen

Bei diesem Problem wurde bemängelt, dass der Fokus nicht eindeutig sei. Demnach wurde das Problem bereits durch andere Probleme wie in den Abschnitten _Keine Informationen über die Wildbienen_ und _Design sehr schlicht gehalten, Bilder nicht einheitlich gelöst_. Diesbezüglich wurde das Design geändert und zusätzlich mehr Bilder über die Wildbienen hinzugefügt. Außerdem wurden mehr Informationen über Wildbienen integriert. Jedoch wurde noch ein Lösungsansatz entwickelt, in dem auf der Startseite ein weiteres Bilderkarussell eingebaut wurde. Wird die Webanwendung _FeedBee_ aufgerufen, erscheint die Startseite und so stehen die Bilder der Wildbienen und dessen Bezeichnung im Fokus. So kann verdeutlicht werden, dass der Fokus dieser Webanwendung auf Wildbienen liegt.

<img width="1000" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Bilder%20f%C3%BCr%20Evaluation/l4.png"></br></br>

### Mehr Informationen über einsäen oder einpflanzen

Im Pflanzenkatalog sind mehrere Pflanzen aufgeführt. Zu jeder dieser Pflanzen gibt es eine **Beschreibung**, **Steckbrief** und **Kommentare**. Bei diesem Problem wurde kritisiert, dass es wenige Informationen über das Einsäen der Pflanzen gibt. Um dieses Problem bewältigen zu können, wurde in der $Beschreibung$ eine detaillierte Anleitung eingefügt. Somit gibt es keine kurze Beschreibung mehr, sondern eine umfangreiche Übermittlung der Informationen. Zusätzlich wurden Videos eingefügt, welche Informationen über die jeweilige Pflanze enthält bzw. Auskünfte über das Einsäen und Pflegen einer Pflanze übermittelt.

<img width="1000" alt="" src="https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/blob/main/FeedBee/Bilder%20f%C3%BCr%20Evaluation/l5.png"></br></br>

Nächste Kapital: [Final Dokumentation Evaluation](https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/wiki/Final-Dokumentation-Evaluation).
