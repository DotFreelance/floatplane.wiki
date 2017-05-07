<br>

*Written after tech decisions and proof of concept prototype have been created, as of v0.1.0-prototype.*

### General Plan

- A frog you can control.
  - Move around the map, "attack" with tongue to eat an insect.
  - Game ends when you are hit by a wasp or eat a wasp.
- Insects spawn randomly and fly around randomly.
- Points are awarded for successfully eating non-harmful insects.
- The back-end server maintains a scoreboard of high scores.

### Tech Decisions

1. [**Node.js:**](https://nodejs.org/en/) chosen because it is a requirement. In future, may choose to develop over socket.io for real-time communication.

1. [**Express:**](https://expressjs.com) Express is the ideal framework for server data. Most of the game is designed to work with WebGL or canvas client-side, but the server-side application will be handled by Express.

1. [**WebGL:**](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API) The best way to render quickly in modern browsers.

1. [**Pixi.js:**](http://www.pixijs.com/) A framework to build on WebGL. Makes it easy to build a 2D sprite game. Also falls back to plain Canvas in the event the browser doesn't support WebGL.

1. [MongoDB](https://www.mongodb.com)/[CassandraDB](http://cassandra.apache.org): As a pure storage medium for JSON, this suits us. We don't need much if anything for relational structure.

### Desired Features

1. Moving player, ARROW KEY or WASD control. Rotation to match direction.
    - Constraint to within play area.
    - Tongue attacking, limited range. Hit-scan or projectile? (Apply hit detection.)

1. Custom or freely available sprites for `frog`, `low-points insect`, `high-points insect`, and `danger insect`.

1. Interesting backdrop for game field.

1. Spawn-able insects.
    - Primitive AI control.

1. Score system.

1. High score tracking.
    - Entry of username for high scores.

1. Sprite animation.

### Potential Challenges

