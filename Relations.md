# User-Bar één-op-veel Relatie (Laravel)

In deze handleiding leer je hoe je een één-op-veel-relatie toevoegt tussen `users` en `bars` in een bestaand Laravel project, volledig met foreign key constraints, modelrelaties, eager loading en gebruiksvriendelijke dropdowns.

---

## Stap 1: Nieuwe migratie aanmaken

Maak een nieuwe migratie aan om de foreign key toe te voegen aan de `bars` tabel (bestaande migraties blijven ongewijzigd).

```bash
php artisan make:migration add_user_id_to_bars_table --table=bars
```

Vul de migratie als volgt in:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::table('bars', function (Blueprint $table) {
            $table->foreignId('user_id')
                  ->constrained()
                  ->onUpdate('cascade')
                  ->onDelete('cascade');
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::table('bars', function (Blueprint $table) {
            $table->dropForeign(['user_id']);
            $table->dropColumn('user_id');
        });
    }
};
```

---

## Stap 2: Model relaties toevoegen

### Bar model (inverse relatie: `belongsTo`)
fillable aanpassen: user_id toegevoegd
belongsto toegevoegd
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Bar extends Model
{
    use HasFactory;

    protected $fillable = ['name', 'waldo', 'grault', 'user_id'];

    /**
     * Get the user that owns the bar.
     */
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
```

### User model (`hasMany` relatie)

```php
// ... existing code ...
use Illuminate\Database\Eloquent\Relations\HasMany;

class User extends Authenticatable
{
    // ... existing code ...

    /**
     * Get all bars for this user.
     */
    public function bars(): HasMany
    {
        return $this->hasMany(Bar::class);
    }
}
```

---

## Stap 3: Factory aanpassen

```php
<?php

namespace Database\Factories;

use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

class BarFactory extends Factory
{
    public function definition(): array
    {
        return [
            'name'    => fake()->word(),
            'waldo'   => fake()->sentence(),
            'grault'  => fake()->randomFloat(2, 1, 5),
            'user_id' => User::factory(),
        ];
    }
}
```

---

## Stap 4: Seeder aanpassen

```php
<?php

namespace Database\Seeders;

use App\Models\Bar;
use App\Models\User;
use Illuminate\Database\Seeder;

class BarSeeder extends Seeder
{
    public function run(): void
    {
        // Koppel bars aan bestaande users, of maak nieuwe aan
        $users = User::all();

        if ($users->isEmpty()) {
            Bar::factory()->count(10)->create();
        } else {
            foreach ($users as $user) {
                Bar::factory()->count(2)->create(['user_id' => $user->id]);
            }
        }
    }
}
```

---

## Stap 5: Controller aanpassen
<html><body><p>Hier is een overzicht van alle wijzigingen in de : <code codespanviewextension_processed="true">BarController</code></p>

Methode | Wijziging
-- | --
index() | Bar::all() → Bar::with('user')->get() (eager loading om N+1 probleem te voorkomen)
create() | User::all() meegeven aan de view voor de dropdown
store() | `'user_id' => 'required
edit() | User::all() meegeven aan de view voor de dropdown
update() | `'user_id' => 'required


<p>En bovenaan de file:</p>
<div style="background-color:#191a1c;color:#bcbec4">
 <pre style="font-family:'JetBrains Mono',monospace;font-size:10,5pt;"><span style="color:#cf8e6d;">use </span>App\Models\User;</pre>
</div>
</body></html>

```php
<?php

namespace App\Http\Controllers;

use App\Models\Bar;
use App\Models\User;
use Illuminate\Http\Request;

class BarController extends Controller
{
    public function index()
    {
        return view('bars.index', [
            'bars' => Bar::with('user')->get()
        ]);
    }

    public function create()
    {
        return view('bars.create', [
            'users' => User::all()
        ]);
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'name'    => 'required|string|max:255',
            'waldo'   => 'required|string|max:255',
            'grault'  => 'required|numeric',
            'user_id' => 'required|exists:users,id'
        ]);

        Bar::create($validated);

        return redirect('/bars');
    }

    public function show(Bar $bar)
    {
        return view('bars.show', [
            'bar' => $bar,
        ]);
    }

    public function edit(Bar $bar)
    {
        return view('bars.edit', [
            'bar'   => $bar,
            'users' => User::all()
        ]);
    }

    public function update(Request $request, Bar $bar)
    {
        $validated = $request->validate([
            'name'    => 'required|string|max:255',
            'waldo'   => 'required|string|max:255',
            'grault'  => 'required|numeric',
            'user_id' => 'required|exists:users,id'
        ]);

        $bar->update($validated);

        return redirect()->route('bars.show', $bar)
            ->with('success', "Bar $bar->id succesvol bijgewerkt.");
    }

    public function destroy(Bar $bar)
    {
        $bar->delete();
        return redirect()->route('bars.index')
            ->with('success', 'Item succesvol verwijderd.');
    }
}
```

---

## Stap 6: Views aanpassen

### Bar index - toon gebruikersnaam

```html
<!-- In je tabel header -->
<th>Eigenaar</th>

<!-- In je tabel body (@foreach ($bars as $bar)) -->
<td>{{ $bar->user->name }}</td>
```

### Bar create/edit - user selectie

Voor aanmaken:

```html
<!-- Voeg toe aan je formulier -->
<div class="field">
    <label class="label" for="user_id">Eigenaar</label>
    <div class="control">
        <div class="select">
            <select name="user_id" id="user_id" required>
                <option value="">Selecteer een gebruiker</option>
                @foreach ($users as $user)
                    <option value="{{ $user->id }}">{{ $user->name }}</option>
                @endforeach
            </select>
        </div>
    </div>
    @error('user_id')
        <p class="help is-danger">{{ $message }}</p>
    @enderror
</div>
```

Voor bewerken:

```html
<!-- Voeg toe aan je formulier -->
<div class="field">
    <label class="label" for="user_id">Eigenaar</label>
    <div class="control">
        <div class="select">
            <select name="user_id" id="user_id" required>
                @foreach ($users as $user)
                    <option value="{{ $user->id }}" {{ $bar->user_id == $user->id ? 'selected' : '' }}>
                        {{ $user->name }}
                    </option>
                @endforeach
            </select>
        </div>
    </div>
</div>
```

---

## Stap 7: Migratie uitvoeren

Voer onderstaande commando uit in je terminal:

```bash
php artisan migrate:fresh --seed
```

---

**Klaar!**
Je hebt nu een volledig werkende één-op-veel relatie met foreign key constraints, eager loading, en een gebruiksvriendelijke dropdown in de formulieren. 🎉