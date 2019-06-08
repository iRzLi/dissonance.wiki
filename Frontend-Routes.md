# Frontend Routes
The components are organized as follows:
* `Root`
  * `App`
    * (main component goes here)

main component: 
* `/`
  * `splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/channel/:serverId`
  * `server showed along with all rooms inside that server`
  * `only for logged in users`
  * `shows all messages for a selected room that is within the server`