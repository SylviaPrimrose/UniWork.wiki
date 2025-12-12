My code contains the full game logic for a Space-Invaders–style shooter built with **Pygame**. It is responsible for:

* Initialising the screen and frame timing
* Managing the player, bullets, and barriers
* Spawning and animating enemy waves
* Handling collision, health, and lives
* Implementing win / lose screens 

`game.py.py` is used as a separate file to show how this game core integrates with other code in the project, but the core mechanics and systems are all implemented inside `Serenitys code` inside the induvial code file.. 

---

# Core Systems

## Invader & Wave System

### Alien sprite loading & animation

Images are loaded as **animatable frames**:

```python
alien1_frames = load_alien_frames(".../alien1_", 4, (32, 32))
alien2_frames = load_alien_frames(".../alien2_", 4, (32, 32))
alien3_frames = load_alien_frames(".../alien3_", 4, (48, 48))
```

A helper `make_red_frames()` creates tinted red versions of each animation frame, used to show a **damage flash** when enemies are hit.

### `Invader` class

The `Invader` class handles:

* Position (`x`, `y`)
* Animation frames
* Flash frames for **hit feedback**
* Health
* Updating animation and hitbox:

```python
class Invader:
    def __init__(self, x, y, frames, health=2, flash_frames=None, anim_speed=150):
        ...
        self.flash_hit_time = -1
        self.flash_duration = 100

    def update(self, current_time):
        # Cycle animation frames
        # Switch between normal frames and red "flash" frames
        # Keep rect in sync with position
```

When a bullet hits an invader:

* `inv.health` is reduced
* `flash_hit_time` records the hit so frames flash red briefly
* If `health <= 0`, the invader is removed and `invader_speed` increases slightly, making later stages faster.

---

### `InvaderBullet` class

Enemy bullets are represented by a simple rectangle:

```python
class InvaderBullet:
    def __init__(self, x, y, l, h, double_damage=False, color=None):
        self.double_damage = double_damage
        if color is None:
            if double_damage:
                color = (255, 255, 255)  # white
            else:
                color = (255, 0, 0)      # red
        self.color = color
        self.rect = pygame.Rect(self.x, self.y, self.l, self.h)

    def update(self):
        self.y += 5
        self.rect.topleft = (self.x, self.y)
```

* Normal bullets are **red**, single damage.
* Special bullets (Wave 2) are **white**, larger, and marked with `double_damage=True`.

Enemy bullets:

* Are spawned randomly from existing invaders using cooldown timers and `random.choice`
* Move downward and are removed off-screen
* Can interact with barriers and the player

---

## Wave Logic

The game uses `current_wave` to track progression and adjusts movement and difficulty accordingly.

### Wave 1 – Classic Row March

* A grid of invaders is created using `cols` and `rows`
* `get_invaders_by_row()` groups invaders into rows
* Movement pattern:

  * One row moves horizontally at a time (`current_row` cycles)
  * When a row hits the screen edge:

    * Direction reverses
    * All rows move down by `invader_move_down`
* Clearing all invaders:

  * Calls `reset_player_for_new_wave()`
  * Sets `current_wave = 2`
  * Calls `spawn_wave_2()`

### Wave 2 – Zig-Zag Pattern & Extra Bullets

Wave 2 uses a state machine: `wave2_state` = `"down"`, `"side"`, `"up"`.

Pattern:

1. **Down:**
   All invaders move down by a small amount.
2. **Side:**
   Invaders move horizontally in `wave2_direction`.
   If they hit the edge:

   * Direction flips
   * Invaders also move further down
3. **Up:**
   Invaders move slightly up, then return to `"down"`.

Additional difficulty:

* Higher `invader_speed`
* Extra bullets:

  * Periodically spawn from random invaders
  * Mix of red normal bullets and white **double-damage** bullets with larger hitboxes

When Wave 2 is cleared:

* Player is reset again
* `spawn_wave_3()` creates the boss wave

### Wave 3 – Boss Wave

Wave 3 spawns a **single large Invader** in the centre-top of the screen:

```python
alien_w = alien3_frames[0].get_width()
boss_x = SCREEN_WIDTH // 2 - alien_w // 2
boss_y = 40
```

* The boss has high health (`health=20`)
* Movement:

  * Moves downward by `wave3_speed`
  * Interacts with barriers via `get_barrier_info()`:

    * If barriers remain:

      * When it reaches the top of a barrier, that barrier is removed and the boss resets to the top (`y = 40`)
    * If no barriers remain:

      * If it reaches near the bottom of the screen, the player **loses**

If the boss is defeated (invaders list becomes empty):

* `game_state` is set to `"win"` and the win screen is shown.

---

## Barrier & Row Interaction

For waves 1 and 2, invader contact with barriers has an additional effect:

* When an invader overlaps the top of the barrier:

  * The first remaining barrier is removed
  * All invaders in the **same horizontal row** (matching `centery` within a threshold) are also removed

This creates a risk–reward dynamic: if invaders get too low, you lose both barrier protection and an entire row of enemies, accelerating wave clearing but at the cost of defence.

---

## Game States & UI

`game_state` controls which screen is active:

* `"playing"`
  Runs the game logic, draws HUD, handles input.
* `"game_over"`
  Shows a **Lose Screen**:

  * `"You loose!"`
  * Displays final wave reached (`Wave x/3`)
  * Options:

    * `1. Try Again` → calls `reset_full_game()` and returns to `"playing"`
    * `2. Quit` → exits
* `"win"`
  Shows a **Win Screen**:

  * `"You Win!"`
  * `"Congrats on defeating the boss!"`
  * Options:

    * `1. Restart` → `reset_full_game()`, back to `"playing"`
    * `2. Quit` → exits

Clickable options are implemented using `Rect` objects for the text and `MOUSEBUTTONDOWN` events that check `collidepoint()`.

---

## Reset & Reuse Functions

Two helper functions handle resetting state:

* `reset_player_for_new_wave()`
  Used between waves:

  * Resets player lives, flags, bullets, and position
* `reset_full_game()`
  Used from the Lose/Win screens:

  * Resets player
  * Rebuilds barriers
  * Recreates the full Wave 1 invader grid
  * Resets movement variables, wave counters, and timers

These functions centralise state initialisation so new modes or menus can reuse them without duplicating logic. 
