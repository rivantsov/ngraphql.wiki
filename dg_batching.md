# Batching (Data Loader pattern)
There is one crucially important feature of NGraphQL that we must discuss here - a solution for what is known as an (N+1) problem. Without a solution for N+!, a GraphQL implementation is simply not viable. This problem and a solution is commonly known as 'Data Loader' pattern, named after a Facebook library that provided the first solution. Most of the current GraphQL implementations we know of follow the same approach, more-less. 

Let's first explain what the problem is using an example. Imagine the server receives the following query: 

```graphql
qyery {
  characters (episode: JEDI) { 
    name
    ... on Human { 
      starships { name }
    }    
  }
}
```
If the _starships_ field is implemented with a resolver method, this method will be called N times, once for each human in the output list. If the data store is a database, this will result in N calls to the database. We will have N+1 roundtrips to the database - one for characters plus N for starships (hence the name - 'N+1' problme). This is exremely wasteful unacceptable in real world applications.  

Most GraphQL implementations use the Data Loader pattern. An extra layer (Data Loader) is injected between GraphQL logic and the adata store. This layer 'suspends' all calls for data until the very end, and executes all at once, in a batch. The implementation is quite tricky and not so easy to use in real world apps.   

NGrapQL solves it differently. On the very first call the resolver can ignore the current first parent, and retrieve the entire list of parents for which is will be called. Then it executes the batch call to the data store for all parents, and posts the resulting value(s) for all parents back into the runtime: 

```c#
    public IList<Starship> GetStarshipsBatched(IFieldContext fieldContext, Human human) {
      var allParents = fieldContext.GetAllParentEntities<Human>();
      var shipsByHuman = allParents.ToDictionary(h => h, h => h.Starships); //  _app.GetFriendLists(allParents);
      fieldContext.SetBatchedResults<Human, IList<Starship>>(shipsByHuman);
      return null; // the engine will use batch results dict to lookup the value
    }
```

The net result is that the resolver will not be called anymore, and the data is delivered using just one batched call.   


