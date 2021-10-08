# Code Changes History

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

