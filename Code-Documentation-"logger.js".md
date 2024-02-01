# Logger Module Documentation

This documentation details the functionalities and usage of the `logger.js` script. This script sets up a logging mechanism for the application using Winston, a versatile logging library for Node.js.

## Overview

The `logger.js` script provides a function to create a configured logger using Winston. The logger writes logs to both the console and files, facilitating effective debugging and monitoring.

## Functionality

### `createLogger(modulePath)`

Creates and configures a Winston logger for a specific module.

- **Parameters**:
  - `modulePath`: `string` - The file path of the module that requires logging.
- **Returns**: `winston.Logger` - A Winston logger instance configured for the module.

#### Features

- **Directory Structure**: Logs are stored in a directory named after the script file using the logger, under the 'logs' directory.
- **Log Files**:
  - `error.log`: Contains logs of 'error' level.
  - `combined.log`: Contains all logs of the application.
- **Formats**:
  - **Console**: Logs on the console are colorized with timestamps.
  - **File**: Logs in files include timestamps.

#### Implementation Details

1. **Log Directory Creation**: The function checks if the log directory exists and creates it if not.
2. **Format Definition**: Separate formats are defined for console and file logging.
3. **Logger Configuration**: The logger is configured with different transports for the console and log files.

## Usage

To use the logger in a module, import `createLogger` and pass the `__filename` global variable to create a logger instance for that module.

```javascript
const createLogger = require('./logger');
const logger = createLogger(__filename);

// Example usage
logger.info('Informational message');
logger.error('Error message');
```

## Conclusion

The `logger.js` script provides a centralized and standardized way to handle logging across different modules of the application. The use of Winston ensures flexibility and robustness in logging.