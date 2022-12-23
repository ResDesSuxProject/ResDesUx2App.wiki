# Server connection
The server can be accessed by the server service that runs in the background it accessible parts run on the UI thread so it can be easily called from any activity.
To bind the service to an activity, a bound activity class has been created. It automatically connects and if needed starts the service so if you don't have to reimplement that.
If you want to use the server in your activity make sure your activity extends `BoundActivity` instead of `AppCompatActivity`.


## Request from server
To request data from the server you have to do that when the server has started and the service has been bound to your activity.
To make this easier an `onConnected` method has been added, which is called once all those prerequisites have been met.
Because the server doesn't respond immediately you have to pass a listener with the function that will be called once the server has received the data.
This can be done by making a void function with the correct parameter type, given by the description of the server service call, and then pass that in the function of the server service by writing `this::functionName` where _functionName_ is replaced by the name of your function.

## Example
In the main activity, an example has been made to connect the score listener which is automatically called every time the score changes:
```java
    @Override
    protected void onConnected(boolean connected) {
        super.onConnected(connected);

        // Example of how you can listen to a score change
        serverService.setScoreListener(this::onScoreChange);
    }

    public void onScoreChange(double value) {
        Log.i("MainActivity", "onScoreChange: " + value);
        TextView textView = (TextView) findViewById(R.id.scoreView);
        textView.setText(String.format("Score: %s", value));
    }
```

And in the Dashboard is shown how a single call works very simular, here it retrieves the users and fill it in the list view:
```java
@Override
    protected void onConnected(boolean connected) {
        super.onConnected(connected);

        // Once the server has been connected request the users
        serverService.getUsers(this::populateList);
    }

    private void populateList(ArrayList<User> users) {
        // Create an ArrayAdapter to manage the data for the ListView
        ArrayAdapter<User> adapter = new ArrayAdapter<>(this, android.R.layout.simple_list_item_1, users);
        UserListAdaptor userListAdaptor = new UserListAdaptor(this, android.R.layout.simple_list_item_1, users);

        // Find the ListView widget in the layout
        ListView listView = findViewById(R.id.users_list);

        // Set the ArrayAdapter as the adapter for the ListView
        listView.setAdapter(userListAdaptor);
    }
```