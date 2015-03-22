Vi behöver ha någon form av input för att lägga till innehåll till vår databas. Det gör vi med hjälp av formulär.

**Steg 1 - Lägg till nya routes**
```php
get('movies/create', 'MoviesController@create');
post('movies', 'MoviesController@store');
```

**Steg 2 - Lägg till paket för hjälp med formulärhantering**
```bash
composer require illuminate/html
```

Redigera _app.php_ och lägg till under _providers_:
```php
        'Illuminate\Html\HtmlServiceProvider',
```
och under _alias_:
```php
        'Form'      => 'Illuminate\Html\FormFacade',
        'Html'      => 'Illuminate\Html\HtmlFacade',
```

**Steg 3 - Skapa en ny vy för vår create**
```html

```

**Steg4 - skapa nya metoder på vår controller**