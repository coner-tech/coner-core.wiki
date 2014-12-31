# Introduction

The Coner project aims to be the backend component of an autocross event operations system. 

## Clean Architecture

Coner is structured in the spirit of [Uncle Bob's Clean Architecture](http://blog.8thlight.com/uncle-bob/2012/08/13/the-clean-architecture.html), if perhaps not to the letter.

It will have a RESTful interface which sits in front of the core service. The REST interface classes use boundary classes to convert API request entities into domain entities, which can then be passed into the core service for processing. The core service returns a domain entity, which the REST interface can then convert into an API response entity and send back to a client.

The core service implements the business logic using domain entities. It's the inner-most circle of the system's architecture. When it needs to interact with the persistence layer, it does so using gateway classes, which abstract away the persistence implementation. The gateway classes use boundary classes to convert persistence entities into domain entities and vice versa.