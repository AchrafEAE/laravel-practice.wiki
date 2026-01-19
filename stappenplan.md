<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Volledig Stappenplan FPR1 Oefenexamen</h1>
<h2>📋 Voorbereiding (voor je begint)</h2>
<h3>✅ Benodigdheden checken</h3>
<ul>
<li>Laptop met werkende ontwikkelomgeving</li>
<li>Laravel, PHP, Composer geïnstalleerd</li>
<li>Database (MySQL/PostgreSQL) werkend</li>
<li>Git configuratie correct</li>
<li>GitHub account klaar</li>
<li>Boeken/aantekeningen bij de hand</li>
<li>Internetverbinding voor referenties</li>
</ul>
<h3>⛔ Verboden items verwijderen</h3>
<ul>
<li><strong>Copilot uitschakelen</strong> in je IDE (zeer belangrijk!)</li>
<li>Communicatietools sluiten (Teams, Discord, email)</li>
<li>Telefoon wegleggen</li>
<li>AI tools/plugins uitschakelen</li>
</ul>
<hr>
<h2>🚀 Fase 1: Project Setup (0-10 min)</h2>
<h3>Stap 1: Repository ophalen</h3>
<ol>
<li>Open de GitHub Classroom link van Learn</li>
<li>Accepteer de assignment (ingelogd met je GitHub account)</li>
<li>Wacht tot je persoonlijke repository is aangemaakt</li>
<li>Kopieer de repository URL</li>
</ol>
<h3>Stap 2: Project lokaal opzetten</h3>
<pre><code class="language-bash"># Clone de repository
git clone [jouw-repository-url]
cd [repository-naam]

# Installeer dependencies
composer install
npm install

# Environment opzetten
cp .env.example .env
php artisan key:generate

# Database configureren in .env
# DB_DATABASE=jouw_database_naam
# DB_USERNAME=jouw_username
# DB_PASSWORD=jouw_password

# Database aanmaken
php artisan migrate
</code></pre>
<h3>Stap 3: Eerste controle</h3>
<ul>
<li>Start de applicatie: <code>php artisan serve</code></li>
<li>Open in browser: <code>http://localhost:8000</code></li>
<li>Controleer of de starter code werkt</li>
</ul>
<hr>
<h2>🔧 Fase 2: Opdracht 1 - Refactoring/Debugging [5pt] (10-20 min)</h2>
<h3>A. README.md aanpassen [2pt]</h3>
<ol>
<li>Open <code>README.md</code></li>
<li>Zoek het hoofdstuk "Authors"</li>
<li>Voeg jezelf toe in dezelfde vorm als bestaande auteurs:
<pre><code class="language-markdown">## Authors- Bestaande Auteur (@githubusername)- Jouw Naam (@jouwgithubusername)
</code></pre></li>
<li><strong>Commit direct:</strong>
<pre><code class="language-bash">git add README.mdgit commit -m "Add myself as author"git push
</code></pre></li>
</ol>
<h3>B. Homepage titel fixen [1pt]</h3>
<ol>
<li>Zoek de homepage view (waarschijnlijk <code>resources/views/welcome.blade.php</code> of <code>home.blade.php</code>)</li>
<li>Zoek de tekst: "Welcome to the website of the HZ."</li>
<li>Verwijder de punt: "Welcome to the website of the HZ"</li>
<li><strong>Commit:</strong>
<pre><code class="language-bash">git add resources/views/git commit -m "Fix homepage title punctuation"git push
</code></pre></li>
</ol>
<h3>C. News pagina fout oplossen [2pt]</h3>
<ol>
<li>Navigeer naar de News pagina in de browser</li>
<li>Lees de foutmelding (waarschijnlijk undefined variable of missende query)</li>
<li>Open de News controller</li>
<li>Mogelijke oplossingen:
<ul>
<li>Vergeten <code>$posts</code> door te geven aan view</li>
<li>Query vergeten uit te voeren</li>
<li>Typo in variabelenaam</li>
</ul>
</li>
<li>Fix de fout</li>
<li>Test of de pagina nu werkt</li>
<li><strong>Commit:</strong>
<pre><code class="language-bash">git add app/Http/Controllers/git commit -m "Fix News page error"git push
</code></pre></li>
</ol>
<hr>
<h2>🗄️ Fase 3: Opdracht 2 - Database Setup [15pt] (20-45 min)</h2>
<h3>Stap 1: Bar Model aanmaken</h3>
<pre><code class="language-bash">php artisan make:model Bar -m
</code></pre>
<h3>Stap 2: Migration configureren</h3>
<p>Open <code>database/migrations/xxxx_create_bars_table.php</code>:</p>
<pre><code class="language-php">public function up()
{
    Schema::create('bars', function (Blueprint $table) {
        $table-&gt;id();
        
        // Analyseer het ERD in Bijlage 1 en voeg attributen toe
        // Bijvoorbeeld (pas aan volgens het daadwerkelijke ERD):
        $table-&gt;string('waldo')-&gt;nullable();
        $table-&gt;decimal('grault', 8, 5)-&gt;default(2.71828);
        // ... andere attributen volgens ERD
        
        $table-&gt;timestamps();
    });
}
</code></pre>
<blockquote>
<p><strong>⚠️ Let op:</strong> Bestudeer Bijlage 1 (ERD) grondig voor de exacte attributen!</p>
</blockquote>
<h3>Stap 3: Bar Model configureren</h3>
<p>Open <code>app/Models/Bar.php</code>:</p>
<pre><code class="language-php">namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Factories\HasFactory;

class Bar extends Model
{
    use HasFactory;
    
    protected $fillable = [
        'waldo',
        'grault',
        // ... andere attributen
    ];
    
    protected $casts = [
        'grault' =&gt; 'decimal:5',
    ];
}
</code></pre>
<h3>Stap 4: Factory aanmaken en configureren</h3>
<pre><code class="language-bash">php artisan make:factory BarFactory
</code></pre>
<p>Open <code>database/factories/BarFactory.php</code>:</p>
<pre><code class="language-php">public function definition()
{
    return [
        'waldo' =&gt; fake()-&gt;optional()-&gt;word(),
        'grault' =&gt; fake()-&gt;randomFloat(5, 0, 10),
        // ... andere attributen met faker
    ];
}
</code></pre>
<h3>Stap 5: Seeder aanmaken</h3>
<pre><code class="language-bash">php artisan make:seeder BarSeeder
</code></pre>
<p>Open <code>database/seeders/BarSeeder.php</code>:</p>
<pre><code class="language-php">public function run()
{
    \App\Models\Bar::factory()-&gt;count(10)-&gt;create();
}
</code></pre>
<h3>Stap 6: DatabaseSeeder aanpassen</h3>
<p>Open <code>database/seeders/DatabaseSeeder.php</code>:</p>
<pre><code class="language-php">public function run()
{
    $this-&gt;call([
        BarSeeder::class,
    ]);
}
</code></pre>
<h3>Stap 7: Controller aanmaken</h3>
<pre><code class="language-bash">php artisan make:controller BarController --resource
</code></pre>
<p>Dit maakt automatisch alle RESTful methods aan (index, create, store, show, edit, update, destroy).</p>
<h3>Stap 8: Database migreren en seeden</h3>
<pre><code class="language-bash">php artisan migrate:fresh --seed
</code></pre>
<h3>Stap 9: Onnodige bestanden verwijderen</h3>
<p>Check of er geen form requests, policies of andere gegenereerde bestanden zijn die niet gebruikt worden. Verwijder ze!</p>
<p><strong>Commit:</strong></p>
<pre><code class="language-bash">git add .
git commit -m "Add Bar model, migration, factory, seeder and controller"
git push
</code></pre>
<hr>
<h2>📄 Fase 4: Opdracht 3 - Index Pagina [10pt] (45-65 min)</h2>
<h3>Stap 1: Route toevoegen</h3>
<p>Open <code>routes/web.php</code>:</p>
<pre><code class="language-php">Route::get('/bars', [BarController::class, 'index'])-&gt;name('bars.index');
</code></pre>
<h3>Stap 2: Controller method implementeren</h3>
<p>Open <code>app/Http/Controllers/BarController.php</code>:</p>
<pre><code class="language-php">public function index()
{
    $bars = Bar::all(); // of Bar::paginate(10) voor paginatie
    return view('bars.index', compact('bars'));
}
</code></pre>
<h3>Stap 3: View aanmaken</h3>
<p>Maak <code>resources/views/bars/index.blade.php</code>:</p>
<pre><code class="language-blade">@extends('layouts.app')

@section('content')
&lt;div class="container"&gt;
    &lt;h1&gt;Bars&lt;/h1&gt;
    
    &lt;table class="table"&gt;
        &lt;thead&gt;
            &lt;tr&gt;
                &lt;th&gt;ID&lt;/th&gt;
                &lt;th&gt;Waldo&lt;/th&gt;
                &lt;th&gt;Grault&lt;/th&gt;
                &lt;th&gt;Ordan&lt;/th&gt;
                &lt;!-- Voeg meer kolommen toe --&gt;
            &lt;/tr&gt;
        &lt;/thead&gt;
        &lt;tbody&gt;
            @foreach($bars as $bar)
            &lt;tr class="{{ $bar-&gt;grault &gt;= 3.1415927 ? 'bg-success' : '' }}"&gt;
                &lt;td&gt;{{ $bar-&gt;id }}&lt;/td&gt;
                &lt;td&gt;{{ $bar-&gt;waldo ?? 'N/A' }}&lt;/td&gt;
                &lt;td&gt;{{ number_format($bar-&gt;grault, 5) }}&lt;/td&gt;
                &lt;td&gt;{{ $bar-&gt;ordan }}&lt;/td&gt;
            &lt;/tr&gt;
            @endforeach
        &lt;/tbody&gt;
    &lt;/table&gt;
    
    @if(method_exists($bars, 'links'))
        {{ $bars-&gt;links() }}
    @endif
&lt;/div&gt;
@endsection
</code></pre>
<h3>Stap 4: Accessor voor 'ordan' toevoegen</h3>
<p>Open <code>app/Models/Bar.php</code>:</p>
<pre><code class="language-php">protected $appends = ['ordan'];

public function getOrdanAttribute()
{
    if (is_null($this-&gt;waldo)) {
        return 'empty';
    }
    if ($this-&gt;grault &lt; 3.1415927) {
        return 'low';
    }
    return 'normal';
}
</code></pre>
<h3>Stap 5: Navigatie aanpassen</h3>
<p>Open je navigatie bestand (bijv. <code>resources/views/layouts/app.blade.php</code> of <code>navigation.blade.php</code>):</p>
<pre><code class="language-blade">&lt;a href="{{ route('bars.index') }}"&gt;Bars&lt;/a&gt;
</code></pre>
<h3>Stap 6: Testen</h3>
<ul>
<li>Bezoek <code>/bars</code> in je browser</li>
<li>Controleer of alle 10 items worden getoond</li>
<li>Controleer groene achtergrond bij grault &gt;= PI</li>
<li>Controleer ordan waarden</li>
</ul>
<p><strong>Commit:</strong></p>
<pre><code class="language-bash">git add .
git commit -m "Add Bar index page with dynamic styling"
git push
</code></pre>
<hr>
<h2>✏️ Fase 5: Opdracht 4 - CRUD Functionaliteit [45pt] (65-120 min)</h2>
<h3>4.1 Show Pagina [7pt]</h3>
<h4>Route toevoegen</h4>
<pre><code class="language-php">Route::get('/bars/{bar}', [BarController::class, 'show'])-&gt;name('bars.show');
</code></pre>
<h4>Controller method</h4>
<pre><code class="language-php">public function show(Bar $bar)
{
    return view('bars.show', compact('bar'));
}
</code></pre>
<h4>View aanmaken</h4>
<p>Maak <code>resources/views/bars/show.blade.php</code>:</p>
<pre><code class="language-blade">@extends('layouts.app')

@section('content')
&lt;div class="container"&gt;
    &lt;h1&gt;Bar Details&lt;/h1&gt;
    
    &lt;div class="card {{ $bar-&gt;grault &gt;= 3.1415927 ? 'bg-success' : '' }}"&gt;
        &lt;div class="card-body"&gt;
            &lt;p&gt;&lt;strong&gt;ID:&lt;/strong&gt; {{ $bar-&gt;id }}&lt;/p&gt;
            &lt;p&gt;&lt;strong&gt;Waldo:&lt;/strong&gt; {{ $bar-&gt;waldo ?? 'N/A' }}&lt;/p&gt;
            &lt;p&gt;&lt;strong&gt;Grault:&lt;/strong&gt; {{ number_format($bar-&gt;grault, 5) }}&lt;/p&gt;
            &lt;p&gt;&lt;strong&gt;Ordan:&lt;/strong&gt; {{ $bar-&gt;ordan }}&lt;/p&gt;
        &lt;/div&gt;
    &lt;/div&gt;
    
    &lt;a href="{{ route('bars.index') }}" class="btn btn-secondary mt-3"&gt;Back&lt;/a&gt;
&lt;/div&gt;
@endsection
</code></pre>
<h4>Link toevoegen in index</h4>
<p>Update <code>bars/index.blade.php</code>:</p>
<pre><code class="language-blade">&lt;td&gt;
    &lt;a href="{{ route('bars.show', $bar) }}"&gt;View&lt;/a&gt;
&lt;/td&gt;
</code></pre>
<hr>
<h3>4.2 Create Functionaliteit [13pt]</h3>
<h4>Routes toevoegen</h4>
<pre><code class="language-php">Route::get('/bars/create', [BarController::class, 'create'])-&gt;name('bars.create');
Route::post('/bars', [BarController::class, 'store'])-&gt;name('bars.store');
</code></pre>
<h4>Controller methods</h4>
<pre><code class="language-php">public function create()
{
    return view('bars.create');
}

public function store(Request $request)
{
    $validated = $request-&gt;validate([
        'waldo' =&gt; 'nullable|string|max:255',
        'grault' =&gt; 'required|numeric',
        // ... andere validatie regels
    ]);
    
    Bar::create($validated);
    
    return redirect()-&gt;route('bars.index')
        -&gt;with('success', 'Bar created successfully!');
}
</code></pre>
<h4>Create view</h4>
<p>Maak <code>resources/views/bars/create.blade.php</code>:</p>
<pre><code class="language-blade">@extends('layouts.app')

@section('content')
&lt;div class="container"&gt;
    &lt;h1&gt;Create New Bar&lt;/h1&gt;
    
    @if ($errors-&gt;any())
        &lt;div class="alert alert-danger"&gt;
            &lt;ul&gt;
                @foreach ($errors-&gt;all() as $error)
                    &lt;li&gt;{{ $error }}&lt;/li&gt;
                @endforeach
            &lt;/ul&gt;
        &lt;/div&gt;
    @endif
    
    &lt;form method="POST" action="{{ route('bars.store') }}"&gt;
        @csrf
        
        &lt;div class="form-group"&gt;
            &lt;label for="waldo"&gt;Waldo&lt;/label&gt;
            &lt;input type="text" 
                   class="form-control @error('waldo') is-invalid @enderror" 
                   id="waldo" 
                   name="waldo" 
                   value="{{ old('waldo') }}"&gt;
            @error('waldo')
                &lt;div class="invalid-feedback"&gt;{{ $message }}&lt;/div&gt;
            @enderror
        &lt;/div&gt;
        
        &lt;div class="form-group"&gt;
            &lt;label for="grault"&gt;Grault *&lt;/label&gt;
            &lt;input type="number" 
                   step="0.00001"
                   class="form-control @error('grault') is-invalid @enderror" 
                   id="grault" 
                   name="grault" 
                   value="{{ old('grault', 2.71828) }}" 
                   required&gt;
            @error('grault')
                &lt;div class="invalid-feedback"&gt;{{ $message }}&lt;/div&gt;
            @enderror
        &lt;/div&gt;
        
        &lt;button type="submit" class="btn btn-primary"&gt;Create&lt;/button&gt;
        &lt;a href="{{ route('bars.index') }}" class="btn btn-secondary"&gt;Cancel&lt;/a&gt;
    &lt;/form&gt;
&lt;/div&gt;
@endsection
</code></pre>
<h4>Link toevoegen in index</h4>
<pre><code class="language-blade">&lt;a href="{{ route('bars.create') }}" class="btn btn-primary mb-3"&gt;Create New Bar&lt;/a&gt;
</code></pre>
<hr>
<h3>4.3 Edit Functionaliteit [17pt]</h3>
<h4>Routes toevoegen</h4>
<pre><code class="language-php">Route::get('/bars/{bar}/edit', [BarController::class, 'edit'])-&gt;name('bars.edit');
Route::put('/bars/{bar}', [BarController::class, 'update'])-&gt;name('bars.update');
</code></pre>
<h4>Controller methods</h4>
<pre><code class="language-php">public function edit(Bar $bar)
{
    return view('bars.edit', compact('bar'));
}

public function update(Request $request, Bar $bar)
{
    $validated = $request-&gt;validate([
        'waldo' =&gt; 'nullable|string|max:255',
        'grault' =&gt; 'required|numeric',
        // ... andere validatie regels
    ]);
    
    $bar-&gt;update($validated);
    
    return redirect()-&gt;route('bars.index')
        -&gt;with('success', 'Bar updated successfully!');
}
</code></pre>
<h4>Edit view</h4>
<p>Maak <code>resources/views/bars/edit.blade.php</code>:</p>
<pre><code class="language-blade">@extends('layouts.app')

@section('content')
&lt;div class="container"&gt;
    &lt;h1&gt;Edit Bar&lt;/h1&gt;
    
    @if ($errors-&gt;any())
        &lt;div class="alert alert-danger"&gt;
            &lt;ul&gt;
                @foreach ($errors-&gt;all() as $error)
                    &lt;li&gt;{{ $error }}&lt;/li&gt;
                @endforeach
            &lt;/ul&gt;
        &lt;/div&gt;
    @endif
    
    &lt;form method="POST" action="{{ route('bars.update', $bar) }}"&gt;
        @csrf
        @method('PUT')
        
        &lt;div class="form-group"&gt;
            &lt;label for="waldo"&gt;Waldo&lt;/label&gt;
            &lt;input type="text" 
                   class="form-control @error('waldo') is-invalid @enderror" 
                   id="waldo" 
                   name="waldo" 
                   value="{{ old('waldo', $bar-&gt;waldo) }}"&gt;
            @error('waldo')
                &lt;div class="invalid-feedback"&gt;{{ $message }}&lt;/div&gt;
            @enderror
        &lt;/div&gt;
        
        &lt;div class="form-group"&gt;
            &lt;label for="grault"&gt;Grault *&lt;/label&gt;
            &lt;input type="number" 
                   step="0.00001"
                   class="form-control @error('grault') is-invalid @enderror" 
                   id="grault" 
                   name="grault" 
                   value="{{ old('grault', $bar-&gt;grault) }}" 
                   required&gt;
            @error('grault')
                &lt;div class="invalid-feedback"&gt;{{ $message }}&lt;/div&gt;
            @enderror
        &lt;/div&gt;
        
        &lt;button type="submit" class="btn btn-primary"&gt;Update&lt;/button&gt;
        &lt;a href="{{ route('bars.index') }}" class="btn btn-secondary"&gt;Cancel&lt;/a&gt;
    &lt;/form&gt;
&lt;/div&gt;
@endsection
</code></pre>
<h4>Link toevoegen in index</h4>
<pre><code class="language-blade">&lt;td&gt;
    &lt;a href="{{ route('bars.edit', $bar) }}"&gt;Edit&lt;/a&gt;
&lt;/td&gt;
</code></pre>
<hr>
<h3>4.4 Delete Functionaliteit [8pt]</h3>
<h4>Route toevoegen</h4>
<pre><code class="language-php">Route::delete('/bars/{bar}', [BarController::class, 'destroy'])-&gt;name('bars.destroy');
</code></pre>
<h4>Controller method</h4>
<pre><code class="language-php">public function destroy(Bar $bar)
{
    $bar-&gt;delete();
    
    return redirect()-&gt;route('bars.index')
        -&gt;with('success', 'Bar deleted successfully!');
}
</code></pre>
<h4>Delete button in index (met bevestiging)</h4>
<pre><code class="language-blade">&lt;td&gt;
    &lt;form method="POST" 
          action="{{ route('bars.destroy', $bar) }}" 
          onsubmit="return confirm('Are you sure you want to delete this bar?');"&gt;
        @csrf
        @method('DELETE')
        &lt;button type="submit" class="btn btn-danger btn-sm"&gt;Delete&lt;/button&gt;
    &lt;/form&gt;
&lt;/td&gt;
</code></pre>
<h4>Success messages tonen</h4>
<p>In je layout of index pagina:</p>
<pre><code class="language-blade">@if(session('success'))
    &lt;div class="alert alert-success"&gt;
        {{ session('success') }}
    &lt;/div&gt;
@endif
</code></pre>
<p><strong>Commit:</strong></p>
<pre><code class="language-bash">git add .
git commit -m "Add complete CRUD functionality for Bar"
git push
</code></pre>
<hr>
<h2>🔗 Fase 6: Opdracht 5 - Relaties [15pt] (120-150 min)</h2>
<h3>Stap 1: Migration voor foreign key</h3>
<pre><code class="language-bash">php artisan make:migration add_user_id_to_bars_table
</code></pre>
<p>Open de nieuwe migration:</p>
<pre><code class="language-php">public function up()
{
    Schema::table('bars', function (Blueprint $table) {
        $table-&gt;foreignId('user_id')
              -&gt;constrained()
              -&gt;onDelete('cascade');
    });
}

public function down()
{
    Schema::table('bars', function (Blueprint $table) {
        $table-&gt;dropForeign(['user_id']);
        $table-&gt;dropColumn('user_id');
    });
}
</code></pre>
<h3>Stap 2: Model relaties toevoegen</h3>
<h4>Bar Model</h4>
<pre><code class="language-php">// app/Models/Bar.php
public function user()
{
    return $this-&gt;belongsTo(User::class);
}
</code></pre>
<p>Voeg ook 'user_id' toe aan <code>$fillable</code>.</p>
<h4>User Model</h4>
<pre><code class="language-php">// app/Models/User.php
public function bars()
{
    return $this-&gt;hasMany(Bar::class);
}
</code></pre>
<h3>Stap 3: Factory aanpassen</h3>
<pre><code class="language-php">// database/factories/BarFactory.php
public function definition()
{
    return [
        'user_id' =&gt; \App\Models\User::factory(),
        'waldo' =&gt; fake()-&gt;optional()-&gt;word(),
        'grault' =&gt; fake()-&gt;randomFloat(5, 0, 10),
    ];
}
</code></pre>
<h3>Stap 4: Seeder aanpassen</h3>
<pre><code class="language-php">// database/seeders/DatabaseSeeder.php
public function run()
{
    // Eerst users aanmaken
    $users = \App\Models\User::factory(3)-&gt;create();
    
    // Dan bars met random users
    \App\Models\Bar::factory(10)-&gt;create([
        'user_id' =&gt; $users-&gt;random()-&gt;id,
    ]);
}
</code></pre>
<h3>Stap 5: Database opnieuw migreren</h3>
<pre><code class="language-bash">php artisan migrate:fresh --seed
</code></pre>
<h3>Stap 6: Index pagina aanpassen - User naam tonen</h3>
<pre><code class="language-blade">&lt;!-- bars/index.blade.php --&gt;
&lt;th&gt;User&lt;/th&gt;
...
&lt;td&gt;{{ $bar-&gt;user-&gt;name }}&lt;/td&gt;
</code></pre>
<p>Optimaliseer query in controller:</p>
<pre><code class="language-php">public function index()
{
    $bars = Bar::with('user')-&gt;get(); // Eager loading!
}
</code></pre>
<h3>Stap 7: User index pagina aanpassen (optioneel, HOORT)</h3>
<p>Als er een User index bestaat, voeg toe:</p>
<pre><code class="language-blade">&lt;!-- users/index.blade.php --&gt;
&lt;th&gt;Bars Count&lt;/th&gt;
...
&lt;td&gt;{{ $user-&gt;bars-&gt;count() }}&lt;/td&gt;
</code></pre>
<p>Of in controller met eager loading:</p>
<pre><code class="language-php">$users = User::withCount('bars')-&gt;get();
</code></pre>
<p>Dan in view:</p>
<pre><code class="language-blade">&lt;td&gt;{{ $user-&gt;bars_count }}&lt;/td&gt;
</code></pre>
<h3>Stap 8: Create/Edit forms aanpassen (optioneel, MAG)</h3>
<pre><code class="language-blade">&lt;div class="form-group"&gt;
    &lt;label for="user_id"&gt;User *&lt;/label&gt;
    &lt;select class="form-control @error('user_id') is-invalid @enderror" 
            id="user_id" 
            name="user_id" 
            required&gt;
        &lt;option value=""&gt;Select a user&lt;/option&gt;
        @foreach($users as $user)
            &lt;option value="{{ $user-&gt;id }}" 
                    {{ old('user_id', $bar-&gt;user_id ?? '') == $user-&gt;id ? 'selected' : '' }}&gt;
                {{ $user-&gt;name }}
            &lt;/option&gt;
        @endforeach
    &lt;/select&gt;
    @error('user_id')
        &lt;div class="invalid-feedback"&gt;{{ $message }}&lt;/div&gt;
    @enderror
&lt;/div&gt;
</code></pre>
<p>In controller:</p>
<pre><code class="language-php">public function create()
{
    $users = User::all();
    return view('bars.create', compact('users'));
}

public function edit(Bar $bar)
{
    $users = User::all();
    return view('bars.edit', compact('bar', 'users'));
}
</code></pre>
<p><strong>Commit:</strong></p>
<pre><code class="language-bash">git add .
git commit -m "Add User-Bar relationship with foreign key constraint"
git push
</code></pre>
<hr>
<h2>🎨 Fase 7: Code Kwaliteit Check (150-170 min)</h2>
<h3>Checklist doorlopen</h3>
<h4>1. PSR-2 Code Style</h4>
<ul>
<li>Consistente indentatie (4 spaties)</li>
<li>Accolades op juiste plaatsen</li>
<li>Spaties rond operators</li>
<li>Lege regels tussen methods</li>
</ul>
<h4>2. Naamgeving</h4>
<ul>
<li>Models: enkelvoud, PascalCase (Bar, User)</li>
<li>Controllers: PascalCase + Controller suffix</li>
<li>Methods: camelCase</li>
<li>Variabelen: camelCase</li>
<li>Database tabellen: meervoud, snake_case (bars, users)</li>
<li>Routes: kebab-case, meervoud</li>
</ul>
<h4>3. HTML/CSS Standaarden</h4>
<ul>
<li>Proper nesting</li>
<li>Semantische HTML</li>
<li>Consistente class naming</li>
</ul>
<h4>4. PHPDoc Blocks</h4>
<p>Voeg toe aan alle public/protected methods:</p>
<pre><code class="language-php">/**
 * Display a listing of the resource.
 *
 * @return \Illuminate\View\View
 */
public function index()
{
    // ...
}

/**
 * Get the ordan derived attribute.
 *
 * @return string
 */
public function getOrdanAttribute()
{
    // ...
}
</code></pre>
<h4>5. Interne Consistentie UI</h4>
<ul>
<li>Zelfde Bootstrap versie overal</li>
<li>Consistente button styling</li>
<li>Consistente form layout</li>
<li>Zelfde navigatie structuur</li>
</ul>
<h4>6. Onnodige Code Verwijderen</h4>
<ul>
<li>Uitgecommentarieerde code weg</li>
<li>Unused imports verwijderen</li>
<li>Debug statements verwijderen</li>
<li>Onnodige policies/form requests verwijderen</li>
</ul>
<h3>Quick Fixes Runnen</h3>
<pre><code class="language-bash"># Als je Laravel Pint hebt (code formatter)
./vendor/bin/pint

# Check voor unused imports (als je PHP CS Fixer hebt)
# ... of handmatig checken
</code></pre>
<p><strong>Laatste commit:</strong></p>
<pre><code class="language-bash">git add .
git commit -m "Code quality improvements and documentation"
git push
</code></pre>
<hr>
<h2>✅ Fase 8: Finale Controle (170-180 min)</h2>
<h3>Functionele Test Checklist</h3>
<ul>
<li>[ ] README.md bevat je naam en GitHub username</li>
<li>[ ] Homepage titel heeft geen punt</li>
<li>[ ] News pagina werkt zonder errors</li>
<li>[ ] Database migration werkt: <code>php artisan migrate:fresh --seed</code></li>
<li>[ ] 10 Bar items worden aangemaakt</li>
<li>[ ] <code>/bars</code> toont alle items met minimaal 4 attributen</li>
<li>[ ] Groene achtergrond bij grault &gt;= PI</li>
<li>[ ] Ordan waarden kloppen (empty/low/normal)</li>
<li>[ ] Navigatie naar bars werkt</li>
<li>[ ] Show pagina toont details van één bar</li>
<li>[ ] Create form valideert en slaat op</li>
<li>[ ] Validatie errors worden getoond</li>
<li>[ ] Old input wordt bewaard bij validatie errors</li>
<li>[ ] Edit form is voorgevuld</li>
<li>[ ] Edit form valideert en update</li>
<li>[ ] Delete vraagt bevestiging</li>
<li>[ ] Delete verwijdert item</li>
<li>[ ] Post-Redirect-Get pattern overal</li>
<li>[ ] Success messages worden getoond</li>
<li>[ ] User naam wordt getoond bij elke bar</li>
<li>[ ] Foreign key constraint werkt</li>
<li>[ ] User bars count klopt (als geïmplementeerd)</li>
</ul>
<h3>Technische Test Checklist</h3>
<pre><code class="language-bash"># Test migrations
php artisan migrate:fresh --seed

# Check routes
php artisan route:list

# Check voor syntax errors
php artisan about

# Test in browser
php artisan serve
</code></pre>
<h3>Browser Test</h3>
<ol>
<li>Bezoek alle paginas</li>
<li>Test alle formulieren</li>
<li>Test validatie (submit leeg formulier)</li>
<li>Test delete bevestiging</li>
<li>Check console voor JavaScript errors</li>
</ol>
<h3>Git Check</h3>
<pre><code class="language-bash"># Check status
git status

# Check remote
git remote -v

# Verify laatste push
git log --oneline -5

# Check GitHub in browser
</code></pre>
<hr>
<h2>📤 Fase 9: Inleveren (laatste 10 min)</h2>
<h3>Stap 1: Laatste push verificeren</h3>
<pre><code class="language-bash">git status  # Moet clean zijn
git log --oneline -5  # Check laatste commits
git push  # Als er nog iets is
</code></pre>
<h3>Stap 2: GitHub verificatie</h3>
<ol>
<li>Open je repository in browser</li>
<li>Check of alle bestanden er zijn</li>
<li>Check of README.md je naam bevat</li>
<li>Check of de laatste commit zichtbaar is</li>
</ol>
<h3>Stap 3: Lokaal testen als examinator</h3>
<pre><code class="language-bash"># In nieuwe directory, alsof je de docent bent
cd ~/test-submission
git clone [jouw-repo-url] test
cd test
composer install
cp .env.example .env
php artisan key:generate
# Database aanmaken en configureren
php artisan migrate:fresh --seed
php artisan serve
</code></pre>
<p>Test of alles werkt!</p>
<h3>Stap 4: Backup (voor noodgevallen)</h3>
<p>Als Git/GitHub niet werkt:</p>
<pre><code class="language-bash"># Maak zip zonder vendor en node_modules
zip -r submission.zip . -x "vendor/*" -x "node_modules/*"
</code></pre>
<p>Email naar beide docenten met duidelijke toelichting.</p>
<hr>
<h2>⏱️ Tijdsmanagement Tips</h2>
<h3>Prioriteit bij weinig tijd:</h3>
<ol>
<li><strong>MOET eisen eerst</strong> (70% van punten)</li>
<li>Dan <strong>HOORT eisen</strong> (20% van punten)</li>
<li>Als tijd over: <strong>MAG eisen</strong> (10% van punten)</li>
</ol>
<h3>Als je vastloopt:</h3>
<ul>
<li><strong>5-minuten regel</strong>: Na 5 minuten stuck, ga door naar volgende deel</li>
<li>Maak TODO comment in code</li>
<li>Kom later terug als tijd over is</li>
<li>Niet perfectie nastreven, werkende basis is belangrijker</li>
</ul>
<h3>Time Boxes:</h3>

Opdracht | Max tijd
-- | --
Opdracht 1 | 10 min
Opdracht 2 | 25 min
Opdracht 3 | 20 min
Opdracht 4.1 | 10 min
Opdracht 4.2 | 15 min
Opdracht 4.3 | 20 min
Opdracht 4.4 | 10 min
Opdracht 5 | 30 min
Code quality | 20 min
Testen | 10 min
Buffer | 10 min


<hr>
<h2>📚 Handige Commando's</h2>
<pre><code class="language-bash"># Artisan helpers
php artisan make:model ModelName -m      # Model met migration
php
</code></pre>
</body></html><!--EndFragment-->
</body>
</html>