Welcome to the Introspecition-Social-Network-API wiki!

***

## User Routes
**WHERE ```{{apiURL}}``` is your root API URL.** </br>

***

### Retrieve Existing Users Endpoint
```GET {{apiURL}}/api/users/``` </br>

This ```GET``` route lets you make a query to our Mongo database to retrieve a list of existing users in the database. 

**Sample Request:**
```
curl --location --request GET 'localhost:3001/api/users/'
```

**Sample Response:**
```
{
    "_id": "6301b3772f448f8c81a9236d",
    "username": "tomRiddle",
    "email": "testEmail5@email.com",
    "friends": [
        "6301b3772f448f8c81a92366"
    ],
    "thoughts": [
        "6301b3772f448f8c81a92357",
        "6301b3772f448f8c81a92358"
    ],
    "friendCount": 1,
    "id": "6301b3772f448f8c81a9236d"
}
```
***

### Retrieve a Single User Record
```GET {{apiURL}}/api/users/:userId``` </br>

This ```GET``` route lets you send a ```userId``` in your request that retrieves a user record that matches the specified user ID. 

**Sample Request:**

```
curl --location --request GET 'localhost:3001/api/users/:userId'
```

**Sample Response:**

```
{
    "user": {
        "_id": "6301b3772f448f8c81a9236d",
        "username": "tomRiddle",
        "email": "testEmail5@email.com",
        "friends": [
            "6301b3772f448f8c81a92366"
        ],
        "thoughts": [
            "6301b3772f448f8c81a92357",
            "6301b3772f448f8c81a92358"
        ]
    }
}
```

If an invalid ```userId``` is sent in your request you will see a 500 error code and a message indicating that we could not find the user.

***

### Create a New User Record
```POST {{apiURL}}/api/users/``` </br>

This ```POST``` route lets you create a new user record by sending a ```username``` and ```email``` in the body of your request. 

**Sample Request:**

```
curl --location --request POST 'localhost:3001/api/users/' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username": "someUsername",
    "email": "someEmail@email.com"
}'
```

**Sample Response:**
```
{
    "username": "someUsername",
    "email": "someEmail@email.com",
    "thoughts": [],
    "friends": [],
    "_id": "630272f4c965566ab0563731",
    "__v": 0,
    "friendCount": 0,
    "id": "630272f4c965566ab0563731"
}
```

The API request validates the request to make sure that you include a ```username``` and ```email``` in the request body. If the user already exists we will also return an error message. 

***

### Update an Existing User Record
```PUT {{apiURL}}/api/users/:userId``` </br>

This ```PUT``` route will update an existing user record. This route, lets you send a ```userId``` as query parameter and lets you update the ```username``` and ```email``` data fields of the respective user record.

**Sample Request:**
```
curl --location --request PUT 'localhost:3001/api/users/userId' \
--header 'Content-Type: application/json' \
--data-raw '{
  "username": "someUsername",
  "email": "someEmail@email.com"
}'
```

**Sample Response:**
```
{
    "_id": "63027719b36c214e66853f33",
    "username": "someUsername",
    "email": "someEmail@email.com",
    "friends": [
        "63027719b36c214e66853f2c"
    ],
    "thoughts": [
        "63027719b36c214e66853f1b",
        "63027719b36c214e66853f1c"
    ],
    "friendCount": 1,
    "id": "63027719b36c214e66853f33"
}
```

If you send an invalid ```userId``` in your request you will get an error message indicating that there is no user with that user ID. If your put request does not include any new user information, the user record is not updated.

***

### Delete an Existing User Record
```DELETE {{apiURL}}/api/users/:userId``` </br>

This ```DELETE``` route will delete an existing user record. The user record of the supplied user ID will be deleted.

**Sample Request:**

```
curl --location --request DELETE 'localhost:3001/api/users/someUserID'
```

**Sample Response:**

```
{
    "message": "User: tomRiddle deleted. Thoughts for this user deleted as well."
}
```

If your request includes an invalid ```userId```, you will see an error message indicating that the user does not exist. 

***

### Add Friend to User Record
```POST {{apiURL}}/api/users/:userId/friends/:friendId``` </br>

This ```POST``` route allows you to add a friend to an existing user record. This route takes two parameters, the ```userId``` of the user record that we will be updating and the ```friendId``` of the "friend" that will be added to the users "friends" array. 

**Sample Request:**

```
curl --location --request DELETE 'localhost:3001/api/users/someUserId/friends/someFriendId'
```

**Sample Response:**

```
{
    "Message": "User friend list has been updated successfully."
}
```

If we are not able to locate a user with the entered ```userId``` you will get an error indicating that the user does not exist. 

***

### Delete Friend from User Record
```DELETE {{apiURL}}/api/users/:userId/friends/:friendId``` </br>

The ```DELETE``` route, allows you to remove a friend from a specific user's friends list. This route, requires that you supply a ```userId``` to identify the user whose record we will be looking at and the ```friendId``` of the user that will be removed from the user's friend's list. 

**Sample Request:**

```
curl --location --request DELETE 'localhost:3001/api/users/someUserId/friends/someFriendId'
```
**Sample Response:**

```
{
    "Message": "Friend removed from user's friend list."
}
```

If the user ID does not exist, we will issue an error indicating that the user record could not be found. 

***

## Thought Routes
**WHERE {{apiURL}} is your root API URL.**
```Base URL: {{apiURL}}/api/thoughts```

***

### Get All User Thoughts
```GET {{apiURL}}/api/thoughts/``` </br>

This ```GET``` route retrieves all of the user thoughts that are stored in our database. 

**Sample Request:**

```
curl --location --request GET 'localhost:3001/api/thoughts/' 
```

**Sample Response:**

```
{
    "thoughts": [
        {
            "_id": "63028b19ae5160444485bc05",
            "thoughtText": "Dozens of strangers have photographed your front door.",
            "username": "testUser1",
            "createdAt": "2022-08-21T19:44:25.957Z",
            "reactions": [
                {
                    "reactionBody": "🤣",
                    "username": "testUser1",
                    "_id": "63028b19ae5160444485bc32",
                    "reactionId": "63028b19ae5160444485bc33",
                    "createdAt": "2022-08-21T19:44:25.984Z"
                }
            ],
            "reactionCount": 1,
            "id": "63028b19ae5160444485bc05"
        },
```

### Retrieve a Single User Thought
```GET {{apiURL}}/api/thoughts/:thoughtId``` </br>

This ```GET``` route allows us to retrieve the data associated to a single thought by it's associated ID. 

**Sample Request:**

```
curl --location --request GET 'localhost:3001/api/thoughts/someThoughtID'
```

**Sample Response:**

```
{
    "_id": "630298946135bedc6bf22946",
    "thoughtText": "It's disappointing to think that human babies stay small for many annoying years, but pets go through their cute and small phase in less than a year.",
    "username": "testUser1",
    "createdAt": "2022-08-21T20:41:56.169Z",
    "reactions": [
        {
            "reactionBody": "🤯",
            "username": "testUser1",
            "_id": "630298946135bedc6bf22973",
            "reactionId": "630298946135bedc6bf22974",
            "createdAt": "2022-08-21T20:41:56.373Z"
        }
    ],
    "reactionCount": 1,
    "id": "630298946135bedc6bf22946"
}
```

If we are not able to locate a thought that matches the ID in your request, we will return an error. 

***

### Create a Thought

```POST {{apiURL}}/api/thoughts/``` </br>

This ```POST``` route allows you to create a user thought in our database. When making this request you need to suppled the ```thoughtText``` of your thought and a ```username``` so that we can associate the thought to a user. 

**Sample Request:**

```
curl --location --request POST 'localhost:3001/api/thoughts/' \
--header 'Content-Type: application/json' \
--data-raw '{
    "thoughtText": "Add your thought text here",
    "username": "someUsername"
}'
```

**Sample Response:**

```
{
    "thoughtText": "Add your thought text here",
    "username": "someUsername",
    "_id": "630299f8ab4ec1438244b1cf",
    "createdAt": "2022-08-21T20:47:52.529Z",
    "reactions": [],
    "__v": 0,
    "reactionCount": 0,
    "id": "630299f8ab4ec1438244b1cf"
}
```

If you don't include the necessary information in this request we will issue an erroring requesting that you add the necessary information. 

***

### Update an Existing User Thought

```PUT {{apiURL}}/api/thoughts/:thoughtId``` </br>

This ```PUT``` route allows you to update the information of an existing thought. To update this information you will need to make a query that includes a ```thoughtId``` and the data that needs to be updated. 

**Sample Request:**

```
curl --location --request PUT 'localhost:3001/api/thoughts/someThoughtID' \
--header 'Content-Type: application/json' \
--data-raw '{
    "thoughtText": "This thought has been updated through Postman",
    "username": "testUser1"
}'
```

**Sample Response:**

```
{
    "_id": "630298946135bedc6bf22946",
    "thoughtText": "This thought has been updated through Postman",
    "username": "testUser1",
    "createdAt": "2022-08-21T20:41:56.169Z",
    "reactions": [
        {
            "reactionBody": "🤯",
            "username": "testUser1",
            "_id": "630298946135bedc6bf22973",
            "reactionId": "630298946135bedc6bf22974",
            "createdAt": "2022-08-21T20:41:56.373Z"
        }
    ],
    "reactionCount": 1,
    "id": "630298946135bedc6bf22946"
}
```

If we are not able to find an existing thought that matches the provided thought ID, we will issue an error message as part of our response. 

*** 

### Delete Existing Thought

```DELETE {{apiURL}}/api/thoughts/:thoughtId``` </br>

This ```DELETE``` route, will allow you to delete an existing thought associated to the thought ID in your query. 

**Sample Request:**
```
curl --location --request DELETE 'localhost:3001/api/thoughts/someThoughtID'
```

**Sample Response:**

```
{
    "message": "Thought deleted successfully"
}
```

If we are not able to locate a thought associated to the ID in the request, we will return an error message indicating that you need to enter a valid ID. 

***

### Add a Reaction to an Existing Thought

```POST {{apiURL}}/api/thoughts/:thoughtId/reactions/``` </br>

This ```POST``` route, allows you to add a reaction to an existing thought. To add a reaction you need to provide a valid thought ID that can be used to insert the reaction into an existing thought. Your request body generates a new entry on the "reactions" array of the thought object. 

**Sample Request:**

```
curl --location --request POST 'localhost:3001/api/thoughts/someThoughtId/reactions' \
--header 'Content-Type: application/json' \
--data-raw '{
    "reactionBody": "OMG this reaction was created through Postman",
    "username": "postmanUser"
}'
```

**Sample Response:**

```
{
    "_id": "630298946135bedc6bf22947",
    "thoughtText": "Vampires dress really well for not seeing themselves in the mirror.",
    "username": "testUser1",
    "createdAt": "2022-08-21T20:41:56.169Z",
    "reactions": [
        {
            "reactionBody": "OMG this reaction was created through Postman",
            "username": "postmanUser",
            "_id": "63029d1dab4ec1438244b1d5",
            "reactionId": "63029d1dab4ec1438244b1d6",
            "createdAt": "2022-08-21T21:01:17.986Z"
        }
    ],
    "reactionCount": 1,
    "id": "630298946135bedc6bf22947"
}
```

If a thought does not exist, we will return an error indicating that you need to provide a valid thought ID. 

***

### Delete an Existing Reaction from an Existing Thought

```DELETE {{apiURL}}/api/thoughts/:thoughtId/reactions/:reactionId``` </br>

This ```DELETE``` route allows you to delete an existing reaction that has been associated to a thought. To delete the reaction, you need to supply a valid ```reactionId``` and a valid ```thoughtId```. The thought ID is used to locate the thought object that contains the reaction and the reaction ID is used to remove the specific reaction object from the thought object. 

**Sample Request:**

```
curl --location --request DELETE 'localhost:3001/api/thoughts/someThoughtId/reactions/someReactionId'
```

**Sample Response:**

```
{
    "_id": "630298946135bedc6bf22947",
    "thoughtText": "Vampires dress really well for not seeing themselves in the mirror.",
    "username": "testUser1",
    "createdAt": "2022-08-21T20:41:56.169Z",
    "reactions": [],
    "reactionCount": 0,
    "id": "630298946135bedc6bf22947"
}
```

If we are not able to locate the thought, we will return an error message. 

***