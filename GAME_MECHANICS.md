# 🎮 Game Mechanics - Motion 3D World

---

## 📋 תוכן עניינים

1. [תנועה וקנטרול](#תנועה-וקנטרול)
2. [מערכת הקרב](#מערכת-הקרב)
3. [Physics & Collision](#physics--collision)
4. [מערכת אויבים](#מערכת-אויבים)
5. [ניקוד וקומבו](#ניקוד-וקומבו)
6. [כלים ניידים](#כלים-ניידים)
7. [UI System](#ui-system)
8. [בעיות עיצוב](#בעיות-עיצוב)

---

## תנועה וקנטרול

### Input System

```
[Keyboard Input Handler]
  ├─ W: move_forward = true
  ├─ A: move_left = true
  ├─ S: move_backward = true
  ├─ D: move_right = true
  ├─ Space: jump = true
  ├─ Mouse: attack direction
  └─ E: rotate camera
```

### Movement Algorithm

```javascript
// Pseudocode

every frame:
  // 1. קרא קלטים
  forward_input = (W key pressed ? 1 : 0) + (S key pressed ? -1 : 0)
  right_input = (D key pressed ? 1 : 0) + (A key pressed ? -1 : 0)
  
  // 2. חשב כיוון תנועה
  target_vx = forward_input * cos(camera_angle) - right_input * sin(camera_angle)
  target_vz = forward_input * sin(camera_angle) + right_input * cos(camera_angle)
  
  // 3. החל תאוצה
  vx = vx * 0.9 + target_vx * 0.1  // Smoothing
  vz = vz * 0.9 + target_vz * 0.1
  
  // 4. עדכן מיקום
  player_x = player_x + vx
  player_z = player_z + vz
  
  // 5. תחום מפה
  if (player_x < -500): player_x = -500
  if (player_x > 500): player_x = 500
  if (player_z < -500): player_z = -500
  if (player_z > 500): player_z = 500
```

### Rotation System

```
camera_angle += 45° (כל לחיצת E)
ranges: 0°, 45°, 90°, 135°, 180°, 225°, 270°, 315°
```

---

## מערכת הקרב

### Attack System

```
[Player Attack]
  ↓
[Check Stamina >= 20]
  ├─ YES → Continue
  └─ NO → Cannot Attack
  ↓
[Calculate Attack]
  ├─ Base Damage = 10
  ├─ Distance Multiplier = 1.0 - (distance / max_distance)
  ├─ Combo Bonus = 1.0 + (current_combo * 0.1)
  └─ Final Damage = 10 * Distance * Combo
  ↓
[Reduce Stamina]
  └─ stamina -= 20
  ↓
[Update UI]
  └─ Show damage number floating text
```

### Stamina System

```
Max Stamina: 100
Recovery Rate: 5 per second (when not attacking)
Attack Cost: 20 per attack
Sprint Cost: 1 per frame

Current Stamina = 100 + (recovery_rate * delta_time) - (attack_cost * num_attacks)

When Stamina <= 0:
  - Cannot attack
  - Cannot sprint
  - Show "Out of Stamina" indicator
  - Stamina fills at 2x recovery rate (slow recharge)
```

### Health System

```
Max Health: 100
Take Damage: When hit by enemy
Damage Reduction: 

Armor Formula:
  final_damage = incoming_damage * (1 - (armor / 100))

Recovery:
  Only through healing items or special skills
  
When Health <= 0:
  - Player Dies
  - Game Over screen shows
  - Respawn at start location
```

---

## Physics & Collision

### Gravity System

```
gravity = -9.8 m/s²
terminal_velocity = -50

every frame:
  velocity_y += gravity * delta_time
  
  if velocity_y < terminal_velocity:
    velocity_y = terminal_velocity
  
  player_y += velocity_y * delta_time
  
  // Ground collision
  if player_y <= ground_level:
    player_y = ground_level
    velocity_y = 0
    is_jumping = false
```

### Jump Mechanics

```
when Space pressed:
  if is_grounded:
    velocity_y = jump_force (8 m/s)
    is_grounded = false
  else if can_double_jump:
    velocity_y = jump_force * 0.8
    can_double_jump = false

Jump Arc:
  - Time to peak = jump_force / gravity
  - Max height = (jump_force² / 2) / gravity
  - For jump_force=8: max_height = 3.27 units
```

### Collision Detection

```
Simple Sphere Collision:
  distance = sqrt((x1-x2)² + (y1-y2)² + (z1-z2)²)
  collision = distance < (radius1 + radius2)

Broad Phase (Optimization):
  - Only check objects within render_distance
  - Use grid-based spatial partitioning
  
Narrow Phase:
  - Per-frame collision checks
  - Resolve with simple pushback
```

---

## מערכת אויבים

### Enemy Types

#### 1. Goblin (ירוק)
```
Health: 20
Damage: 5
Speed: 2.5 units/sec
Detection Range: 150 units
Attack Range: 20 units
AI: Simple chase (no pathfinding)
Loot: 10 points, 5% item drop
```

#### 2. Orc (אדום)
```
Health: 50
Damage: 10
Speed: 1.8 units/sec
Detection Range: 200 units
Attack Range: 30 units
AI: Pathfinding (avoid obstacles)
Loot: 25 points, 15% item drop
```

#### 3. Knight (כסוף)
```
Health: 80
Damage: 15
Speed: 1.2 units/sec
Detection Range: 250 units
Attack Range: 40 units
Armor: 30%
AI: Tactical (predict player movement)
Loot: 50 points, 30% item drop
```

#### 4. Dragon (סגול)
```
Health: 200
Damage: 25
Speed: 1.5 units/sec
Detection Range: 400 units
Attack Range: 60 units
Special: Area damage (50 unit radius)
AI: Advanced (patrol, ambush, flee)
Loot: 150 points, Boss item guaranteed
```

### Enemy AI Logic

```
[Main Enemy Loop]
  ↓
[Is player in detection range?]
  ├─ NO → Patrol
  ├─ YES → Continue
  ↓
[Can attack player?]
  ├─ NO → Chase player
  ├─ YES → Continue
  ↓
[Decide: Attack or Move?]
  ├─ Random(1-10) <= 6 → Chase (6/10)
  ├─ Random(1-10) <= 9 → Attack (3/10)
  └─ Random(1-10) == 10 → Special (1/10)
  ↓
[Execute action]
  ↓
[Take damage?]
  ├─ YES → Flash red, knockback, update health
  └─ NO → Continue
  ↓
[Health <= 0?]
  ├─ YES → Die (remove, award points)
  └─ NO → Continue loop
```

### Enemy Spawning

```
Spawn Rate: 1 enemy every 3 seconds (at difficulty 1)
Max Enemies: 5 + (difficulty * 3)
Spawn Locations: Random around edges of map

Total spawns = base_spawns + (difficulty_level * spawn_multiplier)
```

---

## ניקוד וקומבו

### Scoring System

```
Base Points:
  Kill Goblin    = 10 points
  Kill Orc       = 25 points
  Kill Knight    = 50 points
  Kill Dragon    = 150 points

Combo Multipliers:
  x1 (0 combo)     = 1.0x
  x2 (2 combo)     = 1.5x
  x3 (3 combo)     = 2.0x
  x5 (5 combo)     = 2.5x
  x10 (10 combo)   = 5.0x
  x20 (20+ combo)  = 10.0x

Example:
  Kill Orc + 5x combo = 25 * 2.5 = 62.5 points
  Kill Dragon + 10x combo = 150 * 5.0 = 750 points
```

### Combo System

```
Combo Counter Logic:

when enemy_defeated:
  if time_since_last_kill < 3 seconds:
    current_combo += 1
  else:
    // Combo reset
    if current_combo > longest_combo:
      longest_combo = current_combo  // Update record
    current_combo = 1
    
  score += base_points * combo_multiplier(current_combo)

Display:
  Every hit: Show "HIT! +25 points [x3]"
  On combo: Show "COMBO x5!"
  On reset: Show "Combo ended: 7 kills!"
```

---

## כלים ניידים

### Item Types

| פריט | תיאור | דחיפות |
|------|-------|---------|
| Mana Potion | אתחול Stamina ל-100 | בינוני |
| Health Potion | אתחול Health ל-100 | גבוה |
| Speed Boots | x1.5 תנועה למשך 5 שניות | בינוני |
| Strength Amulet | x1.5 damage למשך 5 שניות | גבוה |
| Shield | Reduce incoming damage 30% | בינוני |

### Item System

```
when player_picks_up_item:
  switch item_type:
    case "health_potion":
      health = min(health + 50, 100)
    case "mana_potion":
      stamina = min(stamina + 50, 100)
    case "speed_boots":
      movement_speed *= 1.5
      set timer(5 seconds) to reset speed
    case "strength_amulet":
      damage_multiplier = 1.5
      set timer(5 seconds) to reset damage
    case "shield":
      armor += 30
      set timer(5 seconds) to reset armor
```

---

## UI System

### HUD Elements

```
Top-Left: Health Bar
  ├─ Label: "HP: 85/100"
  └─ Bar graphic (green → red gradient)

Top-Center: Stamina Bar
  ├─ Label: "Stamina: 60/100"
  └─ Bar graphic (blue gradient)

Top-Right: Score Display
  ├─ Label: "Score: 1,250"
  ├─ Kills: "Kills: 28"
  └─ Combo: "Combo: x5 [ACTIVE]"

Center: Crosshair
  ├─ Static crosshair for aiming
  └─ Color change on enemy detection

Bottom-Left: Minimap
  ├─ 100x100 pixel map
  ├─ Player (white dot)
  ├─ Enemies (red dots)
  └─ Items (yellow dots)

Bottom-Right: Controls Hint
  ├─ "WASD: Move"
  ├─ "Space: Jump"
  ├─ "Click: Attack"
  └─ "E: Rotate"
```

### Floating Text System

```
when damage_dealt:
  spawn floating_text(damage_amount, position)
  animate floating_text upward over 1 second
  fade out during animation

Colors:
  Red: Damage taken
  Yellow: Normal damage
  Orange: Critical hit (1.5x+)
  Green: Healing
  Blue: Stamina recovery
```

---

## בעיות עיצוב

### Known Issues & Solutions

#### 1. Performance Lag
```
Problem: Game lags when >10 enemies on screen
Solution: 
  - Implement LOD (Level of Detail)
  - Cull off-screen objects
  - Use object pooling
```

#### 2. Clipping Through Walls
```
Problem: Player can sometimes walk through obstacles
Solution:
  - Improve collision detection
  - Add swept collision (predict future position)
  - Use multiple collision spheres per body
```

#### 3. Ai Pathing Issues
```
Problem: Enemies get stuck on corners
Solution:
  - Implement A* pathfinding
  - Add waypoint system
  - Improve obstacle avoidance
```

#### 4. Cloud Variable Delays
```
Problem: Data takes time to sync
Solution:
  - Cache cloud variables locally
  - Only update on important changes
  - Use throttling (max 1 update/sec)
```

---

## 🎮 Full Game Loop Pseudocode

```javascript
// Main Game Loop (60 FPS)

init():
  // Load cloud variables
  player_kills = cloud["player_total_kills"]
  player_score = cloud["player_total_score"]
  
  // Initialize systems
  init_world()
  init_player()
  init_enemies()
  init_ui()

game_loop():
  while game_running:
    // Input
    handle_keyboard_input()
    handle_mouse_input()
    
    // Update
    update_player()
    update_camera()
    update_enemies()
    update_particles()
    update_ui()
    check_collisions()
    
    // Physics
    apply_gravity()
    integrate_physics()
    
    // Render
    clear_screen()
    render_3d_world()  // Convert 3D → 2D perspective
    render_ui()
    
    // Timing
    wait_for_frame(16.67ms)  // 60 FPS
    
    // End game check
    if player_health <= 0:
      game_over()

game_over():
  // Save stats
  cloud["player_total_kills"] += kills_this_session
  cloud["player_total_score"] += score_this_session
  cloud["playtime_seconds"] += session_duration
  
  show_game_over_screen()
  wait_for_restart()
```

---

**זהו המערכת המלאה של המשחק!** 🎮⚔️✨
