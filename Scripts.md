```🎮 Game Scripts Summary```

```🧙‍♂️ PLAYER SCRIPTS```

```PlayerMovement.cs```
```Purpose: Handles player movement and rotation```
```Controls: WASD/Arrow keys for movement, automatic rotation toward movement direction```
```Interacts with: PlayerAnimationController (sends movement data for animations)```

```PlayerHealth.cs (inherits from Health)```
```Purpose: Manages player health with invincibility frames```
```Features: Damage prevention during i-frames, visual flashing effect, game over trigger```
```Interacts with: GameManager (triggers game over), EnemyMovement (receives damage)```

```PlayerAutoAttack.cs```
```Purpose: Automatic spell casting system```
```Features: Targets nearest enemy, manages multiple spells with independent cooldowns, global attack speed/range modifiers```
```Interacts with: All spell prefabs (creates instances), Enemy tags (finds targets)```

```PlayerAnimationController.cs```
```Purpose: Controls character animations based on player input```
```Features: Blends between idle/walk/run states, sprint detection```
```Interacts with: PlayerMovement (reads input data)```

```PlayerHealthUI.cs```
```Purpose: Updates health bar display```
```Features: Auto-finds player health component, real-time UI updates```
```Interacts with: PlayerHealth (reads current health values)```

```🔥 SPELL SYSTEM```

```SpellProjectile.cs (Base Class)```
```Purpose: Base functionality for all projectiles```
```Features: Movement, collision detection, lifetime management```
```Extended by: SpellFireball, SpellFrozenOrb```

```SpellFireball.cs```
```Purpose: Fireball spell with area damage and burn effect```
```Stats: 0.8s base cooldown, 25% burn chance, 4m AOE radius```
```Interacts with: EnemyStatus (applies burn), EnemyHealth (deals damage)```

```SpellFrozenOrb.cs```
```Purpose: Ice spell with slow effect```
```Stats: 1.2s base cooldown, 30% slow chance, 3m AOE radius```
```Interacts with: EnemyStatus (applies slow), EnemyHealth (deals damage)```

```👾 ENEMY SYSTEM```

```EnemyHealth.cs (inherits from Health)```
```Purpose: Enemy-specific health and death handling```
```Features: Kill tracking, automatic destruction on death```
```Interacts with: ScoreManager (reports kills), all spells (receives damage)```

```EnemyMovement.cs```
```Purpose: AI chasing behavior```
```Features: Pathfinding toward player, collision-based damage```
```Interacts with: PlayerHealth (deals damage on collision), EnemyStatus (receives speed modifications)```

```EnemyStatus.cs```
```Purpose: Manages status effects on enemies```
```Features: Slow and burn effects with durations, effect stacking prevention```
```Interacts with: SpellFireball (receives burn), SpellFrozenOrb (receives slow), EnemyMovement (modifies speed)```

```EnemySpawner.cs```
```Purpose: Continuous enemy spawning system```
```Features: Wave-based spawning, distance-based positioning, random enemy selection```
```Interacts with: All enemy prefabs (creates instances)```

```🎯 GAME MANAGEMENT```

```GameManager.cs```
```Purpose: Overall game state management```
```Features: Game over handling, scene restarting, time control```
```Interacts with: PlayerHealth (receives death events), ScoreManager (coordinates game states)```

```ScoreManager.cs```
```Purpose: Tracks player performance```
```Features: Time survival timer, kill counter, UI updates```
```Interacts with: EnemyHealth (receives kill events), GameManager (pauses/resets)```

```CameraFollow.cs```
```Purpose: Smooth camera tracking```
```Features: Offset positioning, look-at targeting, smooth movement```
```Interacts with: Player transform (follows position)```

```🌍 ENVIRONMENT```

```VariedGroundGenerator.cs```
```Purpose: Procedural ground creation```
```Features: Grid-based plane generation, material variation system```
```Interacts with: Ground materials (applies textures)```

```🔗 KEY INTERACTION FLOW```

```Player Movement → Animation Controller → Visual feedback ```
```Enemy Spawner → Enemy Movement → Player Health (damage)```
```Player AutoAttack → Spell Creation → Enemy Health/Status → Score Manager```
```Player Health → Game Manager → Scene restart```
