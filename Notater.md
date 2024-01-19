#### UR_RTDE
For å stoppe roboten i en bevegelse kan man bruke servoStop() eller speedStop() for speed. Link til kilde: https://sdurobotics.gitlab.io/ur_rtde/faq/faq.html
<br>
<br>
<br>
For å laste ned ur_rtde og er på linux datamaskin/ubuntu, last ned disse:
- sudo add-apt-repository ppa:sdurobotics/ur-rtde
- sudo apt-get update
- sudo apt install librtde librtde-dev

<br>
Gjennomførte alle steg på denne nettsiden: https://sdurobotics.gitlab.io/ur_rtde/guides/guides.html
<br>
<br>
Får likevell opp disse feilmeldingene fra terminal når jeg prøver å kjøre et enkelt program:

![feilmelding_terminal_ubuntu](https://github.com/jomartinsl/ChessPlayingRobot/assets/131768274/2ac3c99e-c1ab-47a2-91bb-29ab53bb8691)
<br>
<br>
<br>
Har connection med roboten også. Pinget 172.31.1.144
<br>
![image](https://github.com/jomartinsl/ChessPlayingRobot/assets/131768274/abe8c476-c71d-4a7c-95f9-80409353965e)
<br>
<br>
<br>
<br>
Fikk connection og tilgang til å styre roboten. Eneste problemet er at etter jeg har kjørt en kode, ser det ut som den ikke har lyst å kjøre flere koder etter hverandre. Kan være det er fordi den ikke får avsluttet det forrige programmet eller at den rett og slett har mistet connection.



