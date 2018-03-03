This project is split into separate applications that communicate with each other. The exact configuration of applications is different for each submarine/robot. However, the generic layout is as follows.

### Communication Diagram

```
                                    +--------------------------+
                                    |Web Browser               |
                                    |                          |
                         +----------+   Web App (JavaScript)   |
                         |          |                          |
                         | +--------+                          |
                         | |        +--------------+-----------+
+------+    +------+     | |                       |
|Camera|    |Camera|     | |                       |
+-----++    +---+--+     | |                       |
      |         |        | |     +----------------------------------+
     ++---------+-----+  | |     |Raspberry PI     |                |
     |Raspberry PI    +--+ |     |                 |                |
     |                |    |     |  +--------------+-------------+  |
     |  Vision (C++)  |    |     |  |                            |  |
     |                +-------+  |  |     Agent (Javascript)     |  |
     +----------------+    |  |  |  |                            |  |
                           |  |  |  +--------------+-------------+  |
     +----------------+    |  |  |                 |                |
     |Raspberry PI    +----+  |  |  +--------------+-------------+  |
     |                |       +-----+                            |  |
     |  Vision (C++)  |          |  |        System (C++)        |  |
     |                +-------------+                            |  |       +------+
     ++---------+-----+          |  +----+------------------+----+  |   +---+Sensor|
      |         |                |       |                  |       |   |   +------+
+-----++    +---+--+             +----------------------------------+   |
|Camera|    |Camera|                     |                  |           |    +-----+
+------+    +------+        +------------+-------+   +------+-----------+-+  |Motor|
                            |Arduino             |   |Arduino             +--------+
                            |                    |   |                    |
              +----------+  |  Controller (C++)  |   |  Controller (C++)  |  +-----+
              |Hydrophone+--+                    |   |                    +--+Motor|
              +----------+  ++-------+---------+-+   +----+-------+------++  +-----+
                             |       |         |          |       |      |
                  +----------+  +----+-----+  ++-----+  +-+-+  +--+--+  ++----+
                  |Hydrophone|  |Hydrophone|  |Sensor|  |IMU|  |Motor|  |Motor|
                  +----------+  +----------+  +------+  +---+  +-----+  +-----+
```

## Applications
Each application is very minimal, and are built from the components found in the util libraries.

### System
The system application provides a group of subsystems that describe the parts of a robot. Each subsystem (e.g. arm, wheels, camera) is represented as an object with methods that represent all the actions that can be performed by the subsystem. Some subsystems allow low-level control of hardware. Others allow only high-level control. However, most subsystems are a mix of both.

### Agent
The agent application uses the interface provided by the system application to accomplish tasks. 

### Vision

### Controller

### Web App