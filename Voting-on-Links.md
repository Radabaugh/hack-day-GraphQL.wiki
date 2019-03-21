# Users can Vote on Links
The following mutation will "vote" for link 5 with the current user.
```graphql
mutation {
  createVote(linkId:"5") {
    link {
      description
    }
    user {
      name
    }
  }
}
```
## See Votes on All Links
```graphql
{
  allLinks{
    url
    description
    votes {
      id
    }
  }
}
```

## See What Links Users are Voting on
```graphql
query {
  allLinks {
    id
    postedBy {
      name
      votes {
        link {
          description
        }
      }
    }
  }
}
```