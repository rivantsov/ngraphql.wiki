## Batching (Data Loader replacement)
There is one crucially important feature of NGraphQL, a solution for what is known as (N+1) problem. 
Let's look at an example. Imagine the server receives the following query: 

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
The _starships_ field is implemented with a resolver method, and it appears this method will be called N times, once for each human in the output list. If the data store is a database, this will result in N calls to the database. We will have N+1 database calls - one for characters plus N for starships (hence the name - 'N+1' problme). This is exremely wasteful and unacceptable in real world applications.  

Most GraphQL implementations use the Data Loader pattern. An extra layer (Data Loader) is injected between GraphQL logic and the adata store. This layer 'suspends' all calls for data until the very end, and executes all at once, in a batch. The implementation is quite tricky and not so easy to use in real world apps.   

NGrapQL solves it differently. On the very first call the resolver would ignore the parent parameter (Human), and instead retrieve the entire list of parents for which is will be called. Then it executes the batch call to the data store for all parents, and posts the resulting value(s) for all parents back into the runtime: 

```c#
    public IList<Starship> GetStarshipsBatched(IFieldContext fieldContext, Human human) {
      var allParents = fieldContext.GetAllParentEntities<Human>();
      var shipsByHuman = allParents.ToDictionary(h => h, h => h.Starships); //  _app.GetFriendLists(allParents);
      fieldContext.SetBatchedResults<Human, IList<Starship>>(shipsByHuman);
      return null; // the engine will use batch results dict to lookup the value
    }
```

Once the resolver call completes, the engine will not call it anymore - it already has results for all Humans. So we end up with a single call to the resolver and a single call to the datastore.   

