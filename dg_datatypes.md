## GraphQL API - data model
The GraphQL API is defined by a set of type definitions; you can see these types in the API Schema document. With _NGraphQL_ you define these types using .NET classes and interfaces that closely match what you see in the GraphQL schema (no lengthy expression chains to define a single field like in other .NET GraphQL solutions!). 

In the following sections we will discuss how the _GraphQL_ API elements are defined through c# declarations and code. All of the c# types defining the GraphQL types are in [this folder](https://github.com/rivantsov/starwars/tree/master/StarWars.Api/Types).

Before we can start coding the API classes in our GraphQL API project, we need to add a reference to _NGraphQL_ nuget package. Once it's done, we need to add a reference to the namespace:

```c#
using NGraphQL.CodeFirst;
```  

Most of the types you need to define the API model are in this namespace.

### Enums 
GraphQL enums can be represented directly by c# enums. You can make new enums, or you can directly use the enums from the applicaiton layer - that's what we gonna do in our API. We will use _Episode_, _LengthUnit_, _Emojis_ defined in the app and register them directly with the API definition. 

GraphQL enums (in schema and queries) look quite differently from c# enums. The values are ALL_CAPS style; in the output JSON data, enum values are represented as quoted string constants. Luckily, _NGraphQL_ handles the conversion automatically. For the _Episode.NewHope_ c# value will be translated to/from "NEW_HOPE" constant. The other nice feature is Xml comments handling - they will be automatically attached as descriptions to the GraphQL enum definition.

There is an important case with GraphQL enums - multi-valued fields, these are often used in samples and documentation. They are defined as arrays of enums. The direct equivalent of this concept is c# _Flags_ enums, decorated with _FlagsAttribute_ with each value explicitly assigned a single-bit integer constant. The _NGraphQL_ engine helps here as well - all c# enums marked as Flags are automatically translated to enum arrays in field and argument definitions. 

### Object types
These are the main data container types, they are used to return complex data in response from the server. We have _Human_, _Droid_, _Starship_, _Review_ data types in out app. To expose them as GraphQL types, we need to define c# classes with similar names and properties. Here is how we define a class for a _Sharship_ app type: 

```c#
  /// <summary>A starship. </summary>
  [ObjectType]
  public class Starship_ {
    /// <summary>The ID of the starship </summary>
    [Scalar("ID")]
    public string Id { get; set; }

    /// <summary>The name of the starship </summary>
    public string Name { get; set; }

    /// <summary>Length of the starship, along the longest axis </summary>
    [GraphQLName("length")]
    public float? GetLength(LengthUnit unit = LengthUnit.Meter) { return default; }

    /// <summary> </summary>
    [Null] public float[][] Coordinates;
  }
```

First thing to notice - we see a lot of Xml comments - these will appear as descriptions in the GraphQL schema document. 

> Make sure you **enable generation of XML documentation file in project properties** if you want _NGraphQL_ to find Xml comments and copy them into GraphQL descriptions. 

The class is decorated with the \[ObjectType\] attribute - this is to distinguish it from input type classes discussed later. The class name ends with underscore (_) character - to avoid collision with the _Starship_ class defined in the application. This character will be automatically stripped by _NGraphQL_ engine. You can use the same name, this class is in a different namespace than application's _Starship_ class, but we prefer and recommend this approach with extra underscore for GraphQL types, to avoid occasional name collisions and confusion. We follow this convention for all types in our API.

As for the names of the fields/properties, these will be automatically converted to camelCase. You can explicitly specify the name of any type, field or argument using GraphQLName attribute - like for _GetLength_ method above. 

Next is the _Id_ property with the _Scalar_ attribute. _NGraphQL_ engine maps primitive types to scalars automatically, choosing the best match. But in case of the _Id_ property, the default mapping would be to String scalar type. But what we need it to map it to a special string-like scalar defined by the [_Relay_](https://relay.dev/docs/en/introduction-to-relay) library. _ID_ is simply a string that is used as a key and therefore has a promise of uniqueness between objects. With the _Scalar_ attribute we can designate a specific scalar among defined by the system.  
 
GraphQL schema is explicit about nullability of fields. _NGraphQL_ assumes that value types and strings are non-nullable by default - unless you add a \[Null\] attribute, like in _Coordinates_ field; this marks field type as nullable. Nullable value types like _float?_ (return type of _GetLength_) are mapped to nullable GraphQL types (without ! decorator), you do not need to add _Null_ attribute for these types.

Finally let's look at _GetLength_ method. GraphQL allows Object type fields to have arguments; these are expressed as c# methods in the definition class. All the elements of c# method will be translated into the field definition in GraphQL type, including argument type and default value. The body of the method should always be 'return default;' - this is an abstract declaration. 

You may ask - why not declare the method and class as abstract, and have no body. We actually cannot do this, due to some internal mechanics. 

One important thing to remember about object type classes like *Starship_* above is that 

>  __Object Type classes are never instantiated__ 
    
Their only role is to describe the GraphQL type, outline its 'shape'. Your code or NGraphQL engine will never create an object of this type. The object types in GraphQL are used only as return values in API responses - but they are never returned as a whole object, only as a subset of key-value pairs as specified in the selection subset in the query. 

So if these classes are never instantiated, we could make them abstract, right? There is one limiting case preventing us from declaring the class abstract. Later, we will need to define the mapping of this type to the application's _Starship_ type. These mappings use LINQ expressions with a _new_ operator, and this would cause compiler error if the class is abstract. So we have to use non-abstract classes, and use return-default bodies in all methods; these bodies will never be actually executed. 

Let's go back to the _GetLength_ method. If it has no real body, how is it invoked then? The actual executed method is the resolver that we will discuss later. _NGraphQL_ engine will find a resolver method with the same name and will use it at runtime as actual implementation. Here we rely on default match by name - there is a resolver method _GetLength_ in one of the resolver classes. You can specify the method name explicitly using the \[Resolver(methodName)\] attribute. See the [Human.Friends field/method](https://github.com/rivantsov/starwars/blob/master/StarWars.Api/Types/Human_.cs) as an example. 

> Note: **You CAN register an application-defined type directly as GraphQL type**, without defining a GraphQL class for it - if this type has only properties, no methods. In this case you map it to itself in the API Module constructor, after registering it. 

### List types
GraphQL specification defines lists as a separate type kind. The API may have lists of anything - scalars or other types. To define a list-type field (or argument/parameter) in c# mirror class, you just use an array or _IList<>_ of the desired type - it will be matched to a List GraphQL type.
So c# member declaration 

```c#
    IList<ICharacter_> Friends { get; }  // c#
```
will produce the following field in GraphQL schema: 

```graphql
  friends: [Character!]!
```
> __Important: use interface _IList<T>_, not class _List<T>_ - the engine will throw error at startup__
 
Notice the exclamation mark inside the brackets - it signals that list elements are not null. GraphQL allows lists that can contain nulls and it can be expressed in type reference. To explicitly express this in c#, you can use \[WithNulls\] attribute on the field. 
 

You can define higher rank lists (lists of lists) in a similar manner, but we recommend using c# arrays for this: 
```c#
    // c#
    [Null] public float[][] Coordinates;
```
maps into
```graphql
  # GraphQ
  coordinates: [[Float!]]
```

### Input types
GraphQL defines a separate _Input_ type kind for data objects that are sent to the API as input. These types are very similar to Object types, with a few restrictions: input types cannot have fields with parameters, and they cannot use Object types as field types. 

We have one input type in our API - _ReviewInput_; it is used in mutation method to submit a new review for a movie.

```c#
  /// <summary>The input object sent when someone is creating a new review </summary>
  [InputType, GraphQLName("ReviewInput")] //example of explicit name assignment
  public class ReviewInput_ {

    /// <summary>0-5 stars </summary>
    public int Stars;

    /// <summary>Comment about the movie, optional </summary>
    [Null]
    public string Commentary;

    public Emojis Emojis; 
  }
```

The only difference with the Object type class is the attribute \[InputType\]. Notice the \[Null\] attribute on _Commentary_ field - this will result in a nullable string type in GraphQL model (without !), while other fields are non-nullable:
 
```graphql
"The input object sent when someone is creating a new review"
input ReviewInput {

  "0-5 stars"
  stars: Int!

  "Comment about the movie, optional"
  commentary: String
  emojis: [Emojis!]!
}
```

### Interface types
GraphQL defines the concept of an interface type, which is very similar to interfaces in c# and other languages. We need to define the _Character_ interface, which will declare some common fields between _Human_ and _Droid_ types. We do not have this interface in our application (we have base class _Character_ instead); but we can add it in our API: 

```c#
  /// <summary>A character from the Star Wars universe </summary>
  public interface ICharacter_ {

    /// <summary>The ID of the character </summary>
    [Scalar("ID")]
    string Id { get; set; }

    /// <summary>The name of the character </summary>
    string Name { get; set; }

    /// <summary>The friends of the character, or an empty list if they have none </summary>
    IList<ICharacter_> Friends { get; }

    /// <summary>The movies this character appears in </summary>
    IList<Episode> AppearsIn { get; }
  }
```
We do not need any 'kind' attribute on interface definition unlike object or input types; _NGraphQL_ will recognize it as a GraphQL interface when we register it. The interface name will be _Character_ - the engine will strip off the initial 'I' and the ending undescore, to follow the GraphQL conventions. Now we can use the interface in Object type classes declarations: 

```c#
  [ObjectType]
  public class Human_ : ICharacter_ { // ...
```
 
The engine will list this interface in the 'implements' clause of the type declaration in the schema document. Once we declare an interface, we can use it as field type in object types.  
 

### Union types
The GraphQL concept of the _Union_ type is a bit foreign to c#, there is no direct match in .NET type system. _NGraphQL_ uses a predefined base generic type _Union_ to let you define unions like this: 

```c#
  public class SearchResult_ : Union<Human_, Droid_, Starship_> { }
```
There are overloads of _Union_ base type with up to 8 generic arguments.  

## Defining top-level types: Query, Mutation, Subscription, Schema
Now, having defined data container types, we are ready to define the special top-level GraphQL types: Query, Mutation, Schema. 

> GraphQL specification also defines _Subscriptions_ type - for bi-directional communications. _NGraphQL_ supports this concept, but does not provide (yet) the implementation of the bi-directional API. 

The _Query_ and _Mutation_ types are reserved for defining the operations - the top-level API methods that provide the actual access points. The _Query_ lists read operations, while _Mutation_ contains update actions. 

> Note that it's not required that these top-level types have these names - it is just a convention; their role is identified by the designation of the _query_ and _mutation_ fields in the _Schema_ type. 

With _NGraphQL_ we define query and mutation types as c# interfaces marked with corresponding attributes: 

```c#
  [Query]
  interface IStarWarsQuery {

    [Resolver("GetEpisodes")]
    Episode Episodes { get; }

    [Resolver("GetStarships")]
    IList<Starship_> Starships { get; }

    [GraphQLName("starship")]
    Starship_ GetStarship([Scalar("ID")] string id);

    [GraphQLName("characters")]
    IList<ICharacter_> GetCharacters(Episode episode);

    [GraphQLName("character")]
    ICharacter_ GetCharacter([Scalar("ID")] string id);

    [GraphQLName("reviews")]
    IList<Review_> GetReviews(Episode episode);

    [Resolver(nameof(StarWarsResolvers.Search))]
    IList<SearchResult_> Search(string text);
  }

  [Mutation]
  public interface IStarWarsMutation {
    Review_ CreateReview(Episode episode, ReviewInput_ reviewInput);
  }
```

The names of the interfaces do not matter, they are used only as lists of members. All members (their derived fields) will appear in GraphQL schema in the _Query_ and _Mutation_ types. In fact, you can define and register multiple interfaces as queries (or mutations) - the engine will simply collect all member definitions from all of them. 

The \[Resolver\] attribute designates the resolver method, we will discuss the resolvers separately.

The members are either properties or functions; for a GraphQL field without arguments you can use either, but for field with arguments the method is the only choice. The _GraphQLName attribute is optional, you have to use it only if the field name is different from the c# member name. 

Most of the members have a \[Resolver(name)\] attribute; this is a designation of the method in the resolver class(es). The resolver method will provide the actual implementation of the field at runtime. We will discuss resolvers in the next section. Note that these interfaces have no actual implementations in c# - no classes that implement it. They are simply containers for metadata, and implementations are provided by the mapped resolvers - which in fact have a bit different signature. 

For the GraphQL top-level _Schema_ type we do not need to define anything c# - it will be generated by the engine automatically, as it has a fixed structure (well, almost fixed). 

