## Resolvers
The resolver classes are containers for **resolvers** - the methods that implement the API logic. They handle the API to application interactions for non-trivial GraphQL fields and mutations. We create a single resolver class for our API: [StarWarsResolvers](https://github.com/rivantsov/starwars/blob/master/StarWars.Api/StarWarsResolvers.cs)

### Rules for resolver classes and instances
Here are some basic rules about resolver classes: 

* All mutations, top query operations and query fields with parameters must have resolver methods behind them. 

* **Not all fields need resolvers** - simple fields can be mapped directly to the properties of the corresponding entities (application types).  In this case the engine simply copies with necessary conversions the value from the application entity to the output stream, and it happens automatically. We will see how the object/entity mapping is configured in the next section, when we discuss API modules.
 
* You can define and register **multiple resolver classes**. Feel free to split the API logic between multiple classes.

* Resolver class must have a **default parameterless constructor**. The engine uses it to create an instance. 

* The resolver classes are **instantiated on a per-request basis** and their lifetime is limited to a single request. Resolver instances are never shared between requests. 

* A **resolver instance might be reused**, when the engine executes the methods within one query operation. Another case is a mutation - mutation operations are executed sequentially, so if the resolver methods reside in the same class, the same instance will be reused. 

* The execution engine might create **more than one instance of the same resolver class** when necessary - this happens when we execute a query with multiple operations. Following the GraphQL rules, the top-level query operations are executed in parallel, all at once. To provide the proper isolation and thread safety the engine creates an separate instance of a resolver class, even if it is the same class.

* You can implement the **initialization/completion logic** for a resolver class if it implements the _IResolverClass_ interface. Its _BeginRequest(IRequestContext)_ method is called right after the instance is created. The context parameter provides access to the request and to the global application instance

* One important observation. The resolver methods serve as a bridge between the GraphQL API layer and applicaton layer. When it comes to types used in parameters and return values, they operate almost exclusively in the application layer domain. **Complex, non-primitive object types and enums used in resolver methods are application types.**. So it is *Starhip*, not *Starship\_*. With few exceptions - input types and union types. The necessary conversions are done by the _NGraphQL_ engine.

### Resolver Methods Parameters
The resolver parameters must follow these rules: 
1. **The first parameter must be of type _IFieldContext_** - it provides the access to the current field and request execution context data.
2. Resolvers of fields defined on object types only: **the second parameter must match the parent type** - its type must be the entity type mapped to the object type returned by the field. 
3. The rest of the parameters must match the arguments of the field

Here is an example of a resolver method signature: 
```c#
    public float? GetHeight(IFieldContext fieldContext, Human human, LengthUnit unit) {
      // ...
    }
```
Notice that the parent type *Human* is not the API class with underscore-ending name *Human\_* - rather, it is the application-defined entity *Human*.  

### Return values of resolver methods
Here are the basic rules for return types of the resolvers:
* **Primitive types (Scalars)** - return CLR values as-is, the engine will make necessary conversions if necessary.
* **Enums** - Enum values in the output JSON stream are represented as string literals. The resolver should return the enum value, and the engine will convert it automatically. Enum arrays for \[Flags\] c# enums are mapped to Enum lists - the resolver should return the enum value (with multiple flags set), and the engine will convert it to array.
* **Interfaces** - the resolver method can return any type or Object, the engine will validate the actual returned object at runtime.
* **Unions** - the method should return an instance of the declared union API type, with actual object assigned to its _Value_ property. 
* **Object types** - the resolver should return the entity type (application data type) 
* **Lists** - the resolver must return either _List\<T\>_ or an array **T\[ \]** of element type. As for the element type, all previous rules apply. For higher rank arrays, return array of arrays: **T\[ \] \[ \] \[ \]** .

### Async resolver methods
You can define asynchronous resolver methods: 

```c#
    public async Task<Starship> GetStarshipAsync(IFieldContext fieldContext, string id) {
      await Task.Delay(10); 
      return _app.GetStarship(id);
    }
```

With an async resolver method, the entire call stack becomes async - because the _NGraphQL_ execution engine is fully async. 

