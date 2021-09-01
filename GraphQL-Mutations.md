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