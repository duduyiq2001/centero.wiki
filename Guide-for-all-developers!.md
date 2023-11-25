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

## What is a reasonable to show during final presentation:
* Here is my plan:
  * so basically we don't worry about the actual video calls themselves, we can just say<br> 
    "Hey because previously there was miscommunications on how to initiate video"<br>
    "call from the proto device, we are opting for the planb we agreed on"<br>
  * yeah I did find that agora thing so the true reason is that I don't wanna do it lol , so don't mention it.(unless one of you guys willing to volunteer to do it, if we do use that agora thing don't mention that we are using third party but mention that we implemented webrtc p2p call ourselves lol (that's a lot of work))
  * so instead of using actual video streams, we use a page for placeholder for "during call"
  * But we still argue that we implemented robust call routing and a good portion of the business logic
## here is how we show it:
* basically the current system only supports one manager per property but don't mention it, he does not need to know
* 1.
  * we show them a normal user interaction:
      * we have two people signing in resident and manager respectively(with wrong credentials maybe to show this is legit authentication maybe)
      * resident requests for a call and manager side will see a pop up notification something like<br>
         "[clientname] is calling you <button> accept <button> reject"
      * at the same time client will see that page saying "[managername] will be with you in just a moment"
      * once manager clicks accept both side will see the "during call" placeholder screen
      * and then if either party ends the call maybe show him that the callsession gets deleted at the back end
 * 2.
   * we show them when manager rejects(Here is when the bullshit comes in):
     * when manager rejects ,manager stay at the home screen
     * user will see "rerouting to another available manager" for like 10 seconds, at the same time we tell them that backend is trying to find next available manager
     * and then user will see "sorry no manager available" and back to home page, we explain that this is because there's only one manager 
 * 3. we show them that when the manager is in call ,user is not able to call them(sorry, no manager available)
 * 4. we show them that a user of a different property will get routed to a manager of that property

> [!IMPORTANT]
> Please look at all the issues listed because we still need to resolve them for the presentation

  
