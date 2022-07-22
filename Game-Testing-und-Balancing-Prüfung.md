## WICHTIG
**Dies war eine große Gruppenarbeit. Jeder hat die Aufgaben zusammen bearbeitet, überarbeitet, erstellt und verbessert!**
**Michelle hat für unser Team die Leitung übernommen, damit die Organisation eingehalten wird. Jamey hat die Aufbereitung von Github, Dokumente, Präsentation übernommen und war eine Hilfestellung für die Leitung. Mika hat vor allem als Support für die Tests agiert und Rechnungen erstellt.**
**Wenn ein Gruppenmitglied Probleme hatte oder Aufgaben, die nicht erledigt werden konnten, war ein anderes Mitglied da um Probleme zu lösen oder diese Arbeit zu erledigen.**


***


**_Unser Team hat über mehrere Wochen hinweg verschiedene Tests geplant. Unter anderem auch mit Testpersonen, die nichts mit dem Spiel zu tun haben, damit können wir Fehler INGAME feststellen, die für unsere Game Devs und Artist nicht offensichtlich ist._**


**_Hier werden wir alles dokumentieren. Zuerst einmal der Testplan für die Wochen. (Siehe PDF oder JPEG)_**


[Game_Testing_Plan_Custodia.pdf](https://github.com/infomediadesign/projektarbeit-ii-team2/files/9021141/Game_Testing_Plan_Custodia.pdf)


![Unbenannt-1](https://user-images.githubusercontent.com/103375187/176714491-3b526e4f-bf05-4973-a8ac-3c2a20d9f293.jpg)


***

## 27.06.2022 - 03.07.2022 (Woche 2)

**Leeres Formular für Game Testing:**

![Test](https://user-images.githubusercontent.com/103375187/178241137-90f266a1-e44d-4bc7-ae7d-ebb5281eb501.jpg)



**Erste Tests von unserem Prototypen (1 Level) mit Testern am Montag den 27.06.2022**

_Tests:_


![Test_Amelie](https://user-images.githubusercontent.com/103375187/177043019-cdc30ef9-a31a-4fb3-96c8-1f9d62c73864.jpg)
![Test_Lucas](https://user-images.githubusercontent.com/103375187/177043022-7f54a500-1592-43b4-991d-faf35431e480.jpg)


***

### Programmierer-Gespräch

**Sicherheit**
> Spielstand wird in den Game-Files gespeichert
> * Also keine Registrierung für eine externe Datenbank

> User muss sich nicht INGAME anmelden

> Je nach Webseite (bspw. Itch.IO) muss man sich anmelden um den Kauf zu bestätigen 
> * Wohnort, Name, Email, etc.
> * Vielleicht kann der Creator von Spielen darauf zugreifen (?)
> * Externe Datenbanken (?)

> Wir kriegen/brauchen keine Daten von Usern

> Sicherheit der privaten Daten ist in der Hinsicht vorhanden, da wir keine Daten sammeln wollen/brauchen

> Sicherheit gegen Copyright ist nicht vorhanden

> Wenn unser Spiel runtergeladen wird und weitergegeben wird, können wir das nicht verfolgen, noch verhindern

> Einfach herunterladen (Wenn frei, dann muss man sich nicht komplett registrieren)

> Keine Extra Anmeldung nötig



**Übertragbarkeit**
> Schwierig bis gar nicht auf andere PC-Systeme (Alias Linux, Mac, etc.)
> * Der Zeit und Skills geschuldet

> Beschränkung NUR auf Windows (XP, Vista 7, 8 oder 10/11 (64bit))


**Kompatibilität**
> Nur auf Windowsgeräten (Siehe Übertragbarkeit)
> * Alias nur PC und deren Grafikkarten

> ()Excel Downloadfile (Siehe Programmierer Dokument)

> Nur das Windows Betriebssystem wird funktionieren


**Performance Efficiency**
> Arbeitsspeicher: 2GB RAM

> Grafik: 128MB

> Speicherplatz: 200MB verfügbarer Speicherplatz

***


### Custodia Kampfsystem

Startet ein Kampf, so wird zuerst entschieden, wer als erstes angreifen darf. Dazu dient ein Würfelsystem, welches mit Werten von 1 bis 6 rechnet. Derjenige, mit dem höchsten Wert, darf anfangen.


Wie gut jemand würfelt, hängt ebenso vom Glückswert ab. Wie in bekannten PnP-Spielen, haben alle Charaktere wie Gegner einen gesetzten Glückswert. Nemo hat, zum Beispiel, einen Glückswert von +1. Würfelt Nemo nun eine 5 wird sein Glückswert dazugerechnet und hat als Endwert eine 6.


_Beispiel: Nemo (Spieler) würfelt eine (5 +1) 6 und der Gegner (Glückswert abhängig von Gegner) eine (2 +2) 4, so beginnt Nemo und darf in der Runde zuerst angreifen. Der Glückswert ist bei allen Gegnern fest, Nemo kann seinen Glückswert jedoch durch Rüstungen erhöhen._


Um zu veranschaulichen, wer zuerst angreifen darf, gibt es auf dem Bildschirm zwei Uhren. 
* Nemo = Blau 
* Gegner = Rot

Würfelt Nemo eine höhere Zahl als sein Gegner, so zeigt seine Uhr, 0 Uhr an und die des Gegners 9 Uhr. Hat Nemo angegriffen, geht die Uhr vom Gegner auf 0 Uhr und dieser kann angreifen. Haben beide Seiten ihre Aktionen betätigt, sozusagen beide stehen auf 0 Uhr, ist die Runde vorbei und es wird neu gewürfelt.


Insgesamt besitzt Nemo vier verschiedene Aktionen, die zur Auswahl stehen.


**Attack**: Der Spieler greift den Gegner an. 
Der Schaden rechnet sich Attacke (Angreifer) – Verteidigung (Verteidiger) aus. 


_Beispiel: Nemos Attack-Schaden liegt bei 5. Der Gegner hat 2 Verteidigungspunkte. So macht Nemo insgesamt 3 Schaden._

**Time**: Durch das Zeitarmband hat Nemo die Fähigkeit, die Zeit zu manipulieren. Dabei werden die Zeiger der Uhren von Nemo und seines Gegners manipuliert. 


_Beispiel: Setzt Nemo seine Fähigkeit am Anfang einer Runde ein, so wird der Zeiger seines Gegners um 1 nach hinten gesetzt. Also von 9 Uhr auf 6 Uhr. Nemos Zeiger bleibt für 2 Aktionen auf 0 Uhr. Mit jeder Aktion, die dann Nemo ausführt, bewegt sich der Zeiger des Gegners 1 nach vorne._


![image](https://user-images.githubusercontent.com/99967950/179365580-c58a2cea-702d-4f2d-84f4-e80d54b213b6.png) 
![image](https://user-images.githubusercontent.com/99967950/179365586-e2cd5c29-1c97-4ece-9e15-dfd393c3b0c9.png)


Tätigt Nemo seine Fähigkeit nach dem Angriff seines Gegners, so „friert“ er die Zeit ein und verhindert für 2 Aktionen, dass die neue Runde beginnt. 
Nemo kann diese Fähigkeit nur **1 Mal pro Runde** einsetzten.
Wie oft Nemo Time im gesamten Kampf einsetzten kann, liegt an der Batterieleiste des Armbandes, welche unter der HP-Leiste von Nemo zu sehen ist. Ist diese verbraucht, kann Nemo im Kampf kein Time mehr einsetzten. Innerhalb eines Kampfes kann jedoch Nemo einen Trank benutzen, der eine Batterie auflädt. **_Nach dem Kampf laden sich die Batterien automatisch wieder auf._**

![Screenshot_1556](https://user-images.githubusercontent.com/103375187/180448425-1b3f46f8-534e-4723-a0f7-e54748a939e7.png)



**Item**: Wie in allen Rollenspielen öffnet sich mit der Aktion Item sich das Inventar. In diesem befinden sich Tränke, die Nemo heilen, die Defence für einen bestimmten Zeitraum erhöhen oder Batterien aufladen.

**Escape**: Drückt der Spieler Escape, flüchtet Nemo aus dem Kampf. Dies kann der Spieler nur bei normalen Gegnern und nicht bei Bossen. Flüchtet der Spieler aus dem Kampf, verschwindet jedoch nicht der Gegner aus der Map, sondern bleibt an seiner Position. Versucht der Spieler wieder gegen diesen Gegner zu kämpfen, sind die HP des Gegners voll aufgefüllt.


![Screenshot_1555](https://user-images.githubusercontent.com/103375187/180448456-f0634920-33ff-4cc2-8589-d0c480f2b64c.png)


![Screenshot 2022-07-22 152351](https://user-images.githubusercontent.com/103375187/180448580-1671bcea-0ac3-4361-a8d2-775dc0223dc2.jpg)


***


## Test 02.07.2022
### Vision Statement, Unique Selling Point, Weitere Informationen zur Story


Informationen zum Tester:
> First Name: Ryn

> Age: 21

> Bartle Test: Explorer

![image](https://user-images.githubusercontent.com/103375187/177044082-5409a509-8089-4b95-b490-cbb9adc64b29.png)


**Gedanken zum Vision Statement:**

Testperson mag es. Ist interessiert durch den Vergleich zu _"Pokemon"_.
Kindheit wird durch Pokemon angesprochen. Durch den Explorer Part im Tester ist er interessiert an den historischen Ereignissen im Spiel. Er findet das Vision Statement einfach zu verstehen, er weiß worauf er sich einlässt. _"I Know what i'm getting."_


***


Wir haben dem Tester ein Scenario beschrieben.

**Der Tester geht in einen Gamestop (generell ein Laden, in dem man Games kaufen kann) und findet die Spielebox mit unserem Spiel. Darauf zu sehen ist das Custodia Cover Bild (gezeichnet von unserem Lead Artist Jamey) und der Beschreibung zu unserem Unique Selling Point + weitere Informationen.**


Beispiel Rücken der Spielebox:

_"Entdecke uralte Welten. Tauche ein in die noch lebende historische Welt, löse Rätsel und bekämpfe uralte Monster der alten Zeit in geschichtlichen Umgebungen. Erforsche die dunkle Welt um dich herum und begegne den Bossen der Vergangenheit. Besiege sie und nimm ihre Beute deines Sieges mit, um zurück in deine Zeit zu reisen. All das verpackt in einer interessanten Geschichte, in der du die Rolle von Nemo, den unbekannten Helden einnimmst und Gegenstände der Zeit einsammelst, die dir helfen in deine Welt zurückzukeheren."_

_"Du bist ein Zeitreisender, gefangen in der Vergangenheit auf der Suche nach einem Weg um in die Zukunft zu reisen, dort wanderst du durch uralten Dungeons voller Monster und Fallen.Sammelst Ausrüstung und Items, um zu überleben, kämpfst gegen Monster, lüftest verborgene Geheimnisse und erkundest eine längst vergangene Welt in einem Single-Player-Abenteuer."_


**Gedanken zum unique Selling Point:**
> Erster Gedanke: "That is interesting to me, because it is unique and that is what i like / It is a Subject i enjoy" Durch das Interesse an historischen Elementen.

**Frage gestellt ob der Tester Interesse hat es zu kaufen:**
> Das Interesse es zu kaufen besteht. "Character seem interesting" Fragt sich selbst direkt Dinge zur Story. Bspw. Wie kommt Nemo zurück in seine Welt?

> Selling Point Beschreibung weckt Neugier an der Geschichte INNERHALB des Games.

> Tester zeigt großes Interesse, da die Devs. erst das Historische herausgehoben haben und nicht, dass es um Nemo einen unbekannten Held geht. Außerdem empfindet der Tester Nemo als interessanter, da er nicht grelle Farben hat und nicht offensichtlich wie ein Held aussieht.


**Reaktion auf die weiteren Informationen zu dem Game:**
> Keyfeatures werden hier heraus genommen und die Testperson ist nun mehr interessiert, da Informationen herausgepickt werden, um das Game tiefer zu beschreiben. Bspw.: Es ist ein Single-Player.

> Durch die weitere Beschreibung des Games, kann der Spieler eine größere Sympathie entwickeln, da hier genauer beschrieben wird was im Game vorkommt.



***


### Script

_Der Tester wird nun von Level zu Level schreiten. Dieser wird pro Level eine Beschreibung seiner Gedanken und Meinung wiedergeben. Das Script wurde bereit gelegt von Michelle (Artist, Writer)._


**Story Anfang:**
> Der Anfang weckt Neugier beim Tester, vor allem da Epanox (ein Unbekannter) der Testperson ins Auge springt, da er direkt als Begleiter implementiert.

> Tester fände eine Anfangsanimation schön, da der Spieler nur mit Dialogbox zu Beginn interagiert. Bspw.: Dass man Nemo durch das Labor laufen sieht.


**1 level - Ägypten Script 1 (Tutorial Level)**
> Tester sympathisiert mit Epanox, da er ihn an Bill Cipher von Gravity Falls erinnert, durch seine Sprache und Humor. Außerdem erinnert Epanox ihn auch an Wheatly von Portal, durch seine sneacky sarkastischen Charakter.

> Die Steuerung-Erklärung ist sehr gut in den Dialog verpackt. Generell empfindet der Tester die Menge von Dialogen gut, nicht zu viel und der Humor empfindet der Tester entspannt und lustig.

> Diese Testperson möchte gern ein Tutorial wie unseres haben, da er Spiele kennt in dem man einfach rein geworfen wird mit wenig Anleitung. 

> Informationen und Lore von Gegner wurden gut in Dialogen eingebaut. Bspw.: Tester findet es gut, dass erklärt wird warum die Mumien sich bewegen können, durch die Zeitschatten.


**2 Level - Wikinger Script 2 (Schiff)**
> Gute Einführung in die Welt. Andere Game-Mechanik zu den Pyramide, guter Eindruck. Tester empfindet es als was "anderes".

> Überraschende Vorstellung des ersten Trio-Mitglied (Callidus). Durch sein Verhalten ist die Neugierde geweckt, wie die anderen des Trios sind. Tester stellt sich die Frage warum Callidus so aussieht, bspw. warum trägt er ein Laborkittel? Wieso kennt er Nemo? Woher hat Callidus das Wissen? Offene Frage kommen auf.

> Tester mag den Umschwung, dass Callidus die Krake tötet, obwohl es ihn aufregt, da er Energie in den Kampf gesteckt hat und es am Ende unnütz war....

> Tester nimmt Callidus Charakter direkt als energisch und laut wahr. Findet ihn nervig auf eine gute Weise.

> Mechaniken mit den Ausweichen der Felsen werden positiv aufgenommen, da das Risiko besteht, das Schiff zu zerstören.

**3 Level - Maya Script 3**
> Gutes Erwachen in dem Tempel. Tester mag, dass Nemo Hintergrundcharakter bekommt durch das Wissen der Mayatempel (alias Character Development).

> Tester mag den Nutzen der Fallen, da es die Lebensanzeige beeinflusst und später im Kampf dadurch zu dem Risiko kommen kann, dass man früher stirbt, wenn keine Health Potions mehr vorhanden sind. 

> Der Charakter Segnis kommt gut beim Tester an, weil er sehr anders ist zu Callidus, vor allem durch die Kennenlern-Scene. Callidus wurde eher groß und mächtig dargestellt, durch das töten der Riesenkrake und Segnis ist ein komplettes Gegenteil, da er hinter dem Podest schläft.

> Der Charakter Segnis wird wie von den Game Devs. erwartet gut erkannt. Ein sehr schläfriger Typ, der nur schnell seine Arbeit machen will.

> Das Character Development gibt mehr Einblick auf das Trio, Tester ist nun noch mehr aufgeregt wie der letzte Gegner sein wird.

**4 Level - Japan Script 4**
> Hier ist das Interesse des Testers am größten, da dieses Spiel-Scenario direkt in einem historischen Ereignis stattfindet und nicht nur in einer Epoche/Zeit/Welt.

> Mechanik von den Pfeilen die vom Himmel regnen, ist sehr gut, da der Tester es mag herausgefordert zu werden wie im Maya Tempel, da auch hier wieder Nemos Leben auf dem Spiel steht.

> Plot Development (Story) wie die Zeitschatten nun offensichtlich Menschen kontrollieren können, spiegelt dem Tester die Macht dieser Wesen wieder. Die Testperson ist sehr angetan davon.

> Tester lernt Gravis kennen und erkennt auch direkt seinen ernsten und dramatischen Charakter. Gravis gibt dem Spieler direkt einen Denkanstoß von den Dingen, die dieser durchgehend getan hat (alias Butterfly-Effect).

> Durch die Interaktion zwischen Gravis und Epanox, wird der Tester verunsichert. Außerdem bekommt der Tester größeres Interesse an Epanox, da es hier zu einem Einblick in seine Vergangenheit kommt und Epanox einen durchgehend im dunklen tappen ließ.

> Das weitere Character Development von Nemo gibt dem Tester Hoffnung, dass dieser Nachhause kommt und weitere Freundschaften schließt, da Epanox ihn als Freund bezeichnet.

**5 Level - Zukunft Script 5 (Letztes Level)**
> Tester ist schockiert, wie die Geschichte sich gewendet hat. Die Verunsicherung zwischen Gravis und Epanox hatte dem Tester von einige Zweifel hinterlassen, jedoch hatte dieser die Veränderung der Geschichte nicht vorausgesehen. 

> Set-Up wurde gelobt, von der Idee die alten Tiles in das neue Setting einzubauen. 

> Die neue Form von Epanox führte dazu, dass der Tester Epanox direkt nicht erkannt hat.

> Das Story Development ist sehr überraschend und aufregend auf den Tester, er sympathisiert nun für das Trio.

> Ende wurde gut aufgenommen. Der Tester denkt, dass Spieler sich vielleicht dann die Frage stellt, ob alles nur ein Traum war.


> Am Ende konnte der Tester sagen, dass Nemo ein Niemand war, der sich alleine gefühlt hat. Durch die Story gab es einen guten Turn-around von Nemo, vor allem zu sehen an den letzten Worten von Nemo zu Epanox.
> _"Nemo came out of the shell, they not gonna be the same person."_




## 04.07.2022 - 10.07.2022 (Woche 3)


* Erstellung von Testkombinationstabellen, Test Trees, Test Flow Diagrammen

### Testkombinationstabellen


![Tastenkombi](https://user-images.githubusercontent.com/103375187/180205904-edbbb924-dcb3-41b0-95de-56c03ee26a30.png)

***

### Test Trees

![Testtree1](https://user-images.githubusercontent.com/103375187/178149318-983c10c0-ffab-4f6d-9e19-f6809d4f1d9b.png)


Der Test-Tree um das ganze Spiel „Custodia“ ist so aufgebaut, dass man die einzelnen Inhalte erkennt. Darunter hat unser Team Optionen, UI, Charakter und Screens aufgeteilt. Bei den Optionen werden Unterpunkte wie Sound und Help bestimmt, um einem Außenstehenden erkenntlich zu machen, was an Konfigurationen in unserem Spiel vorhanden sind. Im UI werden übliche Elemente, wie beispielsweise die Dialogbox und das Inventory Icon angegeben. Bei den Charakteren werden unser Main-Charakter, Sidekick und Gegner vorgestellt, und anschließend noch einmal nach in Level unterteilt. Da wir verschiedene Screen-Layouts haben, stellen wir im Test-Tree auch noch einmal die einzelnen vorhandenen und nötigen Screens, wie Titel Screen, Game Screen und mehr. 

***

![Testtree2](https://user-images.githubusercontent.com/103375187/178149909-ae358ea8-c484-4e6c-b05a-3b6ff860bdf0.png)



***

### Test Flow Diagrammen


![Testflow1](https://user-images.githubusercontent.com/103375187/179360595-874016f0-bc61-4c74-b52f-c2dc43fde19f.png)


Als Team haben wir uns von vorne hinein entschieden, dass das Kampfsystem, dem von Final Fantasy und Pokémon ähnlich aussehen soll. So soll der Spieler aus 4 verschiedenen Aktionen auswählen können. 

> Attack: Das direkte Angreifen des Gegners, um ihm Schaden zuzufügen

> Item: Das Öffnen des Inventars, um Items zu nutzen, die Nemo heilen oder unterstützen.

> Escape: Die Flucht aus dem Kampf, wenn dieser zu schwierig ist.
 
Um das Kampfsystem aber unserem Spiel anzupassen, haben wir einen „Zauberspruch“ eingesetzt, wie es typisch in Final Fantasy ist.

> Time: Ermöglicht dem Spieler, 2 Aktionen innerhalb von 1 Runde auszuführen. Dabei darf der Spieler entscheiden, ob er 2-mal angreifen möchte, oder eine andere Aktion auszuwählen. Innerhalb einer Runde kann der Spieler jedoch nur 1-mal Time einsetzten. Jedes Mal, wenn Time eingesetzt wird, verliert Nemo eine Batterie. Sind alle Batterien verbraucht, kann der Spieler in diesem Kampf kein Time mehr einsetzten. Es gibt jedoch ein Item, welches dem Spieler ermöglicht, eine Batterie wieder aufzufüllen, um nochmal Time einzusetzen.

Pro Runde ist nur eine Aktion möglich.
Ausnahme: Time. Betätigt der Spieler Time, geltet dies nicht als Aktion und erst die Aktionen innerhalb von Time werden gezählt.  
 
Jeder Gegner hat einen gesetzten HP-Wert. Ist dieser auf 0, ist der Kampf vorbei. Erreicht der Gegner zuerst den Wert von 0 HP, hat der Spieler gewonnen und er kann den Dungeon/ Welt weiter erkunden.
Erreicht jedoch Nemo die 0 HP, erscheint Game Over und der Spieler kann entscheiden, ob er einen Neustart tätigen, oder das Spiel schließen möchte. 


***

![Testflow2](https://user-images.githubusercontent.com/103375187/178153196-4bb869e3-cc1e-4d39-97e7-ba2a769a3fb9.png)


Das zweite Level ist das einzige Level, in welchen man außerhalb eines Kampfes Schaden nehmen kann. Das liegt daran, dass die Spieler ein Schiff auf einem Meer steuern und wir dem Spieler eine weitere Herausforderung geben, in dem sie Steine ausweichen müssen.
 
Das Schiff hat, wie in Zelda, eine bestimmte HP-Anzeige, die aus 3 Balken besteht. Berührt das Schiff einen Felsen, verliert dieses 1 Balken. Berührt der Spieler insgesamt 3-mal einen Felsen, so ist Game Over und der Spieler muss es von vorne versuchen.
Überlebt das Schiff das Level, mit mind. 1 Balken, erreicht der Spieler das Ende des Levels und kann den Level-Boss bekämpfen. 


***

![Testflow3](https://user-images.githubusercontent.com/103375187/178702719-77a6b5f5-fd8e-4303-83c0-087bfc4c8c8c.png)


Um den Loot anwenden zu können gibt es zwei verschiedene Faktoren zu beachten. 

Zum einen, ob man sich innerhalb eines Kampfes und zum andern, ob man sich außerhalb eines Kampfes befindet. Der Einfachheit halber hat sich unser Team dazu entschieden die I-Taste für das Inventar außerhalb eines Kampfes zu besetzen, da sich die Spieler diese Taste hier eher merken können. Wenn das Inventar offen ist, hat der Spieler die Möglichkeit Items auszuwählen oder Armor anzuziehen bzw. diese auszutauschen. Bei Armor gibt es sowohl die Helm-Option, als auch die Rüstungs-Option. In dieser Kategorie hat der Spieler auch eine gewisse Auswahl an Waffen, die er je nach bereits gefunden Loot, anwenden kann. 

Außerhalb eines Kampfes ist es auch möglich seine Defence oder Health-Points, mit gewissen Items, aufzustocken. Innerhalb eines Kampfes kann das Inventar als eine Runden-Option gewählt werde, um sowohl seine Health als auch seine Defence wiederherzustellen. Hier ist die Besonderheit, dass nur innerhalb eines Kampfes die Chance besteht, wenn die Batterien leer sein sollten, die Ability aufzuladen, da nach jedem Kampf die Ability-Batterie automatisch aufgeladen wird, um bereit für den nächsten Gegner zu sein. 

***

![Testflow4](https://user-images.githubusercontent.com/103375187/178158611-3a7e999d-ec13-4e87-81b1-01dddabed1cc.png)


Unser Team hat sich insgesamt für einen typischen Ablauf beim Loot sammeln entschieden. Hier unterschieden wir zwischen Loot, der außerhalb eines Kampfes gefunden werden kann und von Loot, der von Gegnern fallen gelassen wird. Items, wie Heal-Potions, Defence-Potions und Ability-Potions können mehrfach in Schatztruhen gefunden werden. Genauso wie Rüstungsteile. Hierbei geht es vor allem darum Glück zu haben, wann und wo, welche Items gefunden werden. Die Gegner besitzen vor allem Artefakte, welche für die Story wichtig sind. Jedoch werden ab Level 2 von den Endgegnern Waffen fallen gelassen, die Nemo ausrüsten kann, um einen verstärkten Angriff zu haben.

***

![Testflow5](https://user-images.githubusercontent.com/103375187/178159667-4f9b5d53-4b5c-4a33-ba55-810a4351deb6.png)


Für die Steuerung des Charakters hat das Artist-Team unserer Gruppe die übliche WASD-Kombination gewählt, da diese die Standardeinstellung in den meistens Computerspielen ist. So müssen sich die Spieler nicht an eine extra Tastenkombination gewöhnen und können direkt spielen. 

Für neue Spieler auf dem PC wird die Steuerung ausführlich im Tutorial-Level erklärt. Um das Spiel zu pausieren und eine einfache Flucht aus diesem zu ermöglichen, wurde die Escape-Taste zum Verlassen des Spiels festgelegt. Das Team hat sich weiterhin darauf geeinigt, mit der Belegung der I-Taste, die am einfachsten für den Spieler zu merkende Taste zu belegen, um das Inventar zu öffnen. So muss der Spieler sich nicht immer eine extra Taste merken, sondern kann mit der einfachen Abkürzung, I für Inventar, jeder Zeit das Inventory öffnen und schließen. 

Das Interagieren mit Gegenständen, Truhen zum Looten sowie Gegnern hat das Team letztendlich auf die F-Taste gelegt, da der Player an dieser den einfachsten Zugang hat und in hektischen Situationen schnell seinen Loot aufsammeln und verschwinden, oder zum nächsten Gegner gehen kann.  

***

![Testflow6](https://user-images.githubusercontent.com/103375187/178160082-7c8d90d2-96e9-4527-99f3-f9c9fd3576c5.png)


Die Steuerung des Schiffs unterscheidet sich dabei nicht grundlegen von der des Spielers. So kann ein Wikinger-Schiff, da es von seinem Segel und dem Wind stetig weiter vorangetrieben wird, normalerweise nicht so einfach auf offener See anhalten. 

Das Design-Team hat sich daher dazu entschieden dieses Feature auch im Spiel einzubauen und das Schiff nicht anhalten zu lassen. So kann der Player das Schiff zwar mit der W-Taste beschleunigen und mit dem Drücken der S-Taste etwas abbremsen, falls ihm die Geschwindigkeit zu hoch sein sollte, allerdings kann das Schiff nicht gestoppt werden und setzt seine Fahrt über den Ozean stetig fort. Zusätzlich kann der Spieler mit dem Drücken der A-, sowie D-Taste das Schiff nach links und rechts lenken, um den Hindernissen im Level auszuweichen und zu verhindern, dass das Schiff sinkt.  

***


### Balancingansätze

Um zu entscheiden, was im Kampfsystem gerechnet werden soll, wurde gemeinsam mit den Programmierern eine Entscheidung getroffen. Dabei wurde vom Design-Team erklärt, dass der Hauptcharakter nicht levelt, sondern sich mit Rüstungen stärkt, indem er Rüstungen und Helme auswählt, welche seine Attack verbessern und ihn besser vor Angriffen schützen.

So kam es, dass sich dazu entschieden wurde, die Kampfrechenvorschrift Attack – Defence = Schaden, zu nehmen. Dadurch konnten mit Attack- und Defence-Werten experimentiert werden, ohne dass die Berechnungen allzu kompliziert werden.

Für die Level und Content Prüfung mussten anschließend die ersten Stats angegeben werden. So hat sich das Design-Team für das Testing und Balancing zuerst einmal diese Werte angeschaut. Besonders positiv dabei war, dass die Werte ziemlich gering ausgefallen sind, da man so nicht allzu viel und kompliziert rechnen musste. Allerdings musste aufgrund der Rechenvorschrift so geplant werden, dass der Wert der Attack bei jedem Charakter höher ist als der Defence-Wert. Deshalb wurden die Stats aller Gegner und die Stats des Hauptcharakters dementsprechend verändert. Ansonsten wurde mit den bereits existenten Werten experimentiert, um das bestmögliche Ergebnis zu erzielen. 

Um im Kampf zu entscheiden, wer zuerst angreifen darf, wurde vom Team ein 6-Seitiges Würfelsystem, wie bei herkömmlichen Brettspielen ins Kampfsystem implementiert. Der Charakter mit dem höchsten Wert darf anschließend in dieser Runde zuerst angreifen. Um die Chance zu erhöhen, dass bestimmte Charaktere zuerst angreifen, wurde noch ein Glückswert hinzugefügt, welcher immer auf den erzielten Würfelwert gerechnet wird.

***

### Auswirkungen auf die Mechanik

Das Balancing selbst hatte keine Auswirkungen auf die Mechanik, jedoch mussten verschiedene Kämpfe berechnet werden. Dabei wurden Kämpfe, in denen der Charakter ausschließlich nur angreift, nur eine Fähigkeit einsetzt oder nur einen Trank in einem Kampf einsetzten durfte, berechnet. So hat das Design-Team versucht möglichst alle Wege zu berechnen, die die Spieler am Schluss ausprobieren könnten.

Ebenso mussten Berechnungen gemacht werden, in denen Rüstung getragen wurde, oder nicht, da es sein könnte, dass die Spieler diese nicht tragen wollen, um den Schwierigkeitsgrad zu erhöhen. Da der Spieler jedoch nur mit Rüstung stärker wird, wurde im Team entschieden, dem Spieler immer die erste Rüstung des Levels so offensichtlich wie möglich zu geben. Somit kann der Spieler diese nicht übersehen, und hat am Schluss immer noch die Wahl, die Rüstung zu tragen oder nicht. Der Helm dient dabei nur als Zusatz. Dieser erhöht nur leicht die Werte und dient sozusagen als Bonus, um die Kämpfe etwas leichter zu gestalten. Jedoch ist der Helm nicht notwendig, um einen Kampf zu gewinnen.


***

### Kampfberechnung und Balancing Level 1 (Ägypten)


[Kampfsystem_Berechnung.pdf](https://github.com/infomediadesign/projektarbeit-ii-Team-2/files/9159013/Kampfsystem_Berechnung.pdf)

***


***

### Test 1 Prototyp

Am Freitag, den 08.07.2022, hat das Artist-Team des Spiels Custodia einen ersten Gametest durchgeführt. Dazu wurde eine Gruppe aus 4 Teilnehmer, nach einer kurzen Begrüßung, vor den angefertigten Prototypen gesetzt und sollte erstmals die bis dahin entstandene Welt erkunden. Die Tester hatten dafür 10 Minuten Zeit. Das Team stand während dieser Zeit beratend zur Seite und hat bei technischen Problemen ausgeholfen. Abschließend, nach den 10 Minuten Spielzeit, bekamen die Tester einen schriftlichen Fragebogen, welchen sie gemeinsam mit einem Teammitglied beantworteten. Die Fragen waren dabei Spielspezifisch und sollten einen kritischen Blick auf das bis dahin entstandene Spiel werfen. Zum Abschluss wurden die Fragebögen eingesammelt und zur Auswertung mitgenommen.  
* Die Fragebögen und Ergebnisse sehen sie hier


[Fragebogen_u_Ergebnisse_08_07_22.pdf](https://github.com/infomediadesign/projektarbeit-ii-Team-2/files/9159180/Fragebogen_u_Ergebnisse_08_07_22.pdf)


***

### Spielwelt - Ordnung


**Überprüfen, ob die Spielwelt, die angegebenen oder implizierten Bedürfnissen erfüllt (Level 1- 5)**


In der Woche, in denen wir den Testplan geschrieben haben, dachten wir noch, dass wir alle Level schaffen würden, jedoch wurde dies dann geändert, weshalb nur noch Level 1 und 2 getestet werden müssen.

Am Freitag den 08.07.2022, haben wir einen Grafiktest mit vier Testern durchgeführt, dabei haben sie nicht nur die Grafik getestet, sondern haben uns ebenso Feedback gegeben, ob das Level stimmig ist.
Das Feedback über, wie das Level im Allgemeinen aufgebaut ist, war sehr positiv. Was jedoch die größten Probleme gab, waren die Kollision-Boxen von Objekten, die im Weg standen. Diese haben oft den flüssigen Lauf durch das Level gestört, weshalb wir entweder die Kollision-Boxen besser platzieren müssen oder die Objekte anders geschoben werden sollten, damit diese nicht allzu sehr im Weg stehen. 

_Aus Zeitmangel konnten wir noch nicht Level 2 testen, ob die Platzierungen der Objekte passen. Dies wird in den Sommerferien und danach noch intensiv getestet, da es hier wichtig ist, dass man Objekten bzw. Felsen gut ausweichen kann, da diese Schaden geben. Ebenso müssen wir währenddessen testen, ob Fässer im Wasser, die als Schatztruhen dienen, gut mit dem Schiff erreichbar sind, ohne dass das Risiko zu groß ist, während des Aufsammelns, gegen Felsen zu stoßen._

***

### Side-Note

UI Testing Woche 3
Durch Zeitmangel konnten wir keinen UI Test machen und mussten ihn so auf Woche 4 verschieben.



***

## 11.07.2022 - 17.07.2022 (Woche 4)

### Spielmechaniken - Funktion

**Laufen:**

Testen der Lauf-Animation:
* Normales Laufen sind 4 Frames, weil wir 4 Bilder für die Lauf-Animation erstellt haben
* * 4 Bilder pro Sekunde

Wir verändern das Abspielen der Frames um die Animation des Laufens zu testen:
* Stellen wir das Abspielen auf 1 Sekunde, wird 1 Bild pro Sekunde abgespielt, was für das menschliche Auge zu langsam ist und daher als humpeln oder "abgehaktes" Laufen wahrgenommen wird. Deshalb eignet sich diese Einstellung nicht als Laufanimation.

* Wenn die FPS-Zahl auf 6 Frames gestellt wird wirkt der Charakter als ob er sehr zügig durch die Welt laufen würde. Diese Einstellung ist bereits ein wenig zu schnell und wirkt wie ein unnatürlicher Laufstil. Sie eignet sich daher nicht als Grundeinstellung für die Laufanimation.

* Auf 8 Frames pro Sekunde sieht der Charakter aus als ob er durch die Welt sprinten würde. Ähnlich wie in einem Cartoon. Diese Einstellung würde sich als extra Speed, beispielweise beim drücken der Shift-Taste eignen und könnte ein extra Feature im Spiel darstellen. Als Grundeinstellung zum laufen eignet sie sich allerdings nicht, da sie deutlich zu schnell ist.



**Rennen:**

Testen der Renn-Animation:
* Normales Rennen sind 6 Frames um eine schnellere Lauf-Animation abzuspielen.
* Siehe Testen Laufen
* Das Team hat sich auf 6 Frames als Renn-Animation geeinigt, da diese als perfekte Kombination aus nicht zu schnell und nicht zu langsam Laufen enthält.


**Agiert (Mit einer Hitbox / oder Gegner):**
* Sowohl der Spieler, als auch der Gegner besitzen eine Hitbox. Kollidiert Nemo mit der Hitbox des Gegners, so wird er automatisch in den "Battlescreen" transferiert und der Kampf beginnt.



**Kollision:**
* Mit Wänden und Objekten in den Räumen kann der Charakter auch kollidieren. Um zu verhindern, dass Nemo auf oder in diese Objekte gehen kann, hat das Programmierer-Team dafür gesorgt, dass Nemo nur im unteren Teil mit den Säulen kollidieren kann und hinter diesen entlang laufen kann, um unnötige Bugs und Glitches zu verhindern.



**Battlescreen:**
* Im aktuellen Battlescreen sind verschiedenste Stats bereits testbar. Dabei kann der Spieler bereits eine Vorschau des eigentlichen Screens sehen und verschiedene Stats austauschen und probieren. Zur Fertigstellung fehlt dem Screen noch das eigentliche Design, welches vom Design-Team geplant und entworfen wurde.



**Idle-Animation:**
* Die Idle-Animation besteht aus 4 Frames. Das Team hat sich auf diese Zahl geeinigt, damit der natürliche Touch des "Mütze richten" beibehalten wird. Insgesamt stellt die Animation allerdings nur ein extra Feature dar, das der Spieler entdecken kann.




**Kollision mit Gegner**


https://user-images.githubusercontent.com/103375187/180216793-6e53ee8b-21e7-45ff-86f4-35923462b86d.mp4



**Kollision mit Objekt + Laufmechanik**


https://user-images.githubusercontent.com/103375187/180217073-252f3362-d671-42d9-a5c6-4d17f1d6e7de.mp4



***

### UI Test 1.0

_Der UI Test, welcher in Woche 3 auf Papier stattfinden sollte, haben wir in Woche 4 Online gemacht, um so effektiveres Feedback zu bekommen, mit mehreren Testern im gleichen Zeitraum._


[UI_Test1_Testergebnis.pdf](https://github.com/infomediadesign/projektarbeit-ii-Team-2/files/9159259/UI_Test1_Testergebnis.pdf)

***

### Kampfberechnung und Balancing Level 2 (Wikinger)


[Kampfsystem_Berechnung_2.pdf](https://github.com/infomediadesign/projektarbeit-ii-Team-2/files/9159263/Kampfsystem_Berechnung_2.pdf)


***


### Side-Note

**Playtesting mit Studenten Woche 4**


Es hat kein weiteres Playtesting mehr stattgefunden, da wir noch an den Verbesserungen zum Playtesting 1 saßen. Wir wollten erst alle Kritikpunkte, die an uns weitergegeben wurde verbessern, bevor ein zweites Testing stattfindet. 

Währenddessen saßen wir an der verbesserten Grafik und fügten alle Tiles, welche für Level 1 notwendig waren in einen Atlas, um in Tiled die finale Map zu bauen. Somit wird der nächste Test nicht mehr in Game Maker stattfinden, sondern in Raylib. Somit können wir testen, ob die Grafik in Raylib funktioniert und gleichzeitig auch die Mechaniken kontrollieren.



***

## 18.07.2022 - 22/24.07.2022 (Woche 5)



### Kampfsystem-Test

Der erste Test für das Kampfsystem konnte schon erstellt werden. Unsere Programmierer schafften es in einem simplen Layout, die ersten Funktionen darzustellen. Das Design wird nun nach und nach implementiert und die einzelnen Mechaniken zugewiesen. 


_**Im Video sieht man verschiedene Stats. HP (Health Points), STR = Stärke/Attack und DEF = Defence sind unsere Standart-Stats. Speed ist das Würfelsystem, das festlegt wer zuerst angreifen darf. Hier wurden mit Stats von Nemo und einen unserer Gegner gearbeitet.**_



https://user-images.githubusercontent.com/103375187/180217311-85af7c1c-abd9-4dbd-afba-95ad512afba2.mp4



***

### Software-Test

Die Programmierer konnten schon viele Funktionen in das Spiel implementieren. So kann Nemo schon einwandfrei Laufen und Sprinten. Kollisionen mit Objekten und Gegnern wurden auch schon eingebaut, somit kann bspw. der Battlescreen getriggert werden. 

Kampfmechaniken sind auch so weit eingefügt, dass man theoretisch ein simples und funktionsfähiges Kampfsystem besitzt, jedoch ist das Design noch nicht implementiert worden, woran die Programmierer gerade arbeiten.

Außerdem wird die erste Map gerade von den Programmierern eingesetzt, damit die ersten Tests in Raylib stattfinden können. 
Uns ist im Moment wichtig, dass am Battlescreen gearbeitet wird, da dieser einer der wichtigsten Punkte in unserem Game ist. Weshalb das unbedingt verbessert werden muss. 

Dazu kommt die Funktionalität des ersten Levels. Wir sind uns bewusst, dass früher oder später Buggs auftreten werden, jedoch können wir diese nur feststellen, wenn das Minimum von unserem Level steht. Die Programmierer haben zurzeit alles für das erste Level, weswegen wir als Designer-Team gerade zukünftige Tests planen um die Software zu verbessern. 


***

### UI Test 2.0

[UI_Test2_Testergebnis.pdf](https://github.com/infomediadesign/projektarbeit-ii-Team-2/files/9161242/UI_Test2_Testergebnis.pdf)



***

## Sommerferien

> Da wir nun das komplette Level 1 in Tiled haben und die Programmierer daran arbeiten, wollen wir in den Sommerferien schauen, was in Raylib alles funktioniert und was noch Probleme gibt.

> Außerdem wollen wir Sounds erstellen und versuchen, diese ebenfalls in Raylib zu implementieren.
> Je nachdem wie weit die Programmierer mit dem Level in Raylib kommen, wollen wir Playtestings durchführen. Im besten Fall in Raylib und ansonsten noch in Game Maker. Da in den Ferien die meisten zu Hause sind, können wir so an Eltern und Freunden testen, die das Spiel nicht kennen, um so noch besseres Feedback zu bekommen. 

> Wenn die Zeit ausreicht, wollen wir noch das UI, welches wir getestet haben, ins Spiel einbauen, um zu schauen, ob das UI nicht nur in der Theorie, sondern auch in der Praxis funktioniert. Wenn wir dies nicht in den Ferien schaffen, wollen wir das in der ersten Woche nach den Ferien nachholen. 
> Nach den Ferien wollen wir uns vor allem nur noch ums Bug Fixing kümmern und Playtestings durchführen, um so die letzten Fehler zu verbessern.
