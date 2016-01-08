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
Adapted video fronted :
 - push on **H**ard workflow until have less than N message on the queue RabbitMQ
 - if we have N message for **H**ard workflow, send to **S**oft workflow

## Level 2 (8 hours)
````

 +--------+  Re    +---------+    H     +-----------+
 |Adapted +-------->         +--------> |  +  +  +  |
 |Video   |        | RabbitMQ|          |Hard+Worker|
 |Frontend|        |         +---+      |  +  +  +  |
 +--------+        +----^--^-+   |      +-----------+
                    |   |  |     |
                  Re|   |H |S    |
                    |   |  |     | S    +-----+
                    v   |  |     +------>     +-+
                  +-----------+         | Soft+---+
                  |   Load    |         +-+Worker |
                  | Balancer  |           +-----+ |
                  +-----------+             +-----+


````
Adapted video fronted :
 - send transcode order to **Re**quest queue
Load balancer:
-  can send original video to swift and push on **H**ard workflow until have less than N message on the queue RabbitMQ 
- if we have N message for hard workflow, send to **S**oft workflow