# Web Server Documentation

This documentation provides an overview of the `webserver.js` script used in our Node.js application. This server handles various functionalities including user authentication, RFID tag management, and session handling.

## Overview

The `webserver.js` script is a Node.js application that uses Express.js for creating a web server. It incorporates several modules like `passport` for authentication, `express-session` for session management, and `argon2` for secure password hashing. The server is configured to run over HTTPS.

## Key Components

### HTTPS Server Setup

The server uses HTTPS for secure communication. The SSL/TLS certificates are read from the `ssl` directory and used to create an HTTPS server.

```javascript
const https = require('https');
// ...
const privateKey = fs.readFileSync(path.join(__dirname, 'ssl', 'key.pem'), 'utf8');
const certificate = fs.readFileSync(path.join(__dirname, 'ssl', 'cert.pem'), 'utf8');
const credentials = { key: privateKey, cert: certificate };
httpsServer = https.createServer(credentials, app);
```

### Express Application Setup

The Express application is set up to parse JSON and URL-encoded bodies, serve static files, and handle CORS.

```javascript
const express = require('express');
const cors = require('cors');
// ...
app.use(express.urlencoded({ extended: true }));
app.use(cors());
app.use(express.json());
app.use(express.static('public'));
```

### Session Management

Sessions are managed using `express-session`. A session secret is generated if not present in the `.env` file.

```javascript
app.use(expressSession({
    secret: process.env.SESSION_SECRET,
    // ...
}));
```

### User Authentication

Passport.js is used for user authentication with a local strategy. It involves verifying user credentials against the database.

```javascript
passport.use(new LocalStrategy(
    async (username, password, done) => {
        // Authentication logic
    }
));
```

### Route Handlers

The server defines various routes for handling login, logout, and CRUD operations related to RFID tags and users.

```javascript
app.get('/', ensureAuthenticated, (req, res) => {
    // ...
});
// ... Other routes
```

### Graceful Shutdown

A keypress listener is set up to handle Ctrl+X for gracefully shutting down the server and disconnecting from the database.

```javascript
function setupKeypressListener(db, server) {
    // ...
}
```

### Main Function

The `main` function is the entry point of the script. It sets up the HTTPS server and the keypress listener.

```javascript
async function main() {
    // ...
}
```

## Running the Server

To start the server, run the script using Node.js:

```bash
node webserver.js
```

The server listens on port 3000 and can be accessed via `https://localhost:3000`.

* * *

This documentation provides a high-level overview of the `webserver.js` script functionalities. For detailed information, refer to the source code and inline comments.