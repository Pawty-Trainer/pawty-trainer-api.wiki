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