## Description
The database module contains three files:
* `NotesDatabaseHelper` - SQLiteOpenHelper class used to initialise the database
* `NotesDatabaseColumns` - Contains all the columns for every table created in the database
* `NotesDatabaseAPI` - Contains the API's for various database operations like inserting, deleting, updating and fetching. The other parts of the application interacts with this class to store and manage the data.

## Database Schema

### UserTable
Store all the information regarding a user.

Columns : 
* `username` - VARCHAR, PRIMARY KEY
* `password` - VARCHAR

### NotesTable
Store all the notes created by any user.

Columns :
* `id` - INTEGER, PRIMARY KEY, AUTO INCREMENT, NOT NULL
* `username` - VARCHAR
* `title` - VARCHAR
* `note` - VARCHAR
* `date` - VARCHAR

## NotesDatabaseAPI
