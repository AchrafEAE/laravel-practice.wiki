# User → Bar (One-to-Many Relationship)

This page documents the implementation of a one-to-many relationship between `User` and `Bar` in Laravel.

A user can own multiple bars.  
Each bar belongs to exactly one user.

---

## Step 1: Add user_id to bars table

Create a new migration. Existing migrations must not be modified.

```bash
php artisan make:migration add_user_id_to_bars_table --table=bars
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::table('bars', function (Blueprint $table) {
            $table->foreignId('user_id')
                  ->constrained()
                  ->onUpdate('cascade')
                  ->onDelete('cascade');
        });
    }

    public function down(): void
    {
        Schema::table('bars', function (Blueprint $table) {
            $table->dropForeign(['user_id']);
            $table->dropColumn('user_id');
        });
    }
};
# Step 2: Model relationships
Bar model
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Bar extends Model
{
    use HasFactory;

    protected $fillable = ['name', 'waldo', 'grault', 'user_id'];

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
## User model
use Illuminate\Database\Eloquent\Relations\HasMany;

class User extends Authenticatable
{
    public function bars(): HasMany
    {
        return $this->hasMany(Bar::class);
    }
}
## Step 3: Factory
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
## Step 4: Seeder
<?php

namespace Database\Seeders;

use App\Models\Bar;
use App\Models\User;
use Illuminate\Database\Seeder;

class BarSeeder extends Seeder
{
    public function run(): void
    {
        $users = User::all();

        if ($users->isEmpty()) {
            Bar::factory()->count(10)->create();
        } else {
            foreach ($users as $user) {
                Bar::factory()->count(2)->create([
                    'user_id' => $user->id
                ]);
            }
        }
    }
}
## Step 5: Controller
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

        return redirect()->route('bars.index');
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

        return redirect()->route('bars.show', $bar);
    }
}
## Step 6: Views
<!-- In je tabel header -->
<th>Eigenaar</th>

<!-- In je tabel body (@foreach ($bars as $bar)) -->
<td>{{ $bar->user->name }}</td>

