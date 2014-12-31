# Introduction

The Coner project aims to be the backend component of an autocross event operations system. 

## Clean Architecture

Coner is structured in the spirit of [Uncle Bob's Clean Architecture](http://blog.8thlight.com/uncle-bob/2012/08/13/the-clean-architecture.html), if perhaps not to the letter.

It will have a RESTful interface which sits in front of the core service. The REST interface classes use boundary classes to convert API request entities into domain entities, which can then be passed into the core service for processing. The core service returns a domain entity, which the REST interface can then convert into an API response entity and send back to a client.

The core service implements the business logic using domain entities. It's the inner-most circle of the system's architecture. When it needs to interact with the persistence layer, it does so using gateway classes, which abstract away the persistence implementation. The gateway classes use boundary classes to convert persistence entities into domain entities and vice versa.

## Modules

Coner is built using the [Dropwizard](http://dropwizard.io/) framework. As is recommended by the [Dropwizard Core manual](http://dropwizard.io/manual/core.html), the core app is a separate module from the public api.

### dropwizard-api

- `org.coner.api`
 - `.entity` - API entity classes shared by request and response objects
 - `.request` - API request objects
 - `.response` - API response objects

In some cases, when an API request/response object is not intended to transfer the full state of an entity, the request/response object may use its own definition to transfer only the necessary details.

Consider the case of the Event included in a Registration response. Instead of this:
```javascript
{
  "id": "blah",
  "firstName": "Carlton",
  "lastName": "Whitehead",
  // lots of other fields, because autocross registration is complicated
  "event": {
    "id": "derp",
    "name": "Kitties Killing Kones",
    "date": "2014-12-31T17:06:00-05:00",
    // lots of other fields, because Event has a lot of other fields
  }
}
```
We would prefer to do this:
```javascript
{
  "id": "blah",
  "firstName": "Carlton",
  "lastName": "Whitehead",
  // lots of other fields, because autocross registration is complicated
  "event": {
    "id": "derp"
  }
}
```

### dropwizard-app

TODO