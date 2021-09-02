# Pawty Trainer Backend GraphQL Mutations

## Create a user record:
````
mutation {
  createUser(
    input: {
      name: "User1"
      }
    ) {
    user {
      id
      name
    }
  }
}
````

## Create a dog record:
````
mutation {
  createDog(
    input: {
      userId: #{user.id}
      name: "Roger"
      breed: "Poodle"
      age: 9
      }
    ) {
    dog {
      id
      name
      breed
      age
      user {
        id
        name
      }
    }
  }
}
````

## Update a dog record:
````
mutation {
  updateDog(
    input: { 
      id: #{dog.id}, 
      name: "Fido", 
      age: "3", 
      breed: "Aussie"
    }) {
    dog {
      id
      user {
        name
    }
      name
      breed
      age
    }
  }
}
````

## Delete a dog record:
````
mutation {
  destroyDog(
    input: {
      id: #{dog.id}
    }
  ) {
      id
    }
}
````

## Create an event record:
````
mutation {
  createEvent(
    input: {
      name: "Potty training"
      dogId: #{dog.id}
      completed: false
      eventDatetime: "2021-08-27"
    }
  ) {
    event {
      id
      dogId
      dog {
        id
        name
        breed
        age
        user {
          name
        }
      }
      name
      completed
      eventDatetime
    }
  }
}
````

## Update an event record:
````
mutation {
  updateEvent(
    input: { 
      id: #{event.id}, 
      name: "run", 
      completed: false, 
      eventDatetime: "2001-09-11"}) {
      event {
        id
        name
        completed
        dogId
        dog {
          id
          name
          breed
          age
        user {
          name
        }
      }
    }
  }
}
````

## Delete an event record:
````
mutation {
  destroyEvent(
    input: {
      id: #{event.id}
    }
  ) {
      id
    }
}
````