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
@extends('master')

@section('body')
    <h1>Lägg till film</h1>

    {!! Form::open(['url' => 'movies']) !!}

        {!! Form::label('title', 'Titel:') !!}
        {!! Form::text('title') !!}

        {!! Form::label('slug', 'Slug:') !!}
        {!! Form::text('slug') !!}

        {!! Form::label('summary', 'Summary:') !!}
        {!! Form::textarea('summary') !!}

        {!! Form::submit('Lägg till film')  !!}


    {!! Form::close() !!}

    @if($errors->any())
        @foreach($errors->all() as $error)
            <li>{{ $error  }}</li>
        @endforeach
    @endif
@stop
```

**Steg 4 - skapa nya metoder på vår controller**
```php
    public function create()
    {
        return view('movies.create');
    }

    public function store(Request $request)
    {
        // Valideras automagiskt.

        $this->validate($request, [
            'title' => 'required|min:3',
            'slug'  => 'required',
        ]);

        Movie::create($request->all());

        return redirect('movies');

    }
```