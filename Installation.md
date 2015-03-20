Installationsanvisningar för vår utvecklingsmiljö.

## Composer
Det första vi behöver är _Composer_. Composer är en _Dependency Manager_, en beroendehanterare, eller en pakethanterare.
Vi kan alltså använda oss av Composer för att säga att vår applikation är beroende av paket X, paket Y och paket Z. Man kan även säga vilken version av dessa paket som vi vill ha.

Tillexempel, paket X version 1.2.*.  
Composer kommer att installera den senaste versionen av paket X, som är inom version 1.2, så vi skulle kunna få 1.2.3 eller 1.2.14. Allt detta följer en standard som kallas för [semver](http://semver.org/).

curl, som används i anvisningarna för Composer följer med som standard i de flesta OS. OS X, Linux mm. Det är ett användbart verktyg för mycket mer än installation av Composer, så saknar man det, eller bara vill läsa mer kan man läsa vidare här [http://curl.haxx.se/](http://curl.haxx.se/)
Vill du testa om du har curl så starta en terminal och skriv:

`curl`

är det installerat bör du få något som liknar detta

```
curl
curl: try 'curl --help' or 'curl --manual' for more information
```


Composer självt är skrivet i php och packat till en fil som heter .phar, som står för **ph**p **ar**chive. 

**Installation av Composer**

Detaljerade anvisningar finns här: [Get Composer](https://getcomposer.org/download/)  
För Windows så räcker det att köra installern: 
[Composer-Setup.exe](https://getcomposer.org/Composer-Setup.exe)


_OSX och Linux kan läsa igenom det här stycket._

När du har kört curl, eller php så är det enda som egentligen händer att du har laddat hem en fil till den mappen som du står i med din terminal. Har du precis startat en så är oddsen rätt stora att du är i din hemkatalog.

```
curl -sS https://getcomposer.org/installer | php
#!/usr/bin/env php
All settings correct for using Composer
Downloading...

Composer successfully installed to: /Users/XXXX/composer.phar
Use it: php composer.phar
```

Du bör nu ha composer 'installerat' på din maskin. Men för att vi ska kunna komma åt det från alla mappar så behöver vi lägga det någonstans där vårt OS letar efter filer som går att exekvera.

`mv composer.phar /usr/local/bin/composer`

Detta flyttar filen _composer.phar_ till mappen _/usr/local/bin_ och ger den filnamnet _composer_.
Får du ett fel här så testa att lägga till `sudo` före:

`sudo mv composer.phar /usr/local/bin/composer`

## Homestead
Homestead är både en image för en virtuell server och ett verktyg för att hantera denna image.
Vi kommer att behöva båda installerade.

Eftersom vi precis här ovan installerade composer, och vi kommer att använda composer för att installera homestead (programmet), så kan vi göra det nu.

`composer global require "laravel/homestead=~2.0"`

Detta kommer att installera homestead med en version av 2.0 eller högre, men inte så högt som version 3, in en mapp i din hemmamapp.

om du gör:
`ls ~/.composer/vendor/laravel/` så bör du kunna se en mapp som heter 'homestead' i listan.

Vi behöver sen tala om för operativsystemet att vi har filer som det ska känna till i den mappen. Det gör vi genom att redigera en fil som heter _.bash_profile_

`$ nano ~/.bash_profile`
I fönstret vi får upp skriver vi:
`export PATH=$PATH:$HOME/.composer/vendor/bin`

Vi kan nu testa genom att skriva `homestead`. Vi bör där få en lista över kommandon som vi kan använda oss av.