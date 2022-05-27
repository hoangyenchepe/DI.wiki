# Dependency Injection in ASP.NET Core

## **1. Service Lifetimes**

Transient: Created each time they are requested.

* Not required to be thread-safe 

* Potentially less efficient 

* Easiest to reason about 

Singleton: Created once for the lifetime of the application.

* Generally more performant

     Allocates less objects

     Reduces load on GC

* Must be thread-safe

* Suited to functional stateless services

* Consider frequency of use vs. memory consumption

Scoped: Created once per request.

**A scoped service should not depend on a transient service**

**A Singleton service should not depend on a transient service and scoped service**
