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

* #### `Observable<Boolean> checkUserCredentials(final String username, final String password)`
    * `Description` - Check if the user exist in database. Return an RxJava observable that notifies with a boolean, true means user exists, false means user doesn't exists.
    * `Parameter(username)` - Username entered by the user
    * `Parameter(password)` - Password entered by the user
    * `Return(Observable<Boolean>)` - Weather the user exists or not

* #### `Observable<Boolean> createNewUser(final String username, final String password)`
    * `Description` - Create a new account. Check if the username already exists, true means user created, false means user already exists.
    * `Parameter(username)` - Username entered by the user
    * `Parameter(password)` - Password entered by the user
    * `Return(Observable<Boolean>)` - Weather the user account is created successfully or not

* #### `void deleteAccount(final String username)`
    * `Description` - Delete an existing account. Delete all the notes corresponding to the existing account
    * `Parameter(username)` - Username of the currently logged in user

* #### `Observable<Boolean> insertNote(final NoteModel note)`
    * `Description` - Insert new note for the user that is logged in
    * `Parameter(note)` - NoteModel with all the details of the note to be inserted
    * `Return(Observable<Boolean>)` - Weather the note creation was successful

* #### `Observable<List<NoteModel>> getListOfNotes(final String username)`
    * `Description` - Return the list of notes created by a single user in an observable
    * `Parameter(username)` - Username of the currently logged in user
    * `Return(Observable<List<NoteModel>>)` - Return the List of all the notes(NoteModel)

* #### `Observable<Boolean> updateExistingNote(final NoteModel note)`
    * `Description` - Update the existing note with the id provided in the notemodel
    * `Parameter(note)` - NoteModel with the new updated content
    * `Return(Observable<Boolean>)` - Weather the updation was successful

* #### `Observable<Boolean> deleteExistingNote(final int noteID)`
    * `Description` - Delete a note with particular note id
    * `Parameter` - ID of the note to be deleted
    * `Return(Observable<Boolean>)` - Weather the deletion was successful