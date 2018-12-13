## Responsibilities
This route is responsible for creating new message entries in the Message table that can eventually be polled by the recipient when he/she is online. New entries will only be created if the requester has supplied a valid JSON web token. 

## Code Components
The functionality of this route is encapsulated in the `send_message_controller.js`

### Arguments
* **body**: the JSON object received from the body of REST API request from the client
* **token**: the plaintext password of the user attempting to login
* **database**: a database object (specified by `database.js`) that provides the interface to the SQLite database
* **jwt**: an object that interfaces to the `token.js` file and can be invoked to verify tokens
* **res**: the response object that allows the controller to send the server response
