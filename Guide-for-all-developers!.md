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

## What is a reasonable to show during final presentation:
* Here is my plan:
  * so basically we don't worry about the actual video calls themselves, we can just say<br> 
    "Hey because previously there was miscommunications on how to initiate video"<br>
    "call from the proto device, we are opting for the planb we agreed on"<br>
  * yeah I did find that agora thing so the true reason is that I don't wanna do it lol , so don't mention it
  * so instead of using actual video streams, we use a page for placeholder for "during call"
  * But we still argue that we implemented robust call routing and a good portion of the business logic
## here is how we show it:



  
