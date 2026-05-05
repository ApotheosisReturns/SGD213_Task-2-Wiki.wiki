# 📊 UML Diagrams

''
## Player System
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
''

''
## Enemy System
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
''

''
## Pickup System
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
''