# Code Changes History

## Oct 9, 2022. Version 1.4.2
A minor release with small fixes, dependencies upgrades
- Upgraded all 'apps' to Net6 (from Core 3.1 which is oudated). All nuget packages/libs remain at .Net Standard 2.0, for most compatibility.
- Upgraded Newtonsoft.Json lib to 13.0.1 (required for discovered vulnerability in previous versions)
- Small refactorings, few serialization/deserialization fixes.  

## April 24, 2022. Version 1.4.0
A number of features to reach formal compliance with GraphQL Specification, 2021 version. 
- Allow interfaces implement other interfaces
- Implementation of an interface (Object type or another interface) can have covariant field types - not necessarily exactly matching, but 'sub-classed'. Improvement in NGraphQL: c# does not allow covariant implementation of interfaces, so you cannot use c# inheritance to express this GraphQL relationship. Now you can use _ImplementsAttribute_ on implementor type to point to another interface that is implemented in 'covariant' manner. 
- Fields results merging for complex fields
- _SpecifiedBy(url)_ attribute and introspection field for custom scalars. 
- Repeatable directives and _repeatable_ keyword in SDL files
- Allowing directives on variable definitions

## Oct 1, 2021. Versions 1.3.0
Map Scalar type (Dictionary<string, object>)

## June 7, 2021. Versions 1.2.1
Minor bug fix - allow very large number literals for decimal values

## June 3, 2021. Versions 1.2.0
Internal refactoring and bug fixes:
- mapping entities to multiple GraphQL types;
- new infrastructure for supporting standard and custom directives
- improved integration with VITA ORM, added RequestContext.VitaOperationContext field; set by VitaWebMiddleWare if configured in ASP.NET Core server. Improves integration with VITA authentication
- Added option to suppress parallel execution - strongly recommended option for database-connected applications
- multiple bug fixes 

## Feb 21, 2021. Versions 1.1.2
Patch, bug fix for issue: incorrect handling mapping expressions when field expression returns GraphQL type directly.

## Feb 14, 2021. Versions 1.1.0, 1.1.1
Mostly internal cleanup and refactoring. Some changes are part of an effort to integrate with DB-connected apps. 
A sample "GraphQL-over-database" project is published as part of [VITA ORM repo](https://github.com/rivantsov/vita).

## Jan 10, 2021. Version 1.0 Release
Server and client components, samples, GraphiQL integration.

