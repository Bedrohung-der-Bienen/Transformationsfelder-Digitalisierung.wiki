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

Für den Code diesbezüglich siehe unten _die Navigationsleiste-Code_:

<nav class="navbar navbar-expand-lg navbar-dark ftco_navbar bg-dark ftco-navbar-light" id="ftco-navbar">
	    	<div class="container">
	    		<a class="navbar-brand" href="index.html"><img src="img/logo2.png" alt="logo"/></a>
	    		<form action="#" class="searchform order-sm-start order-lg-last"></form>
	      		<button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#ftco-nav" aria-controls="ftco-nav" aria-expanded="false" aria-label="Toggle navigation">
	        		<span class="fa fa-bars"></span> Menu
	      		</button>
	      		<div class="collapse navbar-collapse" id="ftco-nav">
	        		<ul class="navbar-nav m-auto">
                		<li class="nav-item"><a href="index.php" class="nav-link"><img src="img/home.png" alt="" style="height: 26px;width: 26px;"> Startseite</a></li>
						<li class="nav-item"><a href="Bienenwissen.php" class="nav-link"><img src="img/bee.png" alt="" style="height: 26px;width: 26px;"> Bienenwissen</a></li>
	        			<li class="nav-item"><a href="Pflanzenkatalog.php" class="nav-link"><img src="img/plant.png" alt="" style="height: 26px;width: 26px;"> Pflanzenkatalog</a></li>
	        			<li class="nav-item"><a href="Aussatkalender.php" class="nav-link"><img src="img/planner.png" alt="" style="height: 26px;width: 26px;"> Aussaatkalender</a></li>
	            		<li class="nav-item active"><a href="login.php" class="nav-link"><img src="img/profil.png" alt="" style="height: 26px;width: 26px;"> Anmelden</a></li>
	        		</ul>
	      		</div>
			</div>
		</nav>

<img width="1000" alt="" src=""></br></br>

### Verlinkungen
### Pflanzenkatalog bearbeiten
### Bienenwissen bearbeiten
### Merkliste


## Lösungsansätze für die Priorität 2

### Kommentare bearbeiten und löschen
### Die Wildbienen
### Startseite
### Pflanzenkatalog


<img width="1000" alt="" src=""></br></br>

Nächste Kapital: [Final Dokumentation Evaluation](https://github.com/Bedrohung-der-Bienen/Transformationsfelder-Digitalisierung/wiki/Final-Dokumentation-Evaluation).
