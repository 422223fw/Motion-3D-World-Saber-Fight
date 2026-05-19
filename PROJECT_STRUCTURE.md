# Project Structure 📐

## קבצים בפרויקט

### 1. `Motion-3D-World-Saber-Fight.sb3` 🎮
קובץ Scratch הראשי עם כל המערכות

### 2. `game-logic.txt` 📝
תיעוד של כל בלוקי הקוד הלוגיים

### 3. `cloud-variables.txt` ☁️
רשימת כל 10 משתני הענן

---

## מערכות עיקריות 🔧

### 1. **3D Engine** 🎯
- חישובי עומק (Z-buffer)
- Perspective Projection
- Camera System

### 2. **Physics Engine** ⚙️
- תנועה חלקה
- קפיצה וכבידה
- Collision Detection

### 3. **Combat System** ⚔️
- מערכת Stamina
- מערכת Health
- Damage Calculation

### 4. **World System** 🌍
- Terrain Generation
- NPC Enemies
- Environmental Objects

### 5. **UI System** 🎨
- Health Bar
- Stamina Bar
- Inventory
- Score Display

---

## זרימת המשחק 🎮

```
[Start] 
  ↓
[Initialize World] → Load 10 Cloud Variables
  ↓
[Main Game Loop]
  ├─ Update Player Position (WASD)
  ├─ Update Camera (3D Perspective)
  ├─ Update Enemies
  ├─ Handle Combat Input
  ├─ Update Physics
  ├─ Render 2D Projection
  └─ Update UI
  ↓
[Game Over / End] → Save to Cloud Variables
```

---

## Sprite Management 👾

### Player Sprite
- Position: (x, y, z)
- Health: 100
- Stamina: 100
- Rotation: Facing Direction
- Weapon: Saber

### Enemy Sprites
- Random positions in 3D world
- AI pathfinding
- Combat response
- Knockback system

### World Objects
- Terrain elements
- Obstacles
- Decorative items
- Interactive elements

---

## Lists & Variables 📋

### Core Lists
```
my_world_grid[] - מפת העולם
terrain_data[] - נתוני טרין
enemy_list[] - רשימת אויבים
particle_system[] - אפקטים
```

### Core Variables
```
player_x, player_y, player_z
camera_x, camera_y, camera_z
screen_width = 480
screen_height = 360
frame_rate = 60
```

---

## טיפים לאופטימיזציה 🚀

1. **Cull Off-Screen Objects** - אל תציר מה שלא רואים
2. **Level of Detail (LOD)** - גרעין פשוט לרחוק
3. **Object Pooling** - שימוש חוזר בספריטים
4. **Efficient Collision** - רק בדוק סמוכים

---

**זהו תכנון שלם של מנוע 3D מקצועי ב-Scratch!** 🎮⚔️
