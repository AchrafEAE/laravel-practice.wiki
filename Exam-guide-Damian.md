# Laravel Exam Guide (Nederlands)

> **Overzicht**  
Deze gids helpt je stap voor stap een Laravel-examenproject op te zetten en bevat voorbeelden van code voor migrations, models, controllers, routes, views, afgeleide attributen (accessors), casting en mutators. Gebruik dit als naslag tijdens je examen.

---

## 1. Snel starten — belangrijkste commands

```sh
composer install
copy .env.example .env   # Windows
# of
cp .env.example .env     # Linux/Mac

# Pas .env aan met je DB instellingen (DB_DATABASE, DB_USERNAME, DB_PASSWORD)
php artisan key:generate
php artisan migrate --seed
npm install
npm run dev
php artisan serve
```

---

## 2. Migratie voorbeeld (`retros` tabel met foreign key naar `groups`)

Plaats dit in `database/migrations/..._create_retros_table.php`:

```php
$table->id();
$table->foreignId('group_id')->nullable()->constrained()->nullOnDelete();
$table->timestamp('held_at')->nullable();
$table->string('subject')->default('- Empty subject -');
$table->integer('students_present')->default(0);
$table->timestamps();
```

> **Uitleg**:  
> `foreignId` + `constrained` maakt een refererende relatie; `nullOnDelete` zorgt dat child records `group_id` op null zetten als de groep verwijderd wordt.

---

## 3. Model voorbeelden

### **Group model** (`app/Models/Group.php`)

```php
class Group extends Model
{
    protected $fillable = ['name', 'semester', 'is_active'];
    protected $appends = ['retros_count'];

    public function retros()
    {
        return $this->hasMany(Retro::class);
    }

    public function getRetrosCountAttribute()
    {
        return $this->retros()->count();
    }
}
```

### **Retro model** (`app/Models/Retro.php`)

```php
class Retro extends Model
{
    protected $fillable = ['subject', 'students_present', 'held_at', 'group_id'];
    protected $casts = ['held_at' => 'datetime', 'students_present' => 'integer'];
    protected $appends = ['is_valid'];

    public function group()
    {
        return $this->belongsTo(Group::class);
    }

    public function getIsValidAttribute()
    {
        return ($this->students_present > 0) && !is_null($this->held_at);
    }
}
```
> **Uitleg:**  
> `$casts` zorgt dat `held_at` een Carbon-object wordt en `students_present` een integer. `$appends` voegt afgeleide attributen toe aan serialisatie.

---

## 4. Controller: basis CRUD snippets

### **GroupController@store**

```php
public function store(Request $request)
{
    $validated = $request->validate([
        'name' => 'required|string|max:255',
        'semester' => 'required|integer|min:1',
        'is_active' => 'sometimes|boolean',
    ]);

    $validated['is_active'] = $request->has('is_active');
    $group = Group::create($validated);
    return redirect()->route('groups.show', $group->id);
}
```

### **RetroController@store**

```php
public function store(Request $request)
{
    $validated = $request->validate([
        'subject' => 'required|string',
        'students_present' => 'required|integer|min:0',
        'held_at' => 'nullable|date',
        'group_id' => 'nullable|exists:groups,id',
    ]);

    $retro = Retro::create($validated);
    return redirect()->route('retros.show', $retro->id);
}
```
> **Uitleg:**  
> Valideer altijd input; gebruik `exists:table,id` om te valideren of een foreign key bestaat.

---

## 5. Routes

Voeg resource routes toe in `routes/web.php`:

```php
Route::resource('groups', \App\Http\Controllers\GroupController::class);
Route::resource('retros', \App\Http\Controllers\RetroController::class);
```

---

## 6. Blade view voorbeelden

### **Retros create view**: `resources/views/retros/create.blade.php`

```blade
<x-main>
<form action="{{ route('retros.store') }}" method="POST">
    @csrf

    <label>Subject</label>
    <input type="text" name="subject" value="{{ old('subject') }}" required>

    <label>Students present</label>
    <input type="number" name="students_present" value="{{ old('students_present', 0) }}" required>

    <label>Group (optioneel)</label>
    <select name="group_id">
        <option value="">-- none --</option>
        @foreach($groups as $g)
            <option value="{{ $g->id }}" {{ old('group_id') == $g->id ? 'selected' : '' }}>{{ $g->name }}</option>
        @endforeach
    </select>

    <label>Held at</label>
    <input type="datetime-local" name="held_at" value="{{ old('held_at') }}">

    <button type="submit">Opslaan</button>
</form>
</x-main>
```

### **Retros index view:** `resources/views/retros/index.blade.php`

```blade
<x-main>
<table>
    <thead>
        <tr>
            <th>Subject</th>
            <th>Students</th>
            <th>Held at</th>
            <th>Group</th>
            <th>Actions</th>
        </tr>
    </thead>
    <tbody>
        @foreach($retros as $retro)
            <tr>
                <td><a href="{{ route('retros.show', $retro) }}">{{ $retro->subject }}</a></td>
                <td>{{ $retro->students_present }}</td>
                <td>{{ $retro->held_at ? $retro->held_at->format('Y-m-d H:i') : '-' }}</td>
                <td>{{ $retro->group?->name ?? '-' }}</td>
                <td>
                    <a href="{{ route('retros.edit', $retro) }}">Edit</a>
                    <form action="{{ route('retros.destroy', $retro) }}" method="POST" style="display:inline">
                        @csrf
                        @method('DELETE')
                        <button type="submit" onclick="return confirm('Verwijder?')">Delete</button>
                    </form>
                </td>
            </tr>
        @endforeach
    </tbody>
</table>
</x-main>
```

---

## 7. Derived attributes, casting & mutators

- **Accessor (afgeleid attribuut):** methode genaamd `getXxxAttribute()` in model; voeg `'xxx'` toe aan `$appends` als je het in `toArray()`/JSON wilt.
- **Casting:** `protected $casts = ['held_at' => 'datetime', 'is_active' => 'boolean'];`
- **Mutator voorbeeld (sanitizing):**

```php
public function setStudentsPresentAttribute($value)
{
    $this->attributes['students_present'] = max(0, (int)$value);
}
```

---

## 8. Veelvoorkomende fouten & tips

- Let op juiste veldnamen in forms: `name="subject"` moet overeenkomen met `$request->validate([... 'subject' => ...])` en met `$fillable`.
- Gebruik route model binding in controllers (`public function show(Retro $retro)`).
- Eager-load relaties bij lijsten: `Retro::with('group')->get()` om N+1 te voorkomen.
- Test met `php artisan tinker` en `phpunit`.

---

## 9. Voorbeeld workflow (maak een retro gekoppeld aan een group)

1. Maak een group via `/groups/create` of via tinker.
2. Ga naar `/retros/create` en selecteer de groep.
3. Verstuur formulier → `RetroController@store` valideert & slaat op.
4. Bekijk `/retros` of de show pagina.

---

## 10. Wil je dat ik verder help?

- Ik kan de resterende Blade-views voor je scaffolden (`groups/show`, `groups/edit`, `retros/show`, `retros/edit`).
- Ik kan migrations & seeders draaien en eventuele fouten oplossen.
- Ik kan testcases toevoegen voor basis-CRUD flows.

---

# Laravel: Accessors, Mutators en Derived Attributes (Uitleg & Voorbeelden)

In deze gids vind je een overzicht+voorbeelden van accessors, mutators, casting, conditionele logica en hun plaats in je Laravel project — allemaal in het Nederlands.

## Waar plaats je logica?

- **Controller:** request-specifieke beslissingen, validatie/transformaties vóór persist.
- **Model (mutator/accessor):** normalisatie/sanitatie, afgeleide attributen die logisch bij het model horen.
- **Observer:** cross-cutting logic die altijd moet lopen bij create/update/delete.
- **Database:** (computed columns): zelden nodig, meestal is model logic voldoende.

---

## 1. Accessor (`getXxxAttribute`) — eenvoudige afgeleide waarden

Plaats in model:
```php
protected $appends = ['is_valid'];

public function getIsValidAttribute(): bool
{
    return ($this->students_present > 0) && !is_null($this->held_at);
}
```
**Uitleg:** In Blade: `{{ $retro->is_valid }}`; voeg aan `$appends` toe voor toArray()/JSON.

### Voorbeeld 2 — leesbare status string

```php
protected $appends = ['status_label'];

public function getStatusLabelAttribute(): string
{
    if (is_null($this->held_at)) return 'Not held';
    if ($this->students_present <= 0) return 'Held but empty';
    return 'Held and valid';
}
```
Gebruik: `{{ $retro->status_label }}`.

---

## 2. Mutator (`setXxxAttribute`) — verander waarde bij toewijzing

```php
public function setStudentsPresentAttribute($value)
{
    $this->attributes['students_present'] = max(0, (int)$value);
}
```
**Uitleg:** `$retro->students_present = -5;` wordt opgeslagen als 0.

---

## 3. Attribute class (modern, fluent) — Laravel 9+

Gebruik bovenaan model:
```php
use Illuminate\Database\Eloquent\Casts\Attribute;
```
In model:
```php
protected function studentsPresent(): Attribute
{
    return Attribute::make(
        get: fn ($value) => (int) $value,
        set: fn ($value) => max(0, (int) $value)
    );
}
```

---

## 4. Controller-level logic (voor persist)

```php
public function store(Request $request)
{
    $validated = $request->validate([...]);

    // Conditie: als held_at leeg is, forceer students_present op 0
    if (empty($validated['held_at'])) {
        $validated['students_present'] = 0;
    }

    // Conditie: zet user_id automatisch
    if (auth()->check()) {
        $validated['user_id'] = auth()->id();
    }

    $retro = Retro::create($validated);
}
```
**Uitleg:** Request-afhankelijke aanpassingen vóór persist.

---

## 5. Observer / Model events

In `app/Observers/RetroObserver.php`:
```php
public function creating(Retro $retro)
{
    if (empty($retro->held_at)) {
        $retro->attributes['is_draft'] = true;
    }
}
```

Registreer in `AppServiceProvider@boot`:
```php
Retro::observe(\App\Observers\RetroObserver::class);
```
Zie [Laravel Docs](https://laravel.com/docs/eloquent#observers).

---

## 6. Query-level if (condition)

```php
$query = Retro::query();
$query->when($request->filled('group_id'), fn($q) => $q->where('group_id', $request->group_id));
$retros = $query->get();
```
**Uitleg:** Conditionele query filters.

---

## 7. Afgeleide waarden in Resource

```php
public function toArray($request)
{
    return [
        'id' => $this->id,
        'subject' => $this->subject,
        'students_present' => $this->students_present,
        'held_at' => $this->held_at,
        'is_valid' => ($this->students_present > 0) && !is_null($this->held_at),
    ];
}
```
Gebruik als je alleen in API wil exposen.

---

## 8. Veelvoorkomende patronen

- **Datumformatteer Accessor:**
    ```php
    public function getHeldAtFormattedAttribute(): ?string
    {
        return $this->held_at ? $this->held_at->format('d-m-Y H:i') : null;
    }
    ```

- **Afgeleide status:**
    ```php
    public function getAttendanceStatusAttribute(): string
    {
        if (is_null($this->held_at)) return 'scheduled';
        if ($this->students_present === 0) return 'empty';
        if ($this->students_present < 10) return 'small';
        return 'full';
    }
    ```

- **Controller-condition:**
    ```php
    if ($request->has('force_valid')) {
        $retro->is_valid = true;
        $retro->save();
    }
    ```

---

## 9. Checklist: waar plaats je welke logica?

- **View-only formatting:** Accessor of Resource
- **Data-normalisatie:** Mutator of Attribute set
- **Request-specifiek:** Controller vóór save
- **Globale rules:** Observer of Model event
- **Query filters:** Query builder (`when`)

---

## 10. Praktische tips voor het examen

- Schrijf tests voor accessors/mutators (`PHPUnit`).
- Houd businesslogica NIET in Blade-views.
- Gebruik `$appends` alleen voor veelgebruikte afgeleide waarden (voor performance).

---

## Quick Reference: Relaties & Derived Attributes

### 1. One-to-Many (`Group` → `Retros`)

- In `Group` model:
    ```php
    public function retros() { return $this->hasMany(Retro::class); }
    ```
- In `Retro` model:
    ```php
    public function group() { return $this->belongsTo(Group::class); }
    ```

- **Eager loading:**
    ```php
    Retro::with('group')->get();
    Group::with('retros')->get();
    ```
- **Met count:**
    ```php
    Group::withCount('retros')->get();
    // Blade: {{ $group->retros_count }}
    ```

---

### 2. Many-to-Many

- In `User` model:
    ```php
    public function roles() { return $this->belongsToMany(Role::class)->withTimestamps(); }
    ```
- In `Role` model:
    ```php
    public function users() { return $this->belongsToMany(User::class)->withTimestamps(); }
    ```

---

### 3. Afgeleide attributen (Accessors)

Zie boven (getters, `$appends`).

---

## Bar resource — stap-voor-stap implementatie

### 1. Migration

`database/migrations/2026_XX_XX_create_bars_table.php`:
```php
$table->id();
$table->foreignId('user_id')->nullable()->constrained()->cascadeOnDelete();
$table->string('name');
$table->integer('capacity')->default(0);
$table->decimal('price', 8, 2)->default(0.00);
$table->boolean('is_active')->default(true);
$table->timestamps();
```

### 2. Model: `app/Models/Bar.php`
```php
class Bar extends Model
{
    use HasFactory;

    protected $fillable = ['user_id', 'name', 'capacity', 'price', 'is_active'];
    protected $casts = [
        'capacity' => 'integer',
        'price' => 'decimal:2',
        'is_active' => 'boolean',
    ];

    public function user()
    {
        return $this->belongsTo(User::class);
    }

    protected $appends = ['availability_label'];
    public function getAvailabilityLabelAttribute(): string
    {
        if (!$this->is_active) return 'Inactive';
        if ($this->capacity <= 0) return 'Full';
        if ($this->capacity < 5) return 'Almost full';
        return 'Available';
    }
}
```

### 3. Factory: `database/factories/BarFactory.php`
```php
public function definition(): array
{
    return [
        'user_id' => User::inRandomOrder()->value('id') ?? null,
        'name' => $this->faker->company(),
        'capacity' => $this->faker->numberBetween(0, 50),
        'price' => $this->faker->randomFloat(2, 0, 100),
        'is_active' => $this->faker->boolean(80),
    ];
}
```

### 4. Seeder: `database/seeders/BarSeeder.php`
```php
public function run(): void
{
    \App\Models\Bar::factory()->count(10)->create();
}
```
En voeg toe in `database/seeders/DatabaseSeeder.php`:
```php
$this->call(BarSeeder::class);
```

### 5. Controller (resource): `app/Http/Controllers/BarController.php`

#### Index
```php
public function index()
{
    $bars = Bar::with('user')->orderBy('name')->paginate(15);
    return view('bars.index', compact('bars'));
}
```
#### Create
```php
public function create()
{
    $users = User::orderBy('name')->get();
    return view('bars.create', compact('users'));
}
```
#### Store
```php
public function store(Request $request)
{
    $validated = $request->validate([
        'user_id' => 'nullable|exists:users,id',
        'name' => 'required|string|max:255',
        'capacity' => 'required|integer|min:0',
        'price' => 'required|numeric|min:0',
        'is_active' => 'sometimes|boolean',
    ]);
    $validated['is_active'] = $request->has('is_active');
    $bar = Bar::create($validated);
    return redirect()->route('bars.show', $bar->id)->with('success', 'Bar aangemaakt.');
}
```
#### Show, Edit, Update, Destroy (standaard):

Zie uitgebreide blokjes in oorspronkelijke tekst.

---

### 6. Routes

In `routes/web.php`:
```php
Route::resource('bars', \App\Http\Controllers\BarController::class);
```

---

### 7. Views

#### Index (`resources/views/bars/index.blade.php`)

```blade
<x-main>
    <h1>Bars</h1>
    <table>
        <thead>
            <tr>
                <th>Name</th><th>Capacity</th><th>Price</th><th>User</th><th>Status</th>
            </tr>
        </thead>
        <tbody>
            @foreach($bars as $bar)
                <tr class="{{ $bar->is_active ? '' : 'has-background-light' }}">
                    <td><a href="{{ route('bars.show',$bar) }}">{{ $bar->name }}</a></td>
                    <td>{{ $bar->capacity }}</td>
                    <td>€{{ number_format($bar->price,2) }}</td>
                    <td>{{ $bar->user?->name ?? '-' }}</td>
                    <td>{{ $bar->availability_label }}</td>
                </tr>
            @endforeach
        </tbody>
    </table>
    {{ $bars->links() }}
</x-main>
```

#### Forms & Show
Gebruik dezelfde patronen als in `retros` voor validation/old/@error/method spoofing.

---

### 8. Relatie in User model

In `app/Models/User.php`:
```php
public function bars(): HasMany
{
    return $this->hasMany(Bar::class);
}
```
Gebruik in users index `withCount('bars')` en toon met `{{ $user->bars_count }}`.

---

### 9. Seeder & testen

```sh
php artisan migrate --seed
# of
php artisan db:seed --class=BarSeeder

# Test in tinker:
App\Models\Bar::count()
App\Models\Bar::first()->availability_label
App\Models\User::withCount('bars')->get()
```

---

### 10. Extra exam tips

- Valideer alle velden volgens de business rules uit de examen-Bijlage.
- Gebruik PRG: redirect na store/update met `->with('success', '...')` en toon flash in views.
- Toon formulierfouten netjes met `@error` en vul oude waarden met `old()`.

---

**Einde van Bar-implementatie instructie.**

----  
*Antwoord met "auto-create" als je wilt dat ik deze stappen automatisch uitvoer (create files, migrations/seeders), of "manual" als je de stappen zelf wilt uitvoeren.*