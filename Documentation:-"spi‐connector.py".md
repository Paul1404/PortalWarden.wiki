# RFID Reader Python Script Documentation

This document outlines the functionalities and structure of the Python script used for RFID reading and logging.

## Overview

The script is designed to read RFID tags using an MFRC522 reader on a Raspberry Pi. It performs database operations for logging and validating RFID tags and includes structured logging and graceful shutdown handling.

## Key Components

### Logging Configuration

The script uses Python's `logging` module to log information and errors. It supports logging to both console and file, determined by an environment variable.

```python
def configure_logging():
    # Configuration logic
```

### DatabaseManager Class

Handles database operations using `psycopg2`.

#### Methods

* `insert_log(rfid_id)`: Inserts a log entry for an RFID read event.
* `check_validity(rfid_id)`: Checks if the RFID tag is valid by comparing with database records.

### RFIDReader Class

Handles the RFID reading process.

#### Methods

* `read_rfid()`: Reads an RFID tag and logs its validity status.
* `close()`: Cleans up GPIO resources.

### Helper Functions

* `turn_on_led(pin)`: Activates the LED connected to the specified GPIO pin.
* `turn_off_led(pin)`: Deactivates the LED connected to the specified GPIO pin.

### Signal Handling for Graceful Shutdown

Listens for `SIGINT` and `SIGTERM` signals to gracefully shut down the application.

```python
def signal_handler(sig, frame):
    # Shutdown logic
```

### Main Execution

The script enters a loop to continuously read RFID tags until interrupted.

```python
if __name__ == "__main__":
    # Main execution logic
```

## Usage

Run the script on a Raspberry Pi connected to an MFRC522 RFID reader. The script requires environment variables for database configuration and GPIO pin settings.

```bash
python3 script_name.py
```

## Conclusion

This script provides a solution for reading RFID tags, validating them against a database, and logging the activity. It is designed to be run on a Raspberry Pi with an attached MFRC522 RFID reader.