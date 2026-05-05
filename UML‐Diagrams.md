# 📊 UML Diagrams

Below are the UML diagrams for the core systems in the platformer project.  
All diagrams are formatted using monospaced ASCII so they render correctly in GitHub.

---

## **Player System UML**

```
+-------------------+
|   PlayerInput     |
+-------------------+
| +ReadInput()      |
| +MoveInput        |
| +JumpInput        |
+---------+---------+
          |
          v
+-------------------+
| PlayerController  |
+-------------------+
| +Move()           |
| +Jump()           |
| +ApplyGravity()   |
| +UpdateAnimation()|
+---------+---------+
          |
          v
+-------------------+
|  PlayerHealth     |
+-------------------+
| +TakeDamage()     |
| +Die()            |
+-------------------+
```

---

## **Enemy System UML**

```
+-------------------+
| EnemyController   |
+-------------------+
| +Patrol()         |
| +DetectEdges()    |
| +Flip()           |
+---------+---------+
          |
          v
+-------------------+
| EnemyDamage       |
+-------------------+
| +OnCollision()    |
+-------------------+
```

---

## **Pickup System UML**

```
+-------------------+
|   PickupBase      |
+-------------------+
| +OnTriggerEnter() |
| +ApplyEffect()    |
+---------+---------+
          |
          +------------------------------+
          |                              |
          v                              v
+-------------------+        +-------------------+
|  HealthPickup     |        |   CoinPickup      |
+-------------------+        +-------------------+
| +ApplyEffect()    |        | +ApplyEffect()    |
+-------------------+        +-------------------+
```

---
