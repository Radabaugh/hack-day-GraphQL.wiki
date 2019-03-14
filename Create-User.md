# Create User
This mutation will create a user with the specified name, email and password. (Assuming the email hasn't been used to create a user before)
```
mutation {
  createUser(
    name: "Radoslav Stankov",
    authProvider: {
      email: {
        email: "rado@example.com",
        password: "123456"
      }
    }
  ) {
    id
    email
    name
  }
}
```