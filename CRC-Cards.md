## Main
### MainActivity
|Responsibilities|Collaborators|
| --- | --- |
|To display score statistics of current Player  | |
|To display summary of leaderboard | |
|To allow the user to start different Activities | |

## QR Code
### QRCode
|Responsibilities|Collaborators|
| --- | --- |
|To create a unique name  | |
|To create a score | |
|To potentially keep its location |  |
| To calculate its hash | |
| To create a visual representation |  |

### ScannedQRCodeActivity
|Responsibilities|Collaborators|
| --- | --- |
|To display summarized QR code information sourced from QRCodeControllerView | QRCodeControllerView|
|To display a button that allows user to exit out of activity | |

### HistoryActivity
|Responsibilities|Collaborators|
| --- | --- |
|Manage the UI for displaying a ListView of previously scanned QR codes by the current user.| None|
|Retrieve the username from the previous activity's Intent extras.| Intent |
| Retrieve QR code information from Firestore Firebase and populate the ListView with the HistoryAdapter.| FirebaseFirestore, HistoryAdapter |
| Handle the creation of the view to be displayed in the ListView.|LayoutInflater |
| Handle the item click event to start PreviouslyScannedQRCodeActivity and pass information of the selected QR Code.| PreviouslyScannedQRCodeActivity |
| Get data from the child activity (PreviouslyScannedQRCodeActivity) and update the ListView if delete event occurred.| PreviouslyScannedQRCodeActivity |

### HistoryAdapter
| --- | --- |
|Display information about each QR code in HistoryActivity.| HistoryModel |
|Retrieve QR codes from Firestore database associated with the current user and display them.| FirebaseFirestore, Intent|
| Set appropriate information to be displayed in each list item view
.| TextView, ImageView |
| Update the list containing previously scanned QR codes as well as the listView
.| ArrayAdapter, List<HistoryModel> |

### HistoryModel
| --- | --- |
|Store information for a QR Code that has been scanned in the past.||
|retrieve the name of the QR code||
|retrieve the score of the QR code||
|Retrieve the location of the QR code||
|Retrieve the count of players who have scanned the QR code||
|Retrieve the list of features for the QR code's visual representation||

### HistoryClickActivity
|Responsibilities|Collaborators|
| --- | --- |
|To display comprehensive QR code information sourced from QRCodeControllerView
 | QRCodeControllerView|

### QRCodeControllerDB
|Responsibilities|Collaborators|
| --- | --- |
|To create a QR Code based on the user-scanned QR code contents| QRCode |
|To connect to database | Player |
|To verify if Player has scanned QR code previously| CameraController |
|To add QR codes with all relevant information to database | |
|To update values of a QR code in the database |  |
|To receive QR code content from CameraController| |

### QRCodeControllerView
|Responsibilities|Collaborators|
| --- | --- |
|To get information about QR code | QR Code |
|To send QR code information to ScannedQRCodeActivity| HistoryActivity |
|To send QR code information to HistoryActivity | ScannedQRCodeActivity |
|To send QR code information to OtherPlayerProfileActivity | HistoryClickActivity |
| | OtherPlayerProfileActivity |


## Camera
### CameraActivity
|Responsibilities|Collaborators|
| --- | --- |
| To ask for camera permission | Player |
| To be used by player to scan QR code | |
| To detect QR code | |
| To be used by player to potentially take photos of object or location of QR code | |

### PromptforPhotoActivity
|Responsibilities|Collaborators|
| --- | --- |
| To ask for player's permission to save a picture of the object containing the QR code  | Player |

### PromptforGeolocationActivity
|Responsibilities|Collaborators|
| --- | --- |
| To ask for player's permission to record geolocation of QR code  | Player |

### CameraController
|Responsibilities|Collaborators|
| --- | --- |
| To get QR code contents | QRCodeControllerDB |
| To send QR code contents to QRCodeControllerDB | PromptforGeolocationActivity |
| To start PromptforGeolocationActivity | PromptforPhotoActivity |
| To start PromptforPhotoActivity | ScannedQRCodeActivity |
| To start ScannedQRCodeActivity | |
| To start CameraActivity | |
| To store location in database | |



## Leaderboard 
### LeaderboardActivity
|Responsibilities|Collaborators|
| --- | --- |
| To display global ranks and scores of players in different categories| Player |
| To display updates of Players' ranks and scores on Leaderboard | |
| To display rank of current Player | |
| To get Player scores from database| |

### RankAdapter
|Responsibilities|Collaborators|
| --- | --- |
| To update LeaderBoard with new players | |


## Player
### Player
|Responsibilities|Collaborators|
| --- | --- |
|To have a name| |
|To have a username| |
|To have a profile picture | |
|To keep their machine code| |

### SignUpActivity
|Responsibilities|Collaborators|
| --- | --- |
|To display text fields that user can edit| PlayerController |
|To validate user input| |
|To send inputs to PlayerController so user can be added to database| |

### LoginActivity
|Responsibilities|Collaborators|
| --- | --- |
|To display buttons allowing user to select which account to sign into| PlayerController |

### UserAccountActivity
|Responsibilities|Collaborators|
| --- | --- |
|To display information about current player | PlayerController |
| To display button that allows user to edit profile | EditProfileActivity |
| To get information about player from PlayerController| |

### EditProfileActivity
|Responsibilities|Collaborators|
| --- | --- |
|To allow users to edit their profile | PlayerController |
|To validate edits made to profile | |
|To convey changes to PlayerController| |

### OtherPlayerProfileActivity
|Responsibilities|Collaborators|
| --- | --- |
|To display player information from PlayerController| PlayerController |
|To display history of previous QR codes scanned by user| QRCodeControllerView |
|To display comments for each QR code in player's history of scanned QR codes | |

### SearchActivity
|Responsibilities|Collaborators|
| --- | --- |
|To display a search bar that allows user to search for other players| PlayerController |
|To display list of players that match search| |

### PlayerController 
|Responsibilities|Collaborators|
| --- | --- |
|To create an instance of a Player| Player |
|To add players to database | OtherPlayerProfileActivity |
|To update values of players in the database | UserAccountActivity |
|To get information about other players from database| SearchActivity |
|To send other players' information from database to OtherPlayerProfileActivity| |
|To send current user's information from database to UserAccountActivity | |
|To send other players' usernames from database to SearchActivity | |
|To get current user's machine code| |
|To get current user's username from database using machine code| |





## Map 
### MapActivity
|Responsibilities|Collaborators|
| --- | --- |
| To display the player’s location | MapController |
| To display the location of nearby QR code(s) | |
| To display distance of the QR code(s) relative to the user| |
| To display the score of nearby QR code(s) when selected by the user | |

### MapController
|Responsibilities|Collaborators|
| --- | --- |
| To get the player’s location from the database| MapActivity |
| To get the location of nearby QR code(s) | QRCodeControllerDB|
| To calculate distance of the QR code(s) relative to the user| |
| To send player and QR code location information to MapActivity | |


## Comment
### CommentActivity
|Responsibilities|Collaborators|
| --- | --- |
| Manage the UI for adding comments to a QR Code. | FirebaseFirestore|
| Store comments in Firebase. | EditText|
| Handle button click events for submit and back buttons.| Button |
| Retrieve QR code and username from Intent extras.| Intent |
| Show success and error messages as Toasts.| Toast |

### CommentAdapter
|Responsibilities|Collaborators|
| --- | --- |
| Manage the UI for displaying comments of a selected QR Code||
| Retrieve comments from a List of HashMaps ||
| Set the test of the 'username' TextView to display the username in hashmap|TextView |
| Handle the creation of the view to be displayed in the listview| LayoutInflater |
| retreive the desired QRcode ID from the position of an item within the adapters data set.| |

### CommentListViewActivity
|Responsibilities|Collaborators|
| --- | --- |
| Manage the UI for displaying comments of a selected QR Code||
| Retreive the username and QR code name from the previous Activity intent extras | Intent|
| Retreive comments from FireStore Firebase and populate the Listview with the commentAdapter|FriebaseFirestore,commentAdapter |
|Handle the creation of the view to be displayed in the listview|LayoutInflater |
|Handle the back button click event to return to the previous acitivity| imageButton|

### GeoSearchActivity 
Responsibilities | Collaborators
-- | --
Display a list of QR Codes with known locations for the user to search. | GeoSearchAdapter
Retrieve QR Code information from Firebase database. | FirebaseFirestore, CollectionReference, DocumentSnapshot, QuerySnapshot
Filter the list based on user input in the search view. | SearchView
Open MapActivity to show details of the selected QR Code. | MapActivity
Handle the event when the back button is clicked. | ImageButton


### GeoSearchAdapter
Responsibilities | Collaborators
-- | --
Display QR codes matching user's search. | HashMap
Retrieve QR code information from Firebase. | Firebase Realtime Database
Filter QR codes based on user input. | Filter
Manage the UI for displaying QR codes in a ListView. | ArrayAdapter, LayoutInflater, TextView
Handle ListView item clicks. | AdapterView.OnItemClickListener
Log debugging information. | Log










