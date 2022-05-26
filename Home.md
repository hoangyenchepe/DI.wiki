# Dependency Injection in ASP.NET Core

**1. Service Lifetimes**
* Transient: Created each time they are requested.
> Not required to be thread-safe
> Potentially less efficient
> Easiest to reason about

* Singleton: Created once for the lifetime of the application.
* Scoped: Created once per request.
