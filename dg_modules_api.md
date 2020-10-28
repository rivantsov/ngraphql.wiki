# Assembling the API

## API Module
_NGraphQL_ uses two-level modular API structure. The API is composed of multiple modules, each defining API elements for a separate applicaton area. This simplifies construction of large APIs. Other GraphQL implementation use somewhat similar technique called 'schema stitching'. 

In fact some of the core _NGraphQL_ functionality is provided by system modules automatically included in the final API. The standard and extended _Scalar_ definitions are provided by the Core module. The introspection functionality is implmented by Introspection module. 

We will create a single _StarWarsApiModule_, with all of the API definitions and resolver classes registered with it. We inherit our module class from the base class _GraphQLApiModule_ and do most of the registration in the consructor:

```c#
   public class StarWarsApiModule: GraphQLModule {
    public StarWarsApiModule(GraphQLApi api): base(api) {
      // Register types
      RegisterTypes(
        typeof(IStarWarsQuery), typeof(IStarWarsMutation),
        typeof(Episode), typeof(LengthUnit), typeof(Emojis),
        typeof(ICharacter_), typeof(Human_), typeof(Droid_), 
        typeof(Starship_), typeof(Review_), typeof(SearchResult_), typeof(ReviewInput_)
        );
      //resolvers
      RegisterResolvers(typeof(StarWarsResolvers));

      // map app entity types to GraphQL Api types
      MapEntity<Human>().To<Human_>(h => new Human_() {
        Mass = h.MassKg, 
      });
      MapEntity<Droid>().To<Droid_>();
      MapEntity<Starship>().To<Starship_>();
      MapEntity<Review>().To<Review_>();
      MapEntity<Character>().To<ICharacter_>();
      MapEntity<NamedObject>().ToUnion<SearchResult_>();      
    }   
  }
```

We do three things here: register all data model types, register resolvers, and map the applicaton entities to API data types. 
Types and resolver classes registration is straightforward - just calling the corresponding method.


## Mapping App Entities to GraphQL types
The _MapEntity_ method maps the application entity *(Droid)* to the API class *(Droid\_)* representing the GraphQL Object type. The engine maps all matching properties by name. Whenever the resolver method returns an entity *Droid*, the engine uses mapping information to pickup the properties for the output selection set over *Droid\_* output type. 

In some cases mapping by name does not work, like with Mass/MassKg properties. In this case we provide mapping expressions to be used for the output property.

Overall, the mappings work together with resolvers - each field in the output Object type must have either mapping (default or with expression) or a resolver method. Otherwise the engine will indicate an error at initialization.  

## API Definition - StarWarsApi class
The final GraphQL API definition is represented by an API class - a subclass of the _GraphQLApi_. The main role of this class is to register all API modules that compose the API: 
 
```c#
  public class StarWarsApi: GraphQLApi {
    public readonly StarWarsApp App; 
    public readonly StarWarsApiModule MainModule; 

    public StarWarsApi(StarWarsApp app) {
      App = app; 
      MainModule = new StarWarsApiModule(this);
      this.RegisterModule(MainModule); 
    }
  }
```
We pass an instance of the app to the constructor and save it in the public field. Resolvers can reach this field - the engine provides them with the _StarWarsApi_ instance through context objects; the resolvers use the app object to access the actual data. The GraphQL API definition is completed, we are ready to start the server. 

Creating the API class completes the process of defining the GraphQL API. We now can use it in applications - to create the server instance and start serving the queries. 

