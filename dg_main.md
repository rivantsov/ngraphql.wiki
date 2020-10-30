# Building GraphQL API with NGraphQL
As the starting point we assume we have a business application with its own data model. We want to expose for reading all of the entities in the underlying application model. 

## Building the API Model
1. [Define GraphQL data types](dg_datatypes) as c# classes, interfaces, enums; define Query, Mutation, Subscription types. 
1. [Build resolver classes](dg_resolvers) with methods that implement the behavior of fields 'with parameters' or properties that require some supporting code. 
1. [Define the API module(s)](dg_modules_api), and register all types defined in previous steps, so that they are included into the final model. We will define mappings (entity <-> GraphQL type) in this step, and define and map the resolver methods. Define the top-level API class inherited from _GraphQLApi_ class representing the entire GraphQL API. 

## Running the GraphQL Server
At this point we have the API definition ready. We can start a GraphQL server; we will provide it with the API definition to run the API. 

```c#
  // at startup
  var app = new StarWarsApp();
  var api = new StarWarsApi(app);
  _server = new GraphQLServer(api); //save it in global singleton
  _server.Initialize();
```
To execute a query: 
```c#
  var req = new GraphQLRequest() { Query = "query { starships {name}}" };
  resp = await _server.ExecuteAsync(req);
  var data = resp.Data; // this is a name/value dictionary
  // don't forget to check resp.Errors
```

This server accepts GraphQL requests as .NET objects and returns responses as GraphQL objects as well. The response data is represented as trees of nested dictionaries. This server is not yet a Json-based Web/HTTP-enabled server; but it can be used in direct-call unit tests, to verify basic functionality. We will construct the HTTP server as a next step. 

## Starting the Http Server with ASP.NET-Core
To construct the HTTP server, we will add a reference to the _NGraphQL.Http_ package, and simply create an instanse of the Http server providing it with the plain server constructed in the previous step. 
```c#
  var app = new StarWarsApp();
  var api = new StarWarsApi(app);
  var server = new GraphQLServer(api); 
  server.Initialize();
```
and in startup class, Configure method: 
```c#
  public void Configure(IApplicationBuilder app) {
    app.UseGraphQLServer(Program.StarWarsHttpServer);
  }
```

We will hook this server with ASP.NET-core infrastructure to start the Web service. We can start a self-hosted web service inside a console or test application like this: 

```c#
    public static string ServiceUrl = "http://127.0.0.1:60000";

    private static void StartWebHost() {
      var hostBuilder = WebHost.CreateDefaultBuilder()
          .ConfigureAppConfiguration((context, config) => { })
          .UseStartup<Startup>()
          .UseUrls(ServiceUrl)
          ;
      _webHost = hostBuilder.Build();
      Task.Run(() => _webHost.Run());
      Debug.WriteLine("The service is running on URL: " + ServiceUrl);
    }
```
Our service creates 2 endpoints at the local host address: POST and GET, according to [recommendations here](https://graphql.org/learn/serving-over-http/). We can hit the GraphQL endpoint from a remote Http client; or we can play with the API using _Graphiql_ interactive testing tool. 

## Using Graphiql for interactive testing 
[Graphiql](https://www.gatsbyjs.com/docs/running-queries-with-graphiql/) is HTML/Js application that runs in browser and provides interactive UI for running GraphQL queries against the GraphQL server. What is cool is that it is just an HTML file - no any installation required. 

For testing your API you can grab the [grapiql.html from here](https://github.com/rivantsov/starwars/tree/master/Graphiql). Make sure you set the target GraphQL server URL in page source. 

Implement HTTP server for you GraphQL API as a console app. Run it, and then open the graphiql HTML page in browser and start running test queries.

```graphql
query {
  starships{name, length}
}
```

## Introspection
_NGraphQL_ engine fully supports [Introspection facility]() described by the specification. Try the query like this, just replace the type name with one of existing types: 

```graphql
query  {
  __type(name: "Droid") { 
  	fields {
      name
      type { displayName }
    }
  }
}
```
You will see the list of fields of the _Droid_ type. Notice the _displayName_ in the output - this is an extension of the standard in _NGraphQL_. The official implementation makes it quite tricky to fully unfold the type definition - the type is in fact a nested list. The _displayName_ field provides a standard type specification printout, like *\[int!\]!*, without need to unfold the entire tree (but you still can do if you want).

## Schema-first vs Code-first
Other GraphQL implementations provide so-called schema-first scenario - when you generate (almost) entire API code from the schema document. _NGraphQL_ does not support this - and this is by design. It turns out to construct a GraphQL API on top of the existing application you have to define many c# aspects (types, mappings, settings) that simply cannot be derived from a GraphQL schema. Rather, it is these c# assets that completely define the API schema (and its document). It is more straightforward process to start building these assets and then get the final schema document from the implementation.

## See also
[Batching (Data Loader)](dg_batching)

