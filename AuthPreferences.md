## Description
Used to maintain the logged in state as well as the user credentials.
Singleton Class.

## API

* #### `public String getUsername(Context context)`
Returns the stored username

* #### `public AuthPreferences setUsername(Context context, String username)`
Updates the username in SharedPreferences and returns the singleton object for further chaining of function calls.

* #### `public String getPassword(Context context)`
Returns the stored password

* #### `public AuthPreferences setPassword(Context context, String password)`
Updates the password in SharedPreferences and returns the singleton object for further chaining of function calls.

* #### `public boolean isLoggedIn(Context context)`
Returns the logged in state which is maintained by a boolean.

* #### `public void setLoginStatus(Context context, boolean loginStatus)`
Updates the logged in state in SharedPreferences and returns the singleton object for further chaining of function calls.