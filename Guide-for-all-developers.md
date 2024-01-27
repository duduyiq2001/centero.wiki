# Welcome to the centero wiki!
###  for build and run cloud function backend:
    set up firebase cli and emulator if not have done so: 
[tutorial](https://firebase.google.com/docs/emulator-suite/install_and_configure) 
(dont think you need to re init the firebase project)
###How to run backend on emulator:
``` 
bash
cd functions
npm install
npm run build
firebase emulators:start --import ./data --export-on-exit ./data
```
### How to run frontend on emulator:
```
flutter pub get
flutter run --dart-define=mode=dev
```
## How the system works:
>database schema<br>
>Residents


| field         | type                 |
|---------------|----------------------|
| id            | database assigned id |
| name          | String               |
| social        | String               |
| property_name | String               |
| unit_number   | integer              |
| uid           | String (user id)     |

>Managers


| field         | type                 |
|---------------|----------------------|
| id            | database assigned id |
| name          | String               |
| email         | String               |
| password      | String               |
| uid           | String (user id)     |


>clientstore


| field         | type                 |
|---------------|----------------------|
| id            | (uid)                |
| uid           | String(client id)    |
| device_token  | String               |



>managerstore


| field         | type                 |
|---------------|----------------------|
| id            | (uid)                |
| uid           | String(client id)    |
| device_token  | String               |


>callsession


| field         | type                 |
|---------------|----------------------|
| id            | (manager devicetoken)|
| client_token  | String               |




### this is how it works:
* client manager device token stored in their respective stores
* when client call manager, client calls the callrouting service to get one available manager
  * a client manager pair gets added to the callsession
  * FCM service will contact manager via device token 
  * manager will then get a notification from the FCM service
  * if manager accepts both client and manager enters a call
  * if manager declines then client get notified and the manager client pair will be dropped from the callsession

> Please look at all the issues listed because we still need to resolve them for the presentation


The code is modularized using the model-view-controller design philosophy.

## Frontend

The Flutter code is contained in the /lib/ directory.

The code is modularized as follows:

- `main.dart` is the app entry point.
- `themes.dart` defines the app's themes for consistent design.
- The `/controllers/` directory defines controller functions for:
  - Authentication
  - Call management
  - Data retrieval
  - HTTP connections
- The `/models/` directory defines the data models for:
  - Login responses
  - Manager Class
  - Resident Class
- The `/serializers/` directory defines the data serializers.
- The `/utility/` directory defines some utility functions for token management.
- The `/views/` directory defines the following views:
  - Manager Login
  - Manager Home
  - Resident Login
  - Resident Home
  - Footer
  - Notification

## Backend

The Firebase Cloud Functions code is contained in the /functions/src/ directory.

The code is modularized as follows:

- `index.ts` defines the Firebase Cloud Functions endpoints and functions.
- The `/controllers/` directory defines controller functions for accessing and updating the Firebase Firestore database.
  
### future work that might need to be done (for future centero developers)

    * As the call volume increase, and you guys need to scale, you might want to consider implementing some message queuing mechanism at the backend, to put the client on hold instead to directly tell them manager is not available. (Maybe RabbitMQ?)     
    * if you want to look for third party video solution to integrate into the app: https://www.agora.io/en/
