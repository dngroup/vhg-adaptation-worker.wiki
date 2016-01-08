## Level 1 (4 hours)
````
 +--------+   H    +---------+    H     +-----------+
 |Adapted +-------->         +--------> |  |  |  |  |
 |Video   |   S    | RabbitMQ|          |Hard-Worker|
 |Frontend+-------->         +---+      |  |  |  |  |
 +--------+        +---------+   |      +-----------+
                                 |
                                 |
                                 | S    +-----+
                                 +------>     +-+
                                        | Soft----+
                                        +--Worker |
                                          +-----+ |
                                            +-----+
````
Adapted video fronted push on "H" (Hard) workflow until have less than N message on the queue RabbitMQ
if we have N message for hard workflow, send to soft workflow