Pawty Trainer Backend Wiki on GraphQL

Query for one user:
````
query {
  user(
    id: "#{user.id}"
  ) {
      id
      name
    }
}

````

Query for multiple users:
````
query {
  users {
    id
    name
  }
}
````

Query for one dog:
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

Query for multiple dogs:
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

Query for one specific event:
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

Query for multiple events:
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