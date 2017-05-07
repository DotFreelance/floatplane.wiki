<br>

*As written after tech decisions and proof of concept prototype has been created, as of v0.1.0-prototype.*

### General Plan

- A frog you can control.
  - Move around the map, "attack" with tongue to eat an insect.
  - Game ends when you are hit by a wasp or eat a wasp.
- Insects spawn randomly and fly around randomly.
- Points are awarded for successfully eating non-harmful insects.
- The back-end server maintains a scoreboard of high scores.

### Tech Decisions

1. [**Node.js:**](https://nodejs.org/en/) chosen because it is a requirement. In future, may choose to develop over socket.io for real-time communication.

2. [**Express:**](https://expressjs.com) Express is the ideal framework for server data. Most of the game is designed to work with WebGL or canvas client-side, but the server-side application will be handled by Express.

3. [**WebGL:**](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API) The best way to render quickly in modern browsers.

4. [**Pixi.js:**](http://www.pixijs.com/) A framework to build on WebGL. Makes it easy to build a 2D sprite game. Also falls back to plain Canvas in the event the browser doesn't support WebGL.

### Desired Features

### Potential Challenges