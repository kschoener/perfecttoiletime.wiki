## Adding a Bathroom
- AddBathroomActivity.java is the activity where a user can add a bathroom at UB to the database.
- This will appear when a user long presses on the map. The longitude/latitude of that location will be used.
- Has a spinner, a text field and a button for the user to use.
 * Spinner allows the user to select which building at UB has the bathroom that they wish to add.
 * Text field allows the user to enter a brief description of the bathroom
 * Once the user enters that information and clicks the add bathroom button, four Strings (name, description, latitude and longitude) for that bathroom will be added to the database.

## Preference Setting
- PreferenceActivity.java is the activity where a user can setting their preference for a bathroom at UB and save their preference to the database. 
- This will appear when click the setting preference button.
- with multiple process bar to set different level of preference.
- a save button to save the data to the database.

## Rating 
- RatingActivity.java is the activity that user can rating the restroom that they are currently at or based on their experience. 
- a save button can save the ratting the user set to database.

## Select Gender
- When first time open up the app, user need to select their gender in order to get the right restroom they would like to go.
- With two image button, once gender selected, theme will change according to the gender that the user choose.
- Also, save the gender info into database at same time.

## Find Bathroom
- The 'Find Bathroom' button located on the bottom of the Map page of the app, finds the closest bathroom to the user's location.
- The findClosest method, as well as its helper methods, are located in MapsActivity.java