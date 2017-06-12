# Screenshots
### POST `/api/v1/snapshots`
All values should be strings.

`image`: Base64 encoded string of the image. Must be prefixed with `data:image/jpeg;base64,`

`robot_id`: The ID of the robot

`robot_name`: The name of the robot

`username`: The username of the sender

`caption`: The caption for the robot, if non is provided you should default to `No Caption`

Response will be a JSON object with information about the snapshot, including a URL to the image.

### GET `/internal`

### GET `/internal/robot/:id`

### POST `/api/v1/authenticate`
All values should be strings.

`username`: The username of the user you are trying to authenticate

`password`: The password of the user

The response will be either a string saying "Unauthorized" or a JSON response with information about the user.

### POST `/api/v1/accounts/robots`

### GET `/logout`

### GET `/api/v1/accounts`
Currently Broken

### POST `/api/v1/accounts/subscribe` and `/api/v1/accounts/unsubscribe`

### GET `/api/v1/accounts`