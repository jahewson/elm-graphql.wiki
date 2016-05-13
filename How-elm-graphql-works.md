You can find this example at [elm-graphql-demo](https://github.com/jahewson/elm-graphql-demo), with full build instructions.

## GraphQL Schema

We start with a [GraphQL schema](http://graphql.org/docs/typesystem/), which **elm-graphql** automatically fetches from the live GraphQL endpoint using an [introspection query](http://graphql.org/docs/introspection/).

```es6
interface Character {
  id: String!
  name: String
  friends: [Character]
  appearsIn: [Episode]
}

type Droid implements Character {
  id: String!
  name: String
  friends: [Character]
  appearsIn: [Episode]
  primaryFunction: String
}

enum Episode {
  NEWHOPE
  EMPIRE
  JEDI
}

type Human implements Character {
  id: String!
  name: String
  friends: [Character]
  appearsIn: [Episode]
  homePlanet: String
}

type Query {
  hero(episode: Episode): Character
  human(id: String!): Human
  droid(id: String!): Droid
}
```

## GraphQL Queries

Before we can generate Elm code, we need some actual GraphQL queries. We create a `StarWars.graphql` file containing named queries which we want to execute against our schema. In this example we have just one query, `queryFriends`, which takes an `id` parameter.

```scala
query queryFriends($id: String!) {
    human(id: $id) {
        name
        appearsIn
        friends {
            name
        }
    }
}
```

#### Why do we need the queries?
You might wonder why we don't generate an Elm module given only a GraphQL schema. Firstly, it's nicer to write GraphQL queries in GraphQL, as they're already type safe, can be written using [GraphiQL](https://github.com/graphql/graphiql) and can be shared with other non-Elm users. Secondly, we'd end up with infinite types; look at the`Character` interface our schema, it defines the field `friends: [Character]`, which is recursive and so can't be translated to an Elm record.

## Elm Module

Next we run **elm-graphql** which takes our queries and cross-references them against the schema, producing an Elm module with types for each query, as well as functions to decode the JSON results. Here's what the generated code looks like:

```elm
module GraphQL.StarWars (queryFriends, QueryFriendsResult, Episode) where

import Task exposing (Task)
import Json.Decode exposing (..)
import Json.Encode exposing (encode, object)
import Http
import GraphQL exposing (apply)

type Episode
    = NEWHOPE
    | EMPIRE
    | JEDI


url : String
url =
    "http://localhost:8080/graphql"


type alias QueryFriendsResult =
    { human :
        { name : Maybe String
        , appearsIn : List Episode
        , friends :
            List { name : Maybe String
            }
        }
    }


queryFriends : { id: String } -> Task Http.Error QueryFriendsResult
queryFriends params =
    let query = """query queryFriends($id: String!) { human(id: $id) { name appearsIn friends { name } } }""" in
    let params =
            object
                [ ("id", Json.Encode.string params.id)
                ]
    in
    GraphQL.query url query "queryFriends" (encode 0 params) queryFriendsResult


queryFriendsResult : Decoder QueryFriendsResult
queryFriendsResult =
    map QueryFriendsResult ("human" :=
        (map (\name appearsIn friends -> { name = name, appearsIn = appearsIn, friends = friends }) (maybe ("name" := string))
        `apply` ("appearsIn" := list episode)
        `apply` ("friends" :=
        (list (map (\name -> { name = name }) (maybe ("name" := string)))))))


episode : Decoder Episode
episode =
    customDecoder string (\s ->
        case s of
            "NEWHOPE" -> Ok NEWHOPE
            "EMPIRE" -> Ok EMPIRE
            "JEDI" -> Ok JEDI
            _ -> Err "Unknown Episode")
```

This module relies on some fairly minimal helper code in [GraphQL.elm](https://github.com/jahewson/elm-graphql/blob/master/src/GraphQL.elm). Notice that the shape of the `QueryFriendsResult` type reflects
the shape of our query.

We can now create an HTTP Task to execute our query and return a type safe result by simply writing:

```elm
StarWars.queryFriends { id = "1000" }
```