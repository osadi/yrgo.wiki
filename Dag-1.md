## MVC

**Vad är MVC?**
> The central idea behind MVC is code reusability and separation of concerns.

_MVC_ är en förkortning på _Model View Controller_ och är ett _Architectural Pattern_. Var är då ett Architectural Pattern? Det är en definition på ett sätt att lösa ett vanligt återkommande problem. MVC är alltså ett sätt att beskriva hur man på ett sätt löser problemet med att implementera ett GUI.

Om man följer MVC under utvecklingen av sin applikation så får man en applikation med delar i den som har väldefinierade roller. Varje del är ansvarig för en sak, och blir samtidigt en mindre enhet som är lättare att underhålla och överblicka. Vi får även delar som går att återanvända. Och det är något som vi vill eftersträva i varje applikation. DRY, eller Don't Repeat Yourself, gör att vi bara ett ställe att underhålla samma funktionalitet på. Vi behöver inte heller lägga tid på att skriva samma kodstycke igen.

Allt detta gör så att det blir lätt att byta ut eller förändra utvalda delar i systemet, utan att behöva skriva om logik för andra delar.

Vi får även en applikation som är lättare att testa, eftersom man kan testa varje enhet för sig.

### Ett exempel

Vi tänker oss ett scenario där vi har en entitet, en student.

Längst ner i vår applikation har vi ett datalager. Där vi sparar den faktiska datan, en rad per student. Detta kan vara i formen av SQL, JSON, XML etc. Det spelar i detta fallet ingen roll vilken teknik som står för lagringen.

**Model**  
På detta har vi en _Model_. Vår modell representerar datan i objektsform och kan hämta ut det vi behöver från vår datalagring. Vår modell representerar en student, så vi kallar den för **Student**.
Modellen vet ingenting om resten av vår applikation, utan bara hur man hämtar och sparar data.

**Controller**  
Nästa del är vår _Controller_. Den vet ingenting om hur datan är sparad eller hur vår vy ser ut. Den har bara ett ansvarsområde, och det är att flytta information. Data från vår modell till vår vy, och händelser från vår vy till vår modell.

**View**  
Det är detta som användaren ser. Det grafiska gränssnittet där datan från vår modell presenteras. Det är även här som användaren kan initiera händelser som ska vidare till vår modell.
Ex. lägga till, uppdatera, radera en student. Alla dessa händelser skickas till vår _Controller_, som i sin tur säger till vår _Model_ vad som behöver förändras. *Hur* det faktiskt sker är upp till modellen.

För att illustrera detta kan vi tänka oss att vi i vår applikation har en vy som visar en lista med studenter. Det är ursprungskravet från beställaren. Men, det tillkommer sen ett önskemål om att man ska kunna få en vy, där alla studenternas bilder visas istället.

Förutsatt att den datan finns lagrad och vår modell känner till den, så kan vi, utan att upprepa någon kod, enkelt lägga till en ny vy. Vi skapar vår vy, och berättar för vår kontroller att på '/bilder' så ska den hämta studenterna och skicka deras bilder till vår nya vy.

![MVC](http://s1.postimg.org/d1kru2xqn/mvc.png)

![CC - MVC model](http://1.bp.blogspot.com/-GMvBz2taYH8/UL4v-8e51HI/AAAAAAAAAFk/RnpdpsNOhjY/s1600/mvc_role_diagram.png)

**Ordlista**

* MVC - Model View Controller
* GUI - Graphical User Interface
* DRY - Don't Repeat Yourself