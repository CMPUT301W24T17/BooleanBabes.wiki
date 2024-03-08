-----------------------------Admin class--------------------
/**
 * The {@code Admin} class represents an administrative user, extending the {@code User} class.
 * It includes additional functionalities and attributes specific to administrative roles.
 *
 * <p>Instances of this class can be created with the provided constructor, which initializes
 * the common user details using the {@code User} constructor.
 *
 * <p>This class serves as a foundation for implementing administrative functionalities within
 * the application.
 *
 * @author maheer1207
 * @version 1.0
 * @see User
 */

----------------------AdminBrowseActivity---------------------------
/**
 * The {@code AdminBrowseEventActivity} class represents an activity in the application
 * specifically designed for administrative users to browse events. It extends the
 * {@code AppCompatActivity} class and provides functionality for displaying a list of events
 * available to the administrator.
 *
 * <p>The activity includes the layout defined in the {@code admin_browse_users.xml} file, and
 * it allows the administrator to navigate through events. The "back" button is set up to finish
 * the activity when clicked, returning to the previous screen.
 *
 * <p>This class is part of the administrative module and contributes to the user interface and
 * interaction for event management in the administrative section of the application.
 *
 * @author maheer1207
 * @version 1.0
 * @see AppCompatActivity
 */
/**
     * Called when the activity is first created. Responsible for initializing the activity,
     * setting up the layout, and configuring event handlers.
     *
     * @param savedInstanceState A Bundle containing the activity's previously saved state, if
     *                           available.
     */

---------AdminBrowseImagesActivity-------------------------
/**
 * The {@code AdminBrowseImagesActivity} class represents an activity in the application specifically
 * designed for administrative users to browse images. It extends the {@code AppCompatActivity} class
 * and provides functionality for displaying and managing images available to the administrator.
 *
 * <p>The activity includes the layout defined in the {@code admin_browse_images.xml} file, and it allows
 * the administrator to navigate through images. The "back" button is set up to finish the activity when
 * clicked, returning to the previous screen.
 *
 * <p>This class is part of the administrative module and contributes to the user interface and
 * interaction for image management in the administrative section of the application.
 *
 * @author Ofazal
 * @version 1.0
 * @see AppCompatActivity
 */
/** 
	 * Called when the activity is first created. Responsible for initializing the activity, setting up
	 * the layout, and configuring event handlers.
	 *
	 * @param savedInstanceState A Bundle containing the activity's previously saved state, if available.
	 */

-------------------AdminBrowseProfilesActivity-----------------
/**
 * The {@code AdminBrowseProfilesActivity} class represents an activity in the application specifically
 * designed for administrative users to browse user profiles. It extends the {@code AppCompatActivity} class
 * and provides functionality for viewing and managing user profiles available to the administrator.
 *
 * <p>The activity includes the layout defined in the {@code admin_browse_profiles.xml} file, allowing the
 * administrator to navigate through user profiles. The "back" button is set up to finish the activity when
 * clicked, returning to the previous screen.
 *
 * <p>This class is part of the administrative module and contributes to the user interface and
 * interaction for profile management in the administrative section of the application.
 *
 * @author Ofazal
 * @version 1.0
 * @see AppCompatActivity
 */
/**
	 * Called when the activity is first created. Responsible for initializing the activity, setting up
	 * the layout, and configuring event handlers.
	 *
	 * @param savedInstanceState A Bundle containing the activity's previously saved state, if available.
	 */

--------------------------Attendee-----------------------------
/**
 * The Attendee class represents an attendee of an event. It extends the User class and includes additional properties and methods specific to an attendee.
 * <p>
 * Each Attendee has a geolocation, a notifications flag, and a list of events they are attending. The geolocation represents the current location of the attendee. The notifications flag indicates whether the attendee has notifications enabled. The event list contains the IDs of the events the attendee is attending.
 * <p>
 * The Attendee class provides getter and setter methods for each of its properties. It also provides methods to add an event to the event list, remove an event from the event list, and clear the event list.
 * <p>
 * The Attendee class has two constructors. The first constructor takes the name, profile picture ID, phone number, and email of the attendee. The second constructor takes the same parameters as the first constructor, plus the geolocation, notifications flag, and event list of the attendee.
 *
 * @version 1.0
 * @see User
 * @see Geolocation
 * @see ArrayList
 */
/**
     * Constructs a new Attendee object with the specified name, profile picture ID, phone number, and email.
     *
     * @param name         the name of the attendee
     * @param profilePicID the profile picture ID of the attendee
     * @param phone        the phone number of the attendee
     * @param email        the email of the attendee
     */
/**
     * Constructs a new Attendee object with the specified name, profile picture ID, phone number, email, geolocation, notifications flag, and event list.
     *
     * @param name         the name of the attendee
     * @param profilePicID the profile picture ID of the attendee
     * @param phone        the phone number of the attendee
     * @param email        the email of the attendee
     * @param geolocation  the geolocation of the attendee
     * @param notifications the notifications flag of the attendee
     * @param eventList    the event list of the attendee
     */
/**
     * Returns the geolocation of the attendee.
     *
     * @return the geolocation of the attendee
     */
/**
     * Sets the geolocation of the attendee.
     *
     * @param geolocation the geolocation of the attendee
     */
/**
     * Returns the notifications flag of the attendee.
     *
     * @return the notifications flag of the attendee
     */
/**
     * Sets the notifications flag of the attendee.
     *
     * @param notifications the notifications flag of the attendee
     */
/**
     * Returns the event list of the attendee.
     *
     * @return the event list of the attendee
     */
/**
     * Sets the event list of the attendee.
     *
     * @param eventList the event list of the attendee
     */
/**
     * Adds an event to the event list of the attendee.
     *
     * @param eventID the ID of the event to add
     */
 /**
     * Removes an event from the event list of the attendee.
     *
     * @param eventID the ID of the event to remove
     */
/**
     * Clears the event list of the attendee.
     */

----------------------AttendeeAdapter----------------------
/**
 * The AttendeeAdapter class is an adapter for displaying a list of Attendee objects in a RecyclerView.
 * <p>
 * This class extends the RecyclerView.Adapter class and provides the necessary methods for binding the Attendee data to the RecyclerView.
 * <p>
 * Each AttendeeAdapter has a list of Attendee objects that it displays. This list is passed to the AttendeeAdapter's constructor.
 * <p>
 * The AttendeeAdapter class provides a ViewHolder class that represents the view for each item in the RecyclerView. The ViewHolder class includes a profile image view, a name text view, and a contact info text view for displaying the Attendee's profile image, name, and contact info, respectively.
 * <p>
 * The AttendeeAdapter class also provides a method for printing the details of all Attendees in the list for debugging purposes.
 *
 * @version 1.0
 * @see Attendee
 * @see RecyclerView
 * @see RecyclerView.Adapter
 * @see ViewHolder
 */
/**
     * Constructs a new AttendeeAdapter with the specified list of attendees.
     *
     * @param attendeesList the list of attendees to be displayed
     */
/**
     * Prints the details of all attendees in the list for debugging purposes.
     */
/**
     * Called when RecyclerView needs a new ViewHolder of the given type to represent an item.
     *
     * @param parent   The ViewGroup into which the new View will be added after it is bound to an adapter position.
     * @param viewType The view type of the new View.
     * @return A new ViewHolder that holds a View of the given view type.
     */
/**
     * Called by RecyclerView to display the data at the specified position.
     *
     * @param holder   The ViewHolder which should be updated to represent the contents of the item at the given position in the data set.
     * @param position The position of the item within the adapter's data set.
     */
 /**
     * Returns the total number of items in the data set held by the adapter.
     *
     * @return The total number of items in this adapter.
     */
/**
     * A ViewHolder describes an item view and metadata about its place within the RecyclerView.
     * <p>
     * ViewHolder objects are created by the onCreateViewHolder(ViewGroup, int) method of the adapter, and they are then bound to their data by the onBindViewHolder(ViewHolder, int) method.
     */
 /**
         * Constructs a new ViewHolder with the specified view.
         *
         * @param itemView The view that this ViewHolder should hold.
         */
----------------------------------AttendeeEventInfoActivity---------------------
/**
 * The {@code AttendeeEventInfoActivity} class represents an activity in the application tailored
 * for attendees to view detailed information about a specific event. It extends the
 * {@code AppCompatActivity} class and provides functionality for displaying event details to
 * attendees.
 *
 * <p>The activity includes the layout defined in the {@code attendee_event_info.xml} file, allowing
 * attendees to access information related to the event. The "back" button is set up to finish the
 * activity when clicked, returning to the previous screen.
 *
 * <p>This class is part of the attendee module and contributes to the user interface and interaction
 * for event information viewing in the attendee section of the application.
 *
 * @author maheee1207
 * @version 1.0
 * @see AppCompatActivity
 */
/**
     * Called when the activity is first created. Responsible for initializing the activity, setting up
     * the layout, and configuring event handlers.
     *
     * @param savedInstanceState A Bundle containing the activity's previously saved state, if available.
     */
-----------------AttendeeEventInfoSignUpActivity-----------------------
/**
 * The {@code AttendeeEventInfoSignUpActivity} class represents an activity in the application designed
 * for attendees to view detailed information about an event and sign up to attend. It extends the
 * {@code AppCompatActivity} class and provides functionality for displaying event details and allowing
 * attendees to sign up for the event.
 *
 * <p>The activity includes the layout defined in the {@code attendee_event_info_sign_up.xml} file,
 * enabling attendees to access information about the event and complete the sign-up process. The "back"
 * button is set up to finish the activity when clicked, returning to the previous screen.
 *
 * <p>This class is part of the attendee module and contributes to the user interface and interaction
 * for event information viewing and sign-up in the attendee section of the application.
 *
 * @author maheee1207
 * @version 1.0
 * @see AppCompatActivity
 */

----------------AttendeesActivity------------------
/**
 * The AttendeesActivity class is an activity that displays a list of attendees for an event.
 * <p>
 * This class extends the AppCompatActivity class and overrides the onCreate method to set up the RecyclerView and load the attendees from Firebase.
 * <p>
 * The AttendeesActivity class has a RecyclerView for displaying the attendees, an AttendeeAdapter for binding the attendees to the RecyclerView, and a list of Attendee objects that it displays.
 *
 * @version 1.0
 * @see AppCompatActivity
 * @see RecyclerView
 * @see AttendeeAdapter
 * @see Attendee
 */
/**
     * Called when the activity is starting. This is where most initialization should go.
     *
     * @param savedInstanceState If the activity is being re-initialized after previously being shut down then this Bundle contains the data it most recently supplied in onSaveInstanceState(Bundle). Note: Otherwise it is null.
     */
/**
     * Called when the header icon is clicked. This method starts the MainActivity.
     *
     * @param view The view that was clicked.
     */
-------------------------Event-----------------------
/**
     * This is the public constructor to create an event
     *
     * @param organizationName The name of the Organizer of the event
     * @param eventName          The name of the event
     * @param eventPosterID      The id for the event poster image
     * @param description        The description of the event
     * @param geolocation        The location of the event
     * @param qrCodeBrowse       The qrcode to browse the event
     * @param qrCodeCheckIn      The qrcode to check in to the event
     * @param eventAttendLimit   The limit of attendees in the event
     * @param userList           The list of users signed up to attend the event which is the number of times checked in (0 is rsvp) and the id of the user
     */
 /**
     * This function returns the attendee list for the event
     * @return Returns the list in the format of an ArrayList of Pairs being <Attendee, check-in count>
     */
--------------------EventAdapter-----------------
/**
 * The {@code EventAdapter} class is a RecyclerView adapter responsible for binding event data to
 * corresponding views in the UI. It facilitates the display of a list of events in a RecyclerView.
 *
 * <p>This adapter is designed to work with the {@code EventViewHolder} class, which defines the
 * structure of individual item views within the RecyclerView.
 *
 * <p>The class also includes methods for handling the creation of view holders, binding data to
 * views, and determining the total number of items in the dataset.
 *
 * <p>Additionally, it provides a method to asynchronously load event poster images from Firebase
 * Storage based on the event's poster ID.
 *
 * @author hrithick
 * @version 1.0
 * @see RecyclerView
 * @see EventViewHolder
 */
/**
     * Constructs an {@code EventAdapter} with the provided context and event data list.
     *
     * @param context       The context of the calling component.
     * @param eventDataList The list of events to be displayed.
     */
/**
     * The {@code EventViewHolder} class defines the structure of individual item views within the
     * RecyclerView. It holds references to the layout elements for each event item.
     */
/**
         * Constructs an {@code EventViewHolder} with the specified item view.
         *
         * @param itemView The view representing an individual item in the RecyclerView.
         */
/**
     * Called when RecyclerView needs a new {@code EventViewHolder} of the given type to represent
     * an item.
     *
     * @param parent   The ViewGroup into which the new View will be added after it is bound to
     *                 an adapter position.
     * @param viewType The type of the new View.
     * @return A new {@code EventViewHolder} that holds a View of the given view type.
     */
/**
     * Called by RecyclerView to display the data at the specified position. This method should
     * update the contents of the {@code EventViewHolder} to reflect the item at the given
     * position.
     *
     * @param holder   The {@code EventViewHolder} that represents the item at the given position.
     * @param position The position of the item within the adapter's data set.
     */
/**
     * Returns the total number of items in the data set held by the adapter.
     *
     * @return The total number of items in the data set.
     */
/**
     * Asynchronously loads and displays an event poster image from Firebase Storage based on the
     * provided image ID.
     *
     * @param imageID The ID of the event poster image.
     * @param imgView The ImageView in which to display the loaded image.
     */
----------------EventBrowseActivity---------------------
/**
 * The {@code EventBrowseActivity} class represents an activity in the application for attendees to
 * browse and view a list of events. It extends the {@code AppCompatActivity} class and facilitates
 * the display of events in a RecyclerView, using the {@code EventAdapter} to manage the UI.
 *
 * <p>The activity includes the layout defined in the {@code attendees_browse_events.xml} file,
 * which contains a RecyclerView to display the list of events. Events are fetched from Firestore
 * using the {@code fetchEvents} method, and the data is displayed with the help of the
 * {@code EventAdapter}.
 *
 * <p>The "back" button is set up to finish the activity when clicked, returning to the previous
 * screen. Events are asynchronously loaded from Firestore and displayed using the
 * {@code EventAdapter}, which handles the complexity of loading event poster images from Firebase
 * Storage.
 *
 * <p>This class is part of the attendee module and contributes to the user interface and interaction
 * for event browsing in the attendee section of the application.
 *
 * @author hrithick
 * @version 1.0
 * @see AppCompatActivity
 * @see EventAdapter
 */
/**
     * Called when the activity is first created. Responsible for initializing the activity, setting up
     * the layout, configuring the RecyclerView, and fetching events from Firestore.
     *
     * @param savedInstanceState A Bundle containing the activity's previously saved state, if available.
     */
/**
     * Fetches events from Firestore and updates the {@code eventDataList} accordingly.
     */
/**
     * Helper method to parse the Firestore document into an {@code Event} object.
     *
     * @param doc The Firestore document representing an event.
     * @return An {@code Event} object created from the Firestore document.
     */

---------------------EventCreationActivity--------------------
/**
 * The {@code EventCreationActivity} class represents an activity in the application for organizers
 * to create and submit new events. It extends the {@code AppCompatActivity} class and provides
 * functionality for capturing event details, including an event poster image, and submitting the
 * event to Firestore.
 *
 * <p>The activity includes the layout defined in the {@code create_event.xml} file. It utilizes
 * Firebase Storage for uploading event poster images and Firestore for storing event data. The
 * {@code EventCreationActivity} class is part of the organizer module and contributes to the
 * user interface and interaction for event creation in the organizer section of the application.
 *
 * <p>This class uses asynchronous image uploading with a progress dialog to keep the user informed
 * of the upload status. It also checks for existing users in Firestore and creates new users if
 * necessary, associating them with the organizer role.
 *
 * @author hrithick
 * @version 1.0
 * @see AppCompatActivity
 */
/**
     * Called when the activity is first created. Responsible for initializing the activity, setting up
     * the layout, configuring UI components, and defining event handlers.
     *
     * @param savedInstanceState A Bundle containing the activity's previously saved state, if available.
     */
 /**
     * Called when an activity launched by this one returns a result. In this case, it handles the result
     * of selecting an image using the image picker.
     *
     * @param requestCode The integer request code originally supplied to startActivityForResult(),
     *                    allowing you to identify who this result came from.
     * @param resultCode  The integer result code returned by the child activity through its setResult().
     * @param data        An Intent, which can return result data to the caller (various data can be attached to Intent).
     */
/**
     * Initializes the UI components by finding and assigning references to the corresponding
     * views in the layout. This method is called during the activity's creation to set up the
     * EditText fields, ImageView, and the submitEventButton.
     */
/**
     * Submits the created event to Firestore after gathering information from the input fields
     * and user selections. This method constructs an Event object, checks user existence in Firestore,
     * and either creates a new user with UserType set to "organizer" or updates existing user data.
     * It then adds the event to the Firestore "events" collection and associates it with the user.
     *
     * <p>The method parses user input, such as the event name, description, attendee limit, organizer name,
     * event date, and location. It also retrieves the current device ID to identify the user. The event is
     * created with a default attendee limit, geolocation, and placeholder QR codes. The Event object is
     * then converted to a Map, and the map is added to the "events" collection in Firestore. The user's
     * "eventList" field is updated with the newly created event ID.
     *
     * <p>This method handles the process of creating or updating the user and adding the event to Firestore
     * in an asynchronous manner, ensuring a seamless user experience.
     *
     * @throws ParseException If there is an error parsing the event date from the user input.
     */
/**
             * Callback method triggered when the Firestore document representing the user's information
             * is successfully retrieved or not found. If the document exists, it indicates that the user
             * already exists in Firestore, and the event creation or user data update can proceed. If the
             * document does not exist, a new user is created with UserType set to "organizer," and the user
             * data is initialized as needed.
             *
             * @param task The task containing the result of the asynchronous operation. It holds the
             *             DocumentSnapshot, which can be queried for information about the document.
             */
/**
                     * Asynchronously adds the event information to the Firestore "events" collection. Upon successful addition,
                     * the auto-generated document ID is logged, and the user's "eventList" field is updated with the new event ID.
                     * If the addition fails, the error is logged for further investigation.
                     *
                     * <p>This method uses Firestore's add method to insert the event data into the "events" collection. It then
                     * listens for the success or failure of this operation using the provided OnSuccessListener and OnFailureListener.
                     *
                     * @param eventMap         A Map containing the event information to be added to Firestore.
                     * @param userDocRef       The DocumentReference to the user's document in Firestore.
                     */
/**
     * Called when the user clicks the "Select Image" ImageView. Initiates the process of
     * selecting an image from the device's gallery using an intent.
     */
/**
     * Given that filePath has already been defined within the activity, uploads an image
     * previously selected by the user. This includes adding the image to Firebase Storage
     * with proper notifications for upload progress.
     *
     * @param photoRef The StorageReference for the location where the image will be stored.
     */

-----------------------FirebaseAttendeeManager---------------------
/**
 * The FirebaseAttendeeManager class is responsible for managing the attendees data in Firebase.
 * <p>
 * This class provides methods to submit an attendee to Firebase, get all attendees for a specific event, get all attendees, and clear all attendees.
 *
 * @version 1.0
 * @see FirebaseFirestore
 * @see CollectionReference
 * @see Attendee
 */
/**
     * Default constructor that initializes the Firestore instance and the collection reference.
     */
/**
     * Constructor that takes a Firestore instance as a parameter.
     *
     * @param db the Firestore instance
     */
/**
     * Submits an attendee to Firebase.
     *
     * @param attendee the attendee to be submitted
     */
/**
     * Fetches all attendees for a specific event from Firebase.
     *
     * @param eventID the ID of the event
     * @return a task that represents the asynchronous operation of fetching the attendees
     */
/**
     * Fetches all attendees from Firebase.
     *
     * @return a task that represents the asynchronous operation of fetching the attendees
     */
/**
     * Clears all attendees from Firebase.
     */

--------------------------------Geolocation---------------------------
/**
 * Represents a geographical location with a unique identifier, latitude, and longitude coordinates.
 * Instances of this class are used to store and retrieve location information for events, users, or other entities.
 *
 * <p>The geolocation is defined by a unique identifier ({@code geolocationID}) and corresponding
 * latitude ({@code xcoord}) and longitude ({@code ycoord}) coordinates.
 *
 * @see Event
 * @see User
 */
/**
     * Constructs a new Geolocation instance with the specified unique identifier, latitude, and longitude coordinates.
     *
     * @param geolocationID The unique identifier for the geolocation.
     * @param xcoord        The latitude coordinate of the geolocation.
     * @param ycoord        The longitude coordinate of the geolocation.
     */

--------------------------HomeScreenActivity------------------------
/**
 * HomeScreenActivity is the main activity for the home screen of the attendees' app.
 * It displays event details, such as the event poster, location, and additional notifications.
 *
 * This activity includes functionality to fetch event details and notifications from
 * the Firestore database and display them on the home screen.
 *
 * The class uses a specific event ID, obtained by the getEventIdForHomeScreen() method,
 * to fetch details for the home screen. The fetched details include the event name, location,
 * event poster, and notifications, which are displayed using various UI elements such as
 * TextViews, ImageViews, and a RecyclerView.
 *
 * @author hrithick
 * @version 1.0
 */
/**
     * Called when the activity is first created.
     * Initializes UI elements and fetches event details and notifications.
     *
     * @param savedInstanceState The saved state of the activity.
     */
/**
     * Fetches event details and notifications from Firestore.
     *
     * @param eventId The ID of the event to fetch details for.
     */
/**
     * Retrieves the event ID for the home screen.
     *
     * @return The event ID for the home screen.
     */
/**
     * Displays the image associated with the given image ID in the specified ImageView.
     *
     * @param imageID The ID of the image to display.
     * @param imgView The ImageView to display the image.
     */

-------------------------InitialPageActivity---------------------
/**
 * The InitialPageActivity class represents the initial screen of the application,
 * where users are directed based on their roles (attendee, organizer, or guest).
 * <p>
 * This class handles user authentication and navigation to relevant screens
 * based on the user's information stored in the Firestore database.
 * <p>
 * Note: This class assumes the existence of layout resources such as R.layout.container_initial_page.
 * @author hrithick
 * @version 1.0
 */
/**
     * Called when the activity is first created. Initializes UI components,
     * sets up Firestore references, and checks user information for navigation.
     *
     * @param savedInstanceState A Bundle containing the activity's previously saved state.
     */

---------------------MainActivity-------------------
/**
 * MainActivity serves as the main entry point for the application. It initializes and manages
 * the connection to Firestore, retrieves and updates event and user data, and populates corresponding
 * data lists for display.
 *
 * <p>The class utilizes Firestore's addSnapshotListener to keep the local eventDataList and userDataList
 * updated with real-time changes in the "events" and "users" collections. The fetched data is stored in
 * Event and User objects, respectively.
 *
 * <p>Important Note: The class assumes the presence of specific fields in the Firestore documents such as
 * "organizationName," "eventName," "eventPosterID," "description," "geolocation," "qrCodeBrowse," "qrCodeIn,"
 * "AttendLimit," "eventDate," "location" for events, and "name," "profilePicID," "phone," "email," "userId," "userType"
 * for users. Make sure the Firestore schema aligns with these assumptions.
 *
 * @see Event
 * @see User
 */
/**
     * Initializes the activity, sets up Firestore connections, and registers listeners to keep
     * the local data lists updated with changes in the "events" and "users" collections.
     *
     * @param savedInstanceState A Bundle object containing the activity's previously saved state, or null if unavailable.
     */
/**
         * Called when there is a change in the "events" collection in Firestore. Updates the local eventDataList
         * with the latest event data fetched from the Firestore database.
         *
         * @param querySnapshots A snapshot of the "events" collection containing the updated event data.
         * @param error          An exception that occurred during the event listener execution, if any.
         *                      If null, no errors occurred.
         *
         * @see Event
         */
/**
         * Called when there is a change in the "users" collection in Firestore. Updates the local userDataList
         * with the latest user data fetched from the Firestore database.
         *
         * @param querySnapshots A snapshot of the "users" collection containing the updated user data.
         * @param error          An exception that occurred during the event listener execution, if any.
         *                      If null, no errors occurred.
         *
         * @see User
         */
/**
     * This function adds a user to the database
     * @param id The id of the user
     * @param user The contents of the user (all variables from user class)
     */
 /**
     * This function deletes a user from the database
     * @param id The id of the user to be deleted
     */
/**
     * This function adds an event to the database
     * @param id The id of the event to be added
     * @param event The contents of the event (all variables from event class)
     */
/**
     * This function deletes an event from the database
     * @param id The id of the event to be deleted
     */


------------------------NotificationsAdapter------------------
/**
 * Adapter class for managing the display of notification items in a RecyclerView.
 * This adapter is designed to work with a list of notification messages and bind them to
 * corresponding views in the RecyclerView.
 *
 * <p>The adapter extends RecyclerView.Adapter and is responsible for creating ViewHolder
 * instances, binding data to the views, and determining the total number of items in the list.
 *
 * @see android.support.v7.widget.RecyclerView.Adapter
 * @see android.support.v7.widget.RecyclerView.ViewHolder
 */
/**
     * Constructs a new NotificationsAdapter with the given context and a list of notification messages.
     *
     * @param context      The context in which the adapter is created.
     * @param notifications The list of notification messages to be displayed.
     */
/**
     * Called when the RecyclerView needs a new ViewHolder for creating a notification item view.
     *
     * @param parent   The ViewGroup into which the new View will be added.
     * @param viewType The type of the new View, as defined by getItemViewType(int).
     * @return A new ViewHolder that holds a View of the given view type.
     */
/**
     * Called to display the data at the specified position. This method updates the contents
     * of the ViewHolder to reflect the notification message at the given position.
     *
     * @param holder   The ViewHolder which should be updated to represent the contents of the
     *                 item at the given position in the data set.
     * @param position The position of the item within the adapter's data set.
     */
/**
     * Returns the total number of items in the data set held by the adapter.
     *
     * @return The total number of items in the data set.
     */
/**
     * ViewHolder class representing each notification item view in the RecyclerView.
     */
/**
         * Constructs a new ViewHolder to hold a notification item view.
         *
         * @param itemView The view representing the notification item.
         */

-----------------------OrgSendNotificationsActivity----------------------
/**
 * Activity for organizers to send notifications related to a specific event.
 * This activity allows organizers to post notifications for attendees of a particular event,
 * providing details such as notification type and information.
 *
 * <p>The class includes methods to initialize UI components, handle notification posting,
 * and fetch event details and notifications from Firestore.
 *
 * @see AppCompatActivity
 */
/**
     * Called when the activity is first created. Initializes the activity's UI,
     * sets click listeners, and handles notification posting when the "Post" button is clicked.
     *
     * @param savedInstanceState A Bundle containing the activity's previously saved state, if any.
     *                           If null, this is the first time the activity is being created.
     * @see AppCompatActivity#onCreate(Bundle)
     */
/**
             * Handles the click event when the "Post" button is clicked.
             * Invokes the initialization of UI components and triggers the posting of the entered notification.
             *
             * @param v The View that was clicked (in this case, the "Post" button).
             * @see View.OnClickListener#onClick(View)
             */
/**
     * Initializes the UI components such as notification type and information fields.
     */
/**
     * Posts the entered notification by fetching event details and updating the notifications list in Firestore.
     */
/**
     * Fetches event details and notifications from Firestore, adds the new notification, and updates the Firestore document.
     *
     * @param eventID           The ID of the event to which the notification is related.
     * @param notificationType The type of the notification (e.g., announcement, update).
     * @param notificationInfo Additional information or details about the notification.
     */

------------------------------QRGenerator---------------------
/**
 * QRGenerator is a class responsible for generating QR codes from the given input string.
 * It utilizes the ZXing library to create a QR code encoded with the provided data.
 */
/**
     * Generates a QR code as a Bitmap image based on the input string, width, and height.
     *
     * @param basestring The string to be encoded into the QR code.
     * @param width      The width (in pixels) of the resulting QR code image.
     * @param height     The height (in pixels) of the resulting QR code image.
     * @return A Bitmap representing the generated QR code or a fallback Bitmap with minimal size
     *         in case of a WriterException during QR code generation.
     * @see MultiFormatWriter
     * @see BitMatrix
     * @see BarcodeEncoder
     */
----------------------ScanQRActivity------------------
/**
 * ScanQRActivity is an Android activity responsible for scanning QR codes using the ZXing library.
 * It includes functionality to initiate the QR code scanner, capture scan results, and display
 * scanned content on the UI.
 */
/**
     * Initializes the activity and sets up UI elements.
     *
     * @param savedInstanceState A Bundle containing the activity's previously saved state, or null
     *                           if the activity is being started for the first time.
     */
/**
     * Handles the result of the QR code scanning operation.
     *
     * @param requestCode The integer request code originally supplied to startActivityForResult().
     * @param resultCode  The integer result code returned by the child activity.
     * @param data        An Intent representing the result of the QR code scanning operation.
     */

--------------------------User------------------
/**
     * Parameterized constructor to create a User instance with specified attributes.
     *
     * @param name         The name of the user.
     * @param profilePicID The ID associated with the user's profile picture.
     * @param phone        The phone number of the user.
     * @param email        The email address of the user.
     * @param userId       The unique identifier for the user.
     * @param userType     The type of the user (e.g., "organizer" or "attendee").
     */

-------------------UserEditProfileActivity--------------------
/**
 * UserEditProfileActivity allows users to edit their profile information, including name, phone, and email.
 * It provides a user interface for updating the user's details and saves the changes to the Firebase Firestore database.
 */
/**
	 * Initializes the activity and sets up the UI elements.
	 *
	 * @param savedInstanceState A Bundle containing the activity's previously saved state, or null
	 *                           if the activity is being started for the first time.
	 */