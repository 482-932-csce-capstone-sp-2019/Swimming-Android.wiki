# Below is a simple explanation of what each class in the project does.

## DatabaseHelper
This handles the SimpleDB integration, which is used for storing user data and workout information to be retrieved in later use. Also helps to offload memory when switching between activities so less needs to be stored in actual memory.

## Lap
This is a small class used to implement an efficient way to parse information regarding to the workout, essentially a struct but imported into multiple classes.

## Tuple
This is very similar to the Lap class above, and is essentially the Pair class provided by Java, but implemented here for simplicity.

## MainActivity
This governs the main page of the app, the user selection list, and also houses some utility functions related to the Database integration and startup of the app.

## MenuActivity
This governs the main menu of the app, with options to start a new workout or view past workouts, but is very simple in it's behavior.

## PoolSelectionActivity
Another simple menu, containing the list of pools tied to the active User, selecting one moves on.

## PoolCreationActivity
A simple input screen with a name and length field to add a new pool to the User's list

## WorkoutCreationActivity
This page governs a single input field and the logic to parse this into the json format used by the wearable device and send it to the device via SFTP to start the actual workout routine.

## SwimActivity
This page simply displays a timer until the user selects they are done with the swim and then uses SFTP to retrieve results from the device and prepare the results.

## WorkoutResultsActivity
This takes the information from the database regarding a workout and displays it to the user in a simple to view manner.

### Any "RecyclerViewAdapter" Class
These are utility classes to adapt a simple layout item to be shown in the lists used in the menu activities.

## Tensorswimrecognition and neural_network_stroke_detection
These two classes govern the functionality of the Tensorflow model given to us by Larry Powell to detect stroke recognition. As it is currently housed on the app and not the wearable device it does not operate in real time and is not currently in use within the app.