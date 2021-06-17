### _Where it al started..._
Ik ben ingedeeld bij het Gyro project samen met Stan Bankras en Oussama Fahchouch.  
Ik heb me even verdiept in de debriefing van de opdracht en hier en daar al wat opgezocht over de gyroscoop op het internet.

We begonnen deze week met een meeting met Bram Sterke, hij is de contact persoon van onze opdrachtgever(TU Delft). We hebben het tijdens deze meeting gehad over wat het device precies inhoudt, wat onze taak en opdracht precies is en een afspraak gemaakt voor de dag erna om op locatie af te spreken samen met de eindgebruikers(therapeuten).

Na de meeting met Bram zijn we meteen aan de slag gegaan zodat we de dag erna al meteen wat kunnen laten zien aan de therapeuten. Bram heeft ons uitgelegd wat de bedoeling is van het apparaat en de interface die wij gaan maken.

### Korte omschrijving van de opdracht
Het gaat om een rugtas die patienten met mobiliteits problemen kan helpen tijdens een training met de therapeut. De therapeut moet deze rugtas kunnen bedienen via een interface.

<img src="https://user-images.githubusercontent.com/58043913/122456006-52c70a80-cfad-11eb-87db-6f2f3ef5d9d6.png" width="200">
<img src="https://user-images.githubusercontent.com/58043913/122456048-5eb2cc80-cfad-11eb-8cc9-9a6cc0ebe243.png" width="200">

### Eerste schetsen
Deze eerste dag zijn we met ruwe uitwerkingen gekomen om te laten zien aan de therapeuten, deze 2 zijn van mij:

<img src="https://user-images.githubusercontent.com/58043913/122456370-c406bd80-cfad-11eb-80e9-a78817aac099.jpg" width="400">
<img src="https://user-images.githubusercontent.com/58043913/122456373-c49f5400-cfad-11eb-9b98-7e1b161d9256.jpg" width="400">

Je ziet hier een live beeld van de patient en 2 verschillende control opties. De eerste is een slider waar je de patient naar links en/of naar rechts kan draaien. De tweede is een joystick control waar je in principe elke kant kan opgaan om de patient een kant op te sturen.

### Eerste ontmoeting met eindgebruikers
We hadden afgesproken met Bram bij de TU Delft, in Delft(of course...).  

Deze ontmoeting was erg fijn om extra duidelijkheid te krijgen over wat wij gaan maken en voor wie.  
We hebben de schetsen doorlopen en besproken wat de therapeuten nog zouden willen zien.

De feedback over mijn uitwerkingen/schermen:  
**Slider**  
* Het is onduidelijk wat je precies uitvoert, wat ga je doen bij de patient zodra je de slider aanraakt?
* Je kan nu alleen naar links en rechts, wat als je naar voor of naar achter wilt?

**Joystick**  
De joystick ging al een betere kant op, die wilden ze wel graag verder uitgewerkt zien.

### Meeting met Joost
We hebben een korte meeting gehad met Joost over onze ervaringen tot nu toe. Hier kwam uit dat ookal er nog veel onzekerheid is over het concept we gewoon aan de slag moeten gaan met het bouwen en coderen en zelf de leiding mogen nemen in dit project.

### Meeting met industriële ontwerper
Bram gaf ons als advies om met Rebekah te bellen. Rebekah is een studente van de opleiding industriëel ontwerpen, zij heeft een interface moeten maken voor een schoolproject. Ze heeft haar interface aan ons laten zien, alleen we hebben er niet erg veel aan gehad. Het niveau was, eerlijk gezegd, wat aan de lage kant. Dat is best logisch, want zij heeft zelf geen ervaring en/of kennis van het ontwerpen van gebruiksvriendelijke interfaces. En wij(CMD'ers) zijn hier natuurlijk al een paar stappen verder in. Maar het was wel goed om haar even gesproken te hebben en iets meer van hun wereld te zien en mee te maken.

### Beginnen met de app
We zijn begonnen aan het ontwerpen van de schermen en het maken van de app. Bram had ons op locatie een bestaande interface van een apparaat laten zien. Ik heb daar een beetje de basis van overgenomen en in figma begonnen met ontwerpen te maken voor het home scherm en de control scherm.

**Home scherm**

<img src="https://user-images.githubusercontent.com/58043913/122458823-85becd80-cfb0-11eb-98d0-0b87ac623bc0.jpg" width="200">
<img src="https://user-images.githubusercontent.com/58043913/122458827-86576400-cfb0-11eb-9f7e-5faf21bf9a7f.jpg" width="400">

**Controls**  

<img src="https://user-images.githubusercontent.com/58043913/122459056-c28ac480-cfb0-11eb-9cc7-f01588c977d6.jpg" width="400">
<img src="https://user-images.githubusercontent.com/58043913/122459057-c3235b00-cfb0-11eb-8663-ca708226ee65.jpg" width="400">
<img src="https://user-images.githubusercontent.com/58043913/122459058-c3235b00-cfb0-11eb-86da-c806e54e355b.jpg" width="400">  

<img src="https://user-images.githubusercontent.com/58043913/122459059-c3bbf180-cfb0-11eb-9095-3283cbb2debb.jpg" width="200">
<img src="https://user-images.githubusercontent.com/58043913/122459060-c3bbf180-cfb0-11eb-813d-01f5abaf9091.jpg" width="200">

### Coderen
We hebben ervoor gekozen om de app met Vue.js te maken. Om structuur te houden in onze werkwijze hebben we ervoor gekozen om issues te gebruiken en github Projects.  
Ik heb nog nooit gewerkt met Vue.js dus het is voor mij een goede uitdaging en leerspeurt. Ik heb 2 hele goede coaches die mij de fijne kneepjes kunnen leren van dit framework.  
Eerst heeft Stan mij de basics van Vue uitgelegd en hoe je componenten opzet in Vue.

Ik ben begonnen met het maken van de homepage.  
Daarna ben ik begonnen aan de force slider, [sidebar met live model(Oussama heeft met model gemaakt)](https://github.com/ofahchouch-gh/gyro-project/blob/v1/www/src/components/organisms/LiveSidebar.vue) & aan de push button, deze zijn [hier](https://gyro-project-v1.herokuapp.com/#/) te vinden.

Tot nu toe was het even wennen om dit in Vue te maken, maar het heeft wel wat en het ging best makkelijk.