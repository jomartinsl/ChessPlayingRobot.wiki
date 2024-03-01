#### UR_RTDE
For å stoppe roboten i en bevegelse kan man bruke servoStop() eller speedStop() for speed. Link til kilde: https://sdurobotics.gitlab.io/ur_rtde/faq/faq.html
<br>
<br>
## 1.
For å laste ned ur_rtde og er på linux datamaskin/ubuntu, last ned disse:
- sudo add-apt-repository ppa:sdurobotics/ur-rtde
- sudo apt-get update
- sudo apt install librtde librtde-dev
<br>

## 2.
Gjennomfør alle stegene på denne nettsiden: https://sdurobotics.gitlab.io/ur_rtde/guides/guides.html
<br>
<br>
<br>
Fikk likevell opp denne feilmeldingen fra terminal når jeg prøver å kjøre et enkelt program:
![feilmelding_terminal_ubuntu](https://github.com/jomartinsl/ChessPlayingRobot/assets/131768274/2ac3c99e-c1ab-47a2-91bb-29ab53bb8691)
<br>

Har connection med roboten også. Pinget 172.31.1.144, som er roboten sin IP-adresse
![image](https://github.com/jomartinsl/ChessPlayingRobot/assets/131768274/abe8c476-c71d-4a7c-95f9-80409353965e)
<br>
Fikk connection og tilgang til å styre roboten. Eneste problemet er at etter jeg har kjørt en kode, ser det ut som den ikke har lyst å kjøre flere koder etter hverandre. Kan være det er fordi den ikke får avsluttet det forrige programmet eller at den rett og slett har mistet connection.
<br>

## 3.

Bruker disse innstillingene på nettverket på den virtuelle datamaskinen jeg bruker for å snakke med roboten:
<br>
![image](https://github.com/jomartinsl/ChessPlayingRobot/assets/131768274/9e35110a-3ac4-42e6-b7df-e9ccb277a5df)
<br>
<br>
<br>

### Problem
Roboten vil ikke bevege seg når jeg gir den et program den skal kjøre. Selv om jeg har pinget den og recived connection står den bare å loader slik som dette: 
<br>
![image](https://github.com/jomartinsl/ChessPlayingRobot/assets/131768274/68f0632f-5bc1-445e-9c8e-16dd4676b5a2)
<br>

### Løsning
Jeg måtte skru VM-Ware av og på igjen. Det er mulig det er garbage som hadde samlet seg opp i systemet. Den fungerer som det skal nå. 
<br>

## 4.
Det virker som om datamaskinen/ubuntu'en bruker veldig lang tid på å koble seg til UR5e roboten. Dette er litt uforståelig.
<br>
Hvertfall har jeg fått roboten til å bevege seg med den ene testfilen som heter forcemode.py. Da beveger den seg bare veldig sakte rett ned og opp. Hvis den treffer på noe vil den automatisk gi etter og stoppe bevegelsen og heller følge den nye krafter den kommer borti.

## 5. 
### Lager forskjellige punkter som er trygge å bevege robotarmen til:
![image](https://github.com/jomartinsl/ChessPlayingRobot/assets/131768274/40f453b1-377f-49f2-b7e8-9fa49fcb1a55)
<br>
Siden denne ganger har jeg tenkt til å lage ett referansepunkt, slik at jeg kan bygge opp alt av forskjellige robot-posisjoner utfra dette punktet.
<br>
<br>
## 6.
<br>
Mistet forbindelse med ur5 roboten. Etter mye feilsøking endte jeg opp med å endre på VM settingsene. "Edit virtual machine settings" -> "Network Adapter" -> "Configure Adapters" -> Dermed huke vekk alle 'checkboxes' utenom "Killer 3100G 2.5 Gigabit Ethernet Controller" skal være på. Så fungerte det.
<br>
<br>
Bruker python-scriptet yygetSafeMove.py for å finne alle de riktige posisjonene. Her ikke kommet så langt at jeg har fått kontroll på posisjonene enda. Har en god plan på hvordan jeg skal organisere sjakkbrettet med transformasjons matriser. Slik at jeg uansett med hjelp av en lengde vil finne ut hvor brettet er selv om den har rotert seg. Jeg håper jeg bare trenger to punkter, dermed vil jeg ha et python-script som drar en linje mellom de to punktene og dermed kan opprette en 8x8 grid utfra det. Det er fordi brettet er kvadratisk med like lange sider. 
<br>
<br>
## 7. 
<br>
### Kalibrert brettet. 
<br>
Slettet mye kode. Ryddet opp i det meste av kode jeg har skrevet om sommeren. Ikke koblet til med USB enda. Trenger å optimalisere litt mer kode først. Har opprettet ett punkt hvor alt av bevegelser skal foregå rundt, slik at det aldri trenger å bli et problem med krasjing i andre objekter og at robotarmen krasjer nedi bordet. Opprettet en ny klasse som heter SafeVariableClass. Denne klassen inneholder ett punkt som man lagrer når man har fjernet bordet og ikke har plassert det tilbake hvor det stod i utgangspunktet. Dette er det eneste gitte punktet man trenger ¨tilføre denne klassen, resten ordner seg selv. Så koden begynner å bli veldig sikker. 
<br>

![image](https://github.com/jomartinsl/ChessPlayingRobot/assets/131768274/e1ff0153-8c49-4ca8-9ceb-6463d09d1c91)

<br>
<br>
## Neste gang:
<br>
- Rydde opp i mere kode i klassen MainforChessengine. Det samme gjelder chessMoveClass, som tidligere het "testChess". 
<br>
Fikse ordentlige navn på klasser, som gir mening, fjern det som er "test" om det er ferdig. 
<br>
Få forbindelse mellom datamaskin og digitalt brett. Få skikk på chessMoveClass, optimaliser denne!
<br>
Slå sammen metoder, ikke ha unødvendig mange definisjoner på ting.
<br>

### 8 01.03.2024
<br>
Her er linken til hvor man laster ned rabbitQueen, som skal skape forbindelse mellom brettet og datamaskinen.
<br>
https://digitalgametechnology.com/faq/home-use-e-boards/can-i-use-the-dgt-e-board-with-windows

<br>
Nå kan man spille sjakk med roboten igjen. Gripperen vil jo ikke gripe alle brikkene så man må flytte dem med handen av og til.
<br>
Laget en ny mappe som heter CPR_working_files hvor alle de fungerende nye filene ligger. Er begynt på en occupantsy grid som skal fortelle om posisjonen er opptatt eller ledig. Slik at roboten kan fjerne brikker som står der før han plasserer ned sin egen. 
<br> Funksjonen heter "visual_board_to_binary_grid(visual_board):". Den tar inn brettet som innput og spytter ut en grid med enere og nullere.
Denne må da fungere proposjonalt med resten av programmet som vil bli neste gangs oppgave. 
