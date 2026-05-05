# 🏗️ Game Architecture Overview

This project uses a modular, prefab‑driven architecture to allow the client to build levels, enemies, pickups, and player interactions without writing code.

---

## 🔧 Core Systems
- Player System  
- Enemy System  
- Pickup System  
- Level System  
- Health & Damage System  
- Physics & Collision  
- Game Manager  

---

## 🧱 Prefab‑Driven Workflow
All gameplay elements are delivered as prefabs:
- Player prefab  
- Enemy prefab  
- Pickup prefabs  
- Platform prefabs  
- Hazard prefabs  

Each prefab exposes editable variables in the Unity Inspector.

---

## 🧩 Script Architecture
### Player
- PlayerInput  
- PlayerController  
- PlayerHealth  

### Enemies
- EnemyController  
- EnemyDamage  
- EnemyHealth  

### Pickups
- PickupBase  
- HealthPickup  
- CoinPickup  
- PowerupPickup  

---

## 📁 Recommended Folder Structure

```
/Assets
 ├── Scripts
 │    ├── Player
 │    ├── Enemies
 │    ├── Pickups
 │    ├── Systems
 │    └── Managers
 ├── Prefabs
 ├── Art
 ├── Audio
 ├── Scenes
 └── Documentation
```
