This middleware reads the user JWT token from the request and verifies it with the database.
> 1. if a user is valid it will return the `200` status code with user data in JSON.

> 2. if the token does not match with database it will return the `401` status code with `{ error: "Unauthorized: Token does not match" }`

> 3. if the token does not found in your request it will return the `401` status code with `{ error: "Unauthorized: No token provided" }`
