## QRHunter App
| Responsibilities | Collaborators |
| ---- | --- |
| Calculate sum of QR scores for user | Phone Camera |
| Calculate number of QR scores scanned | Photo |
| Store the hash of a QR code | Geolocation |
| Create a name for the QR code | Hash |
| Create a visual representation of the QR code | User Account |
| Get geolocation of nearby QR codes | Map |
| | Score |
| | Player|
| |QR code|
| | Object |



## QR Code
|Responsibilities|Collaborators|
| --- | --- |
|To be scanned | Player |
|To have a score | Score |
|To have a location |  Phone Camera |
| To be hashed | Geolocation |
| | Hash |

## Object
|Responsibilities|Collaborators|
| --- | --- |
|To contain the QR code | Player |
|To potentially be photographed | QR code |
| To be stored in the player's account |  Phone Camera |
| | Photo |
| | User Account |


## Player
|Responsibilities|Collaborators|
| --- | --- |
|To locate and scan QR codes | Player |
|To scan as many QR codes as possible | QRHunter app |
| To scan the highest scoring QR code |  Score |
| To get the highest sum of scores | Phone Camera |
|To have a rank in the leaderboard| Photo |
| To compete with other players | Object |
|To access the map containing nearby QR codes| Geolocation |
| To give permission for the app to track QR code | User Account |
| To potentially take photo of the object containing QR code | Map |
| To access other player accounts | |


## User Account
|Responsibilities|Collaborators|
| --- | --- |
|To contain user’s name and contact information | QRHunter app |
| To contain history of previous QR codes scanned by user| Player |
| To display user scores | Score |
| To store a photo of the object containing the QR code| QR code |
| To store geolocation of QR code | Object |
| | Geolocation |

## Map 
|Responsibilities|Collaborators|
| --- | --- |
| To show the player’s location | QRHunter app |
| To show the location of nearby QR code(s) | QR code  |
|To display points of the nearby QR code(s) | Player |
| To display distance of the QR code(s) relative to the user| Geolocation |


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











