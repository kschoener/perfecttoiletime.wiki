- Uses a SQL SQLite database to store the users favorite or "starred" bathrooms
- SQLite Database is stored locally on the users device
- The FavoritesDBHandler.java file is the handler for the database. It essentially sets up the database with all fields for each bathroom (name, longitude, latitude). It also provides a set of functions to allow the database to be used
 * onCreate initializes and sets up the table when needed.
 * addBathroom takes a bathroom object and adds it (which simply has 3 strings, one for the name and two for the latitude/longitude) to the DB and deleteBathroom take a String removes the bathroom from the DB by its name (the passed in String)
 * getAllBathrooms simply returns all the names of the bathrooms currently in the DB as a List of String objects.
 * checkIfBathroomInDatabase take a String for the bathroom name and loops through all Bathrooms in the DB checking for that String. Returns true if the String exists, else otherwise.
- FavoritesList.java is the activity which shows the user their favorites using a ListView. This activity simply uses the getAllBathrooms function and puts the List items into the ListView. If the user has no favorites a message stating so will appear.
- FullInfoPage.java is the activity where you can find the button to add a bathroom to favorites. The button (which is a star image) turns yellow if the bathroom is already in the database/turns yellow as one is added (this is checked using the checkIfBathroomInDatabase function).