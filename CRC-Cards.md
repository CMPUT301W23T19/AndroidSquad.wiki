## QRHunter App
| Responsibilities | Collaborators |
| ---- | --- |
| Calculate sum of QR scores for user | Score |
| Calculate number of QR scores scanned | Player |
| Store the hash of a QR code | Geolocation |
| Create a name for the QR code | Hash |
| Create a visual representation of the QR code | User Account |
| Get geolocation of nearby QR codes | Map |
| To store the geolocation of user scanned QR code |QR code|
| To store a photo of the object containing the QR code | Object |
| | Camera |


## QR Code
|Responsibilities|Collaborators|
| --- | --- |
|To be scanned | Player |
|To have a score | Score |
|To have a location |  Geolocation |
| | Camera |


## Object
|Responsibilities|Collaborators|
| --- | --- |
|To contain the QR code | Player |
|To potentially be photographed | QR code |
| To be stored in the player's account |  User Account |
| | Camera |


## Player
|Responsibilities|Collaborators|
| --- | --- |
|To locate and scan QR codes | Player |
|To scan as many QR codes as possible | QRHunter App |
| To scan the highest scoring QR code |  Score |
|To have a rank in the leaderboard|Object |
| To compete with other players | Geolocation |
|To access the map containing nearby QR codes| User Account |
| To give permission for the app to track QR code | Map |
| To potentially take photo of the object containing QR code | Camera |
| To access other player accounts | |
| To get the highest sum of scores| |


## User Account
|Responsibilities|Collaborators|
| --- | --- |
|To contain user’s name, contact information and rank in leaderboard | QRHunter app |
| To contain history of previous QR codes scanned by user| Player |
| To display user scores | Score |
| | QR code |
| | Object |
| | Geolocation |

## Map 
|Responsibilities|Collaborators|
| --- | --- |
| To show the player’s location | QRHunter app |
| To show the location of nearby QR code(s) | QR code  |
| To display distance of the QR code(s) relative to the user| Geolocation |
| To show the score of nearby QR code(s) when selected by the user | Player |


## Hash
|Responsibilities|Collaborators|
| --- | --- |
|To allow the app to calculate a score of the QR code based on its hash  | QRHunter app |
| | QR Code |



## Geolocation
|Responsibilities|Collaborators|
| --- | --- |
|To determine the location of a QR code  | QRHunter app |
|To determine the location of the current player| Player |
| To be stored in the player's account | QR Code|
| |Map|
| | User Account|


## Score
|Responsibilities|Collaborators|
| --- | --- |
|To belong to a QR code  | QRHunter app |
|To be calculated by the system| Player |
| To be summed with other scores | QR Code|
| To be displayed on player's account | User Account |


## Camera
|Responsibilities|Collaborators|
| --- | --- |
| To be used by player to scan QR code | Player |
| To be used by player to potentially take photos of object or location of QR code | Object |







