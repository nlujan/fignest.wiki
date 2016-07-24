Each event is represented as a "room" of users. User data is similar to the API model, with a few additional properties:

###### User Representation
```js
{
  "_id": (String) Id of user,
  "displayName": (String, optional) Display name,
  "email": (String, optional) Email,
  "facebook": {
    "name": (String) Name from facebook,
    "id": (String) Id from facebook,
    "email": (String) Email from facebook
  },
  "createdAt": (Date) Creation date,
  "status": (String) One of ["waiting", "ready", "done"],
  "level": (Number) Current user progression,
  "message": (String) Last message sent by user,
  "hasMessage": (Boolean) Whether the last action from the user was a message send
}
```

### Emitted Events

```js
// Emitted to everyone when a user joins a room.
name: "status"
data: (Array) <User>
```

```js
// Emitted to everyone when all users have joined the room.
name: "start"
data: null
```

```js
// Emitted to everyone (except current user) when a user submits progress.
name: "progress"
data: <User>
```

```js
// Emitted to everyone when a user submits progress or has finished the event.
name: "progressAll"
data: (Array) <User>
```

```js
// Emitted to everyone when all users have finished the event.
name: "finish"
data: (Array) <User>
```

### Listening Events
```js
// Listening for when a user joins a room.
name: "join"
data: {
  "userId": (String) Id of user,
  "eventId": (String) Id of event
}
```

```js
// Listening for any user activity (level or message).
name: "progress"
data: {
  "userId": (String) Id of user,
  "eventId": (String) Id of event,
  "level": (Number, optional) New level progression of user,
  "message": (String, optional) Message sent by user
}
```

```js
// Listening for when a user finishes an event.
name: "done"
data: {
  "userId": (String) Id of user,
  "eventId": (String) Id of event
}
```
