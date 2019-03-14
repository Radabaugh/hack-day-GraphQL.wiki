# Creating Links with Mutations
Put the code below into the left panel of GraphiQL, and press the `play` button.
```graphql
mutation {
  createLink(
    url: "http://npmjs.com/package/graphql-tools",
    description: "Best tools!"
  ) {
    id
    url
    description
  }
}
```

You can expect to see output that looks like this:
```graphql
{
  "data": {
    "createLink": {
      "id": "3",
      "url": "http://npmjs.com/package/graphql-tools",
      "description": "Best tools!"
    }
  }
}
```

## Trying Out Queries with GraphiQL
Try out a simple query like:
```graphql
{
  allLinks{
    id
    url
    description
  }
}
```

You can expect to see output that looks like this:
```graphql
{
  "data": {
    "allLinks": [
      {
        "id": "1",
        "url": "http://graphql.org/",
        "description": "The Best Query Language"
      },
      {
        "id": "2",
        "url": "http://dev.apollodata.com/",
        "description": "Awesome GraphQL Client"
      },
      {
        "id": "3",
        "url": "http://npmjs.com/package/graphql-tools",
        "description": "Best tools!"
      }
    ]
  }
}
```
## Create Links while signed in
After a user is signed in, their user information will populate the `postedBy` data.
```graphql
mutation {
  createLink(
    url: "http://npmjs.com/package/graphql-tools",
    description: "Best tools!"
  ) {
    id
    url
    description
    postedBy {
      id
      name
    }
  }
}
```
