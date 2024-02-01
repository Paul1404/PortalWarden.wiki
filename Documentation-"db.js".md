# Database Class Documentation

This documentation outlines the functionalities of the `Database` class in the `db.js` script. This class handles database operations related to RFID and user management using Prisma as an ORM (Object-Relational Mapping) and Argon2 for secure hashing.

## Class Overview

The `Database` class encapsulates methods for interacting with the database, including operations for managing RFID tags, users, and RFID log entries.

## Constructor

### `constructor()`

Initializes a new instance of the `Database` class.

- **Parameters**: None
- **Functionality**: Sets the maximum number of users allowed from the environment variable `MAX_USERS`. Initializes logger information.

## Methods

### `async insertRfidTag(tagUid, username)`

Inserts an RFID tag into the database after hashing it.

- **Parameters**:
  - `tagUid`: `string` - The unique identifier of the RFID tag.
  - `username`: `string` - The username associated with the RFID tag.
- **Returns**: `Promise<Object>` - The newly created RFID tag record.
- **Throws**: `Error` - If an error occurs during the database operation.

### `async removeRfidTag(tagUid)`

Removes an RFID tag from the database.

- **Parameters**:
  - `tagUid`: `string` - The unique identifier of the RFID tag to be removed.
- **Throws**: `Error` - If the tag is not found or a database error occurs.

### `async addUser(username, password)`

Adds a new user to the database after hashing their password.

- **Parameters**:
  - `username`: `string` - The username for the new user.
  - `password`: `string` - The password for the new user.
- **Returns**: `Promise<Object>` - The newly created user record.
- **Throws**: `Error` - If the username already exists or a database error occurs.

### `async getUserCount()`

Counts the number of users in the database.

- **Returns**: `Promise<number>` - The count of users in the database.
- **Throws**: `Error` - If a database error occurs.

### `async getTag(tagUid)`

Retrieves an RFID tag from the database based on its UID.

- **Parameters**:
  - `tagUid`: `string` - The unique identifier of the RFID tag.
- **Returns**: `Promise<Object|null>` - The RFID tag record if found, otherwise null.
- **Throws**: `Error` - If a database error occurs.

### `async findUserByUsername(username)`

Finds a user by their username.

- **Parameters**:
  - `username`: `string` - The username of the user to find.
- **Returns**: `Promise<Object|null>` - The user record if found, otherwise null.
- **Throws**: `Error` - If a database error occurs.

### `async verifyUserPassword(username, password)`

Verifies if the provided password matches the stored hash for a given user.

- **Parameters**:
  - `username`: `string` - The username of the user.
  - `password`: `string` - The password to verify.
- **Returns**: `Promise<boolean>` - True if the password matches, otherwise false.
- **Throws**: `Error` - If a database error occurs.

### `async findUserById(id)`

Finds a user by their ID.

- **Parameters**:
  - `id`: `number` - The ID of the user to find.
- **Returns**: `Promise<Object|null>` - The user record if found, otherwise null.
- **Throws**: `Error` - If a database error occurs.

### `async removeUser(username)`

Removes a user from the database by their username.

- **Parameters**:
  - `username`: `string` - The username of the user to remove.
- **Throws**: `Error` - If the user is not found or a database error occurs.

### `async getUsers()`

Retrieves all users from the database.

- **Returns**: `Promise<Array>` - A list of user records.
- **Throws**: `Error` - If a database error occurs.

### `formatDate(date)`

Formats a date to a more human-readable string.

- **Parameters**:
  - `date`: `Date` - The date object to format.
- **Returns**: `string` - A formatted date string.

### `async getRfidTags()`

Retrieves all RFID tags from the database.

- **Returns**: `Promise<Array>` - A list of RFID tag records.
- **Throws**: `Error` - If a database error occurs.

### `async getRfidLogEntries()`

Retrieves all RFID log entries from the database.

- **Returns**: `Promise<Array>` - A list of RFID log entry records.
- **Throws**: `Error` - If a database error occurs.

### `async disconnect()`

Disconnects the Prisma client from the database.

- **Functionality**: Closes the database connection.

## Usage

To use the `Database` class, create an instance and call its methods for various database operations. Ensure Prisma is set up correctly with your database schema.

```javascript
const db = new Database();
// Example usage
db.addUser('username', 'password');
```

* * *

This documentation provides details on each method of the `Database` class, including parameters, return types, and potential errors.