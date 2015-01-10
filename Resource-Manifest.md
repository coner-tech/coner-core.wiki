This page enumerates all of the resources and entities. It is intended to spark discussion during the planning phase. It is not intended to be a full API spec. This article should be retired when it becomes possible to generate an API spec from the code.

# Resources

- `/events`
    - `GET` - get all events
    - `POST` - add an event
- `/events/{eventId}`
    - `GET` - get an event
    - `PUT` - update an event
    - `DELETE` - delete an event
- `/events/{eventId}/registrations`
    - `GET` - get all registrations for an event
    - `POST` - add a registration for an event
- `/events/{eventId}/registrations/{registrationId}`
    - `GET` - get a registration
    - `PUT` - update a registration
    - `DELETE` delete a registration
- `/events/{eventId}/runs`
    - `GET` - get all runs for an event
    - `POST` - add a run for an event
- `/events/{eventId}/runs/{runId}`
    - `GET` - get a run
    - `PUT` - update a run
    - `DELETE` - delete a run
- `/events/{eventId}/results`
    - `GET` - get a results summary
- `/events/{eventId}/results/class`
    - `GET` - get class results
- `/events/{eventId}/results/handicap`
    - `GET` - get results by handicap time
- `/events/{eventId}/results/raw`
    - `GET` - get results by raw time
- `/events/{eventId}/results/registration/{registrationId}`
    - `GET` - get results for a registration
- `/classes`
    - `GET` - get all classes
    - `POST` - add a class
- `/classes/{classId}`
    - `GET` - get a class
    - `PUT` - update a class
    - `DELETE` - delete a class
- `/classes/sets`
    - `GET` - get all sets of classes
    - `POST` - add a set of classes
- `/classes/sets/{setId}`
    - `GET` - get a set of classes
    - `PUT` - update a set of classes
    - `DELETE` - delete a set of classes
- `/classes/sets/{setId}/{classId}`
    - `POST` - add a class to a set
    - `DELETE` - delete a class from a set
- `/categories`
    - `GET` - get all categories
    - `POST` - add a category
- `/categories/{categoryId}`
    - `GET` - get a category
    - `PUT` - update a category
    - `DELETE` - delete a category
- `/categories/sets`
    - `GET` - get all sets of categories
    - `POST` - add a set of categories
- `/categories/sets/{setId}`
    - `GET` - get a set of categories
    - `PUT` - update a set of categories
    - `DELETE` - delete a set of categories
- `/cateogires/sets/{setId}/{categoryId}`
    - `POST` - add a category to a set
    - `DELETE` - remove a category from a set
- `/auth/login`
    - `POST` - log in with credentials
- `/auth/logout`
    - `POST` - log out
- `/sessions`
    - We'll need to restrict this and some of its descendant resources to authenticated users only
    - `GET` - get all sessions
- `/sessions/me`
    - `GET` - get the current session
- `/sessions/me/authorizations`
    - `GET` - get the authorizations for the current sessions
- `/sessions/{sessionId}`
    - `GET` - get a session
    - `DELETE` - kill a session
- `/sessions/{sessionId}/authorizations`
    - Authorizations grant sessions to perform secured operations. For example, while setting up an event, staff would use this resource to authorize the session of a tablet given to the starter to grant its session permission to create Run entities with a sequence but not a time (staging the car). This reduces the need for passwords. I think it would be good to have a mechanism for restricting authorizations to a particular event as well.
    - `GET` - get authorizations for a session
    - `POST` - add authorization for a session
    - `DELETE` - remove authorization for a session

# Entities

## Event

The Event represents a particular autocross event.

### Properties

- id
- name
- date
- set of classes
- set of categories

## Registration

The Registration represents a driver who has registered for an autocross event.

### Properties

- id
- event
- first name
- last name
- car
- registered
- paid
- class
- category
- number

## Run

The Run represents a run by a registered driver at an autocross event

### Properties

- id
- event
- registration
- sequence
- timestamp
- raw time
- handicap time
- cones
- penalty

## Result

The Result represents a class, handicap, or raw result for a registered driver at an autocross event.

### Properties

- position
- event
- registration
- raw time
- handicap time
- cones
- penalty

Although the Result entity is nearly identical to the Run entity, I think it makes sense to separate them. In case we ever want to support two-day events or cummulative timing, this separation will come in handy.

## Class

The Class represents a class available for competition.

The name of this entity doesn't lend itself to modeling in Java. Here are a few ideas:

- Clazz
- CompetitionClass

If you have any ideas, please share.

### Properties

- id
- name
- handicap factor
- set of classes

## Set of Classes

The Set of Classes is a collection of Class entities available for registration at a particular event.

I came up with this concept while thinking about the relationship of autocross seasons, events, and classes. Classes are typically fixed for a season, but in my experience, it's been necessary to modify them mid-season for various reasons. It should be possible to modify class properties mid-season without influencing past events. In such case, a user could create a new Set of Classes and then modify the class needing changed.

- id
- name
- classes

## Category

The Category represents a category available for competition.

### Properties

- id
- name
- handicap factor
- set of categories
- grouping - indicates whether results in the category are grouped across classes (e.g. novice) vs not grouped (e.g. almost everything else)
- result time type - handicap or raw time

## Set of Categories

The Set of Categories is a collection of Category entities available for registration at a particular event.

It follows the same pattern as Set of Classes.

- id
- name
- categories