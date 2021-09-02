# Pawty Trainer Backend Wiki on GraphQL

## Query for one specific user record:
````
query {
  user(
    id: "1"
  ) {
      id
      name
    }
}
````

### Response to request for one specific user record:
````
{
  "data": {
    "user": {
      "id": "1",
      "name": "Sheev Palpatine"
    }
  }
}
````

Query for all users records:
````
query {
  users {
    id
    name
  }
}
````

Query for one specific dog record:
````
query {
  dog(id: "#{dog.id}") {
    id
    name
    breed
    age
    userId
    user {
      name
    }
  }
}
````

Query for all dogs records:
````
query {
  dogs {
    id
    name
    breed
    age
    userId
    user {
      name
    }
  }
}
````

Query for one specific event record:
````
query {
  event(id: "#{event1.id}") {
    id
    name
    completed
    eventDatetime
    dogId
    dog {
      name
      breed
      age
      userId
      user {
        name
      }
    }
  }
}
````

Query for all events records:
````
query {
  events {
    id
    name
    completed
    eventDatetime
    dogId
      dog {
        name
        breed
        age
        userId
        user {
          name
      }
    }
  }
}
````