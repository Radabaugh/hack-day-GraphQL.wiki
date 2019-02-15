#### Create Links with Rails Console
Open the rails console with `rails c` (You can also create links with [mutations](https://github.com/Radabaugh/hack-day-GraphQL/wiki/Create-and-Query-Links-with-GraphiQL#creating-links-with-mutations))
```bash
irb(main):001:0> Link.create url: 'http://graphql.org/', description: 'The Best Query Language'
irb(main):002:0> Link.create url: 'http://dev.apollodata.com/', description: 'Awesome GraphQL Client'
irb(main):003:0> exit
```