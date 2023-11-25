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

