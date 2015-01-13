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
- `/events/{eventId}/registrations/batch`
    - `POST` - add a batch of registrations for an event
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
- `/events/current/runs/times`
    - `POST` - attach a time to the first run in sequence without a time at the running event
- `/events/{eventId}/results`
    - `GET` - get a results summary
- `/events/{eventId}/results/grouped`
    - `GET` - get results group by competition and handicap group
- `/events/{eventId}/results/handicap`
    - `GET` - get all results sorted by handicap time
- `/events/{eventId}/results/raw`
    - `GET` - get all results sorted by raw time
- `/events/{eventId}/results/registration/{registrationId}`
    - `GET` - get result for a registration
- `/handicapGroups`
    - `GET` - get all handicap groups
    - `POST` - add a handicap group
- `/handicapGroups/{handicapGroupId}`
    - `GET` - get a handicap group
    - `PUT` - update a handicap group
    - `DELETE` - delete a handicap group
- `/handicapGroups/sets`
    - `GET` - get all sets of handicap groups
    - `POST` - add a set of handicap groups
- `/handicapGroups/sets/{setId}`
    - `GET` - get a set of handicap groups
    - `PUT` - update a set of handicap groups
    - `DELETE` - delete a set of handicap groups
- `/handicapGroups/sets/{setId}/{handicapGroupId}`
    - `POST` - add a handicap group to a set
    - `DELETE` - delete a handicap group from a set
- `/competitionGroups`
    - `GET` - get all competition groups
    - `POST` - add a competition group
- `/competitionGroups/{competitionGroupId}`
    - `GET` - get a competition group
    - `PUT` - update a competition group
    - `DELETE` - delete a competition group
- `/competitionGroups/sets`
    - `GET` - get all sets of competition groups
    - `POST` - add a set of competition groups
- `/competitionGroups/sets/{setId}`
    - `GET` - get a set of competition groups
    - `PUT` - update a set of competition groups
    - `DELETE` - delete a set of competition groups
- `/competitionGroups/sets/{setId}/{competitionGroupId}`
    - `POST` - add a competition group to a set
    - `DELETE` - remove a competition group from a set
- `/auth/login`
    - `POST` - log in with credentials
- `/auth/logout`
    - `POST` - log out
- `/sessions`
    - We'll need to restrict this and some of its descendant resources to authenticated users only
    - `GET` - get all sessions
- `/sessions/~`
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
- set of handicap groups
- set of competition groups
- max run count per registration
- running

## Registration

The Registration represents a driver who has registered for an autocross event.

### Properties

- id
- event
- first name
- last name
- car
- participating
- paid
- handicap group
- competition group
- number

## Run

The Run represents a run by a participating registered driver at an autocross event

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
- rerun
- competition run

## Result

The Result represents a class, handicap, or raw result for a registered driver at an autocross event.

### Properties

- position
- event
- registration
- raw time
- adjusted raw time
- handicap time
- adjusted handicap time
- cones
- penalty

Although the Result entity is nearly identical to the Run entity, I think it makes sense to separate them. In case we ever want to support two-day events or cumulative timing, this separation will come in handy.

Adjusted raw and handicap times include any timing penalties due to cones. In case it isn't possible to resolve a time for the result, the adjusted time will be assigned [Integer.MAX_VALUE](http://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html#MAX_VALUE), such as in the case of a Did Not Finish, Re-Run, or Disqualified.

Intentionally missing is an `id` property. I expect all Result entities will be generated on each request, so they will not have any unique id.

## Handicap Group

A Handicap Group has a handicap factor, which is applied to the handicap results for each registration in order to compute the handicap time. Handicap Group is an abstraction that aims to accommodate SCCA and NASA style classing.

### Properties

- id
- name
- handicap factor

## Set of Handicap Groups

The Set of Handicap Groups is a collection of Handicap Group entities available for registration at a particular event.

I came up with this concept while thinking about the relationship of autocross seasons, events, and handicap groups (classes). Handicaps are typically fixed for a season, but in my experience, it's been necessary to modify them mid-season for various reasons. It should be possible to modify the handicap factor mid-season without influencing the results of past events. In such case, a user could create a new Set of Handicap Groups and then modify the class needing changed.

- id
- name
- classes

## Competition Group

A Competition Group is an abstraction around the SCCA category, such as Open, Novice, Street Touring, Modified, etc.

### Properties

- id
- name
- handicap factor
- grouping - indicates whether results in the competition group are grouped across classes (e.g. novice, pro) vs not grouped (e.g. open classes)
- result time type - handicap or raw time

## Set of Competition Groups

The Set of Competition Groups is a collection of competition group entities available for registration at a particular event.

It follows the same pattern as Set of Handicap Group.

### Properties

- id
- name
- competition groups