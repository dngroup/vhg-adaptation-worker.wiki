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

## Level 2 (+4 hours)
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
                  |           |         +-+Worker |
                  | scheduler |           +-----+ |
                  +-----------+             +-----+


````
Adapted video fronted :

 - send transcode order to **Re**quest queue

Scheduler:

-  can send original video to swift and push on **H**ard workflow until have less than N message on the queue RabbitMQ 
- if we have N message for hard workflow, send to **S**oft workflow

## Level 2* (+8 hours)

Adapted video fronted :

 - send transcode order to **Re**quest queue

Scheduler:

-  can send original video to swift and push on **H**ard workflow until have less than N message on the queue RabbitMQ 
- if we have N message for hard workflow, send to **S**oft workflow
-  **Worker not need to download the video from cdn again**

## Level 3 (+40 hours) (Best effort)
````

                                    Stat
                         +------------------------------+
                         |  +----------------+          |
                         |  |                |          |
  +--------+  Re    +----v--v-+    H     +-----------+  |
  |Adapted +-------->         +--------> |  +  +  +  |  |
  |Video   |        | RabbitMQ|          |Hard+Worker|  |
  |Frontend|     +--+         +---+      |  +  +  +  |  |
  +--------+     |  +----^--^-+   |      +-----------+  |
                S|     | |  |     |                     |
                t|   Re| |H |S    |                     |
                a|     | |  |     | S    +-----+        |
                t|     v |  |     +------>     +-+      |
                 | +-----------+         | Soft+---+    |
                 | |           |         +-+Worker +----+
                 +-> scheduler |           +-----+ |
                   +-----------+             +-----+


````
Adapted video fronted :

 - send transcode order to **Re**quest queue

Worker : 

 - Send stat about time to transcode for build a table like that

| time to encode by seconde | Hard H264 | Soft H264 | Hard H265 | Soft H265 |
|:-------------------------:|-----------|-----------|-----------|-----------|
|           2160p           | 1         | 10        | 2         | 20        |
|           1440p           | 0,8       | 7         | 1,5       | 15        |
|           1080p           | 0,5       | 5         | 1         | 10        |
|            720p           | 0,3       | 3         | 0,5       | 7         |
|            480p           | 0,2       | 2         | 0,5       | 3         |
|            360p           | 0,2       | 1         | 0,5       | 2         |
|            220p           | 0,2       | 0,5       | 0,5       | 1         |

Scheduler:

- can calculate the time to encode video and knows if is more quicker to wait a hard worker or no.

## Level 4 (+20 hours) 
````

                                    Stat
                         +------------------------------+
                         |  +----------------+          |
                         |  |                |          |
  +--------+  Re    +----v--v-+    H     +-----------+  |
  |Adapted +-------->         +--------> |  +  +  +  |  |
  |Video   |        | RabbitMQ|          |Hard+Worker|  |
  |Frontend|     +--+         +---+      |  +  +  +  |  |
  +--------+     |  +----^--^-+   |      +-----------+  |
                S|     | |  |     |                     |
                t|   Re| |H |S    |                     |
                a|     | |  |     | S    +-----+        |
                t|     v |  |     +------>     +-+      |
                 | +-----------+         | Soft+---+    |
                 | |           |         +-+Worker +----+
                 +-> scheduler |           +-----+ |
                   +-----------+             +-----+


````
Adapted video fronted :

 - send transcode order to **Re**quest queue with a priorities or time

scheduler : 

 - sorts the queue with this value
 

## option

Adapted video fronted :

 - send transcode order to **Re**quest queue with a priorities or time for each quality. 
