Pawty Trainer Backend Wiki on GraphQL

Query for one user:
````
query {
 user(id: "#{@user.id}") {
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
  dog(id: "#{@dog.id}") {
    id
    userId
    user {
      name
      }
    name
    breed
    age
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