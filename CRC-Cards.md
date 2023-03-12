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

### QRCodeHistoryActivity
|Responsibilities|Collaborators|
| --- | --- |
|To display comprehensive QR code information sourced from QRCodeControllerView | QRCodeControllerView|
| To allow users to delete QR codes from history| PlayerController |
| To send deletions to PlayerController and QRCodeControllerDB| QRCodeControllerDB |

### QRCodeControllerDB
|Responsibilities|Collaborators|
| --- | --- |
|To create a QR Code based on the user-scanned QR code contents| QRCode |
|To connect to database | Player |
|To verify if Player has scanned QR code previously| CameraController |
|To add QR codes with all relevant information to database | |
|To update values of a QR code in the database |  |
|To read QR code information from the database | |
|To receive QR code content from CameraController| |

### QRCodeControllerView
|Responsibilities|Collaborators|
| --- | --- |
|To get information about QR code from QRCodeControllerDB | QR Code |
|To send QR code information to ScannedQRCodeActivity| QRCodeControllerDB |
|To send QR code information to QRCodeHistoryActivity | ScannedQRCodeActivity |
|To send QR code information to OtherPlayerProfileActivity | QRHistoryActivity |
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
| To start PromptforPhotoActivity | |
| To store location in database | |
| To start CameraActivity | |


## Leaderboard 
### LeaderboardActivity
|Responsibilities|Collaborators|
| --- | --- |
| To display regional and global ranks and scores of players in different categories| Player |
| To display updates of Players' ranks and scores on Leaderboard | |
| To display rank of current Player | |

### LeaderboardController 
|Responsibilities|Collaborators|
| --- | --- |
| To get Player scores from PlayerController| PlayerController |
| To send Player scores to LeaderBoardActivity | LeaderBoardActivity |
| To check if Player scores have changed | |
| To update LeaderBoard if scores have changed | |

## Player
### Player
|Responsibilities|Collaborators|
| --- | --- |
|To have a name| |
|To have a username| |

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












