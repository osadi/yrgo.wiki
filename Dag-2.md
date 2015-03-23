## Migrations och Modeller

Vi antar här att vi har en databas igång och att Laravel är konfigurerad att använda sig av den. Se [[Starta ett nytt projekt|Starta-ett-nytt-projekt]] för information om hur man gör det.


**Model**

Vi kan enkelt skapa en modell med kommandot:
```
php artisan make:model XXX
```
Där XXX är namnet på vår modell i singular. Detta kommer att skapa upp två filer åt oss.

1. `app\XXX.php`
1. 'database\migrations\Y_m_d_xxxxx_create_XXXs_table.php

Den första är vår modell, den andra är en _migration_.

**Migrations**

Vad är en migration? Det är en klass som talar om hur databasschemat ser ut i vår applikation. Den kan skapa, redigera och radera tabeller och kolumner.

Genom att använda oss av migrations så får vi spårning på förändringarna som sker i databasschemat, och det är lätt för andra utvecklare att genomföra exakt samma ändring.

Vi får även ett enkelt sätt att backa om det t.ex skulle visa sig att en ändring vi gjort introducerat fel.

> Man kan se migrations som ett sätt att versionshantera sin databas.

Vi kan antingen få en migrations-fil genom att den skapas automatiskt åt oss när vi skapar en modell, eller genom att själva skapa den med ex:
```
php artisan make:migration create_XXXs_table --create="XXXs"
```
eller
```
php artisan make:migration alter_zzz_on_XXXs --table="XXXs"
```
Det är god standard att försöka beskriva vad som händer i filnamnet.


**Note:** Modellnamnet är i singular och tabellnamnet i plural.

Om vi öppnat och tittar i vår migration så finns där två metoder, en _up()_, och en _down()_.
I up() så berättar vi vad som ska hända när vi kör _migrate_. Vi behöver oftast lägga till lite data här, och det gör man genom att säga ex:
```php
$table->string('new_string')->unique();
```
Vi ser även vilken tabell vi redigerar i raden under _up()_. Ex med 'users':
```
Schema::table('users', function(Blueprint $table)
```

För att se vilka fält vi kan få hjälp med att skapa/ändra så se referensen här: [Schema: Adding Columns](http://laravel.com/docs/5.0/schema#adding-columns)


Det räcker dock inte att det ligger en fil i migrations, utan vi måste även applicera den på vår databas. Det gör vi genom att igen använda oss av kommandot _artisan_:
```
php artisan migrate
```

Det som händer när vi kör detta kommandot är att artisan skapar upp tabellen _migrations_, om den inte redan finns. Sen kommer den att kolla i mappen _database\migrations_ efter filer som inte redan är migrerade. Den vet vilka filer som är migrerade genom att kolla efter filnamnet i tabellen _migrations_.

Den tabellen kan t.ex se ut liknande detta:
```
2014_10_12_000000_create_users_table	        1
2014_10_12_100000_create_password_resets_table	1
```

Är den inte redan körd, så kommer metoden _up()_ att köras och där har vi beskrivit vad som ska hända. Antingen om vi ändrar ett kolumn-namn, ändrar en datatyp, lägger till en kolumn, eller vad det nu kan vara för förändring vi behöver göra.

Vill man backa förändringen så kan man köra:
```
php artisan migrate:rollback
```
Då kommer _down()_ att köras på de migrations som ligger i senaste batchen. Batchen är en räknare i tabellen _migrations_ som ökas med ett varje gång man kört _:migrate_.

_down()_ bör alltså göra precis tvärtom mot vad _up()_ gjorde.

Ett exempel på en migration för att skapa upp en tabell som ska spara användare:
```php
	/**
	 * Run the migrations.
	 *
	 * @return void
	 */
	public function up()
	{
		Schema::create('users', function(Blueprint $table)
		{
			$table->increments('id');
			$table->string('name');
			$table->string('email')->unique();
			$table->string('password', 60);
			$table->rememberToken();
			$table->timestamps();
		});
	}

	/**
	 * Reverse the migrations.
	 *
	 * @return void
	 */
	public function down()
	{
		Schema::drop('users');
	}
```

**Att använda en modell**

