Pawty Trainer Backend GraphQL Mutations

Create a user:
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

Create a dog:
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