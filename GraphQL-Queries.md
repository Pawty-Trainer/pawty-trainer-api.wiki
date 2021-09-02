# Pawty Trainer Backend Wiki on GraphQL

## Query / request for one specific user record:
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
### Response to query / request for one specific user record:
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

## Query for all users records:
````
query {
  users {
    id
    name
  }
}
````
### Response to query / request for all users records:
````
{
  "data": {
    "users": [
      {
        "id": "1",
        "name": "Sheev Palpatine"
      },
      {
        "id": "2",
        "name": "Poe Dameron"
      },
      {
        "id": "3",
        "name": "Maz Kanata"
      },
      ....
    }
  ]
}
````

## Query / request for one specific dog record:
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
### Response to query / request for one specific dog record:
````
{
  "data": {
    "dog": {
      "id": "1",
      "name": "Teddy",
      "breed": "Aussie",
      "age": 92,
      "userId": 1,
      "user": {
        "name": "Sheev Palpatine"
      }
    }
  }
}
````

## Query / request for all dogs records:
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
### Response to query / request for all dogs records:
````
{
  "data": {
    "dogs": [
      {
        "id": "2",
        "name": "Daisy",
        "breed": "Appenzeller",
        "age": 14,
        "userId": 1,
        "user": {
          "name": "Sheev Palpatine"
        }
      },
      {
        "id": "3",
        "name": "Murphy",
        "breed": "Cocker Spaniel",
        "age": 16,
        "userId": 1,
        "user": {
          "name": "Sheev Palpatine"
        }
      },
      {
        "id": "4",
        "name": "Spike",
        "breed": "Labrador",
        "age": 21,
        "userId": 1,
        "user": {
          "name": "Sheev Palpatine"
        }
      },
      {
        "id": "5",
        "name": "Sugar",
        "breed": "English Hound",
        "age": 18,
        "userId": 1,
        "user": {
          "name": "Sheev Palpatine"
        }
      },
      {
        "id": "6",
        "name": "Cooper",
        "breed": "Coonhound",
        "age": 18,
        "userId": 2,
        "user": {
          "name": "Poe Dameron"
        }
      },
      ....
    }
  ]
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