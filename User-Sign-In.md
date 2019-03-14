# User Sign In
The following mutation will allow a user to sign in, and return a token they can use to verify their identity.
```graphql
mutation {
  signinUser(
    email: {
      email: "rado@example.com",
      password: "123456"
    }
  ) {
    token,
    user {
      id
    }
  }
}
```