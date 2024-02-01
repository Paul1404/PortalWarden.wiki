# App.js Script Documentation

This documentation outlines the functionalities and structure of the `app.js` script in a Node.js application. This script initializes and runs a server that handles various tasks related to RFID data processing and server management.

## Overview

The `app.js` script initializes a Node.js server, configures necessary middleware, sets up route handlers, and handles graceful shutdowns. The server interacts with a Python script for RFID data processing and uses Prisma for database interactions.

## Key Components

### Environment Variables

The script uses environment variables to specify the paths for the Python script (`PYTHON_SCRIPT`) and the server script (`SERVER_SCRIPT`).

```javascript
const PYTHON_SCRIPT = process.env.PYTHON_SCRIPT || 'spi-connector.py';
const SERVER_SCRIPT = process.env.SERVER_SCRIPT || 'webserver.js';
```

### Server Initialization and Child Process Handling

#### `startServer()`

Starts the Node.js server using a child process and logs the output for debugging purposes.

#### `runPythonScript()`

Executes a Python script in a child process to read RFID data and logs the output.

### Key Listener for Graceful Shutdown

#### `setupKeypressListener()`

Sets up a keypress listener to detect Ctrl+X key combination for initiating a graceful shutdown of the application.

### Graceful Shutdown Handling

#### `gracefulShutdown()`

Handles the graceful shutdown of the application by closing the database connection and exiting the process.

### Signal Handlers for Graceful Shutdown

#### `setupSignalHandlers()`

Sets up signal handlers to listen for system signals (`SIGINT` and `SIGTERM`) for a graceful shutdown.

### Main Function

#### `main()`

The main function of the application. It establishes a database connection, starts the server, runs the Python script, and sets up listeners for keypress events and system signals.

## Running the Script

To start the application, run the `app.js` script using Node.js:

```bash
node app.js
```

## Conclusion

This documentation provides an overview of the `app.js` script's functionalities and structure. For detailed information, refer to the source code and inline comments.