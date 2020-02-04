|Actor|Story|Command|Description|
|---|---|---|---|
|Volunteer (Owner)|Create event|[createEvent()](#createevent)|Create an event|
|Volunteer (Owner)|Update event|updateEvent()|Update a personal event|
|System|Notify about event updates|notifyEventUpdated()|Notify all assigned users of updated even that something changed |
|Volunteer (Regular)|Search events by criteria|findAllEventsBy()|Fetch all events that match specified criteria|
|Volunteer (Regular)|Assign to event|assignToEvent()|Assign to an event created by another Volunteer|
|System|Start event|startEvent()|Start scheduled event automatically and notify assigned Volunteers|
|Volunteer|Report event finalization|reportFinalization()|Any volunteer which was assigned to event can report about work that was done by putting down a commentary/photo/video|
|Volunteer(Owner)|Close event|closeEvent()|Close event|
|System|Close event|closeEvent()|Close event automatically if it's not closed after **X** time|
|Volunteer|Rate closed event|rateEvent()|Regular user can rate event by putting down a commentary or by adding/removing point to event|
|Administrator|Update event|updateEvent()|Administrator is able to update all non finished events in system|
|Administrator|Manage user|updateUser()|Administrator is able to update any user metadata|
|Administrator|Check product statistics|checkProductStatistics()|Administrator can view product statistics such as active event, total event, users, comment activity, etc.|
|Administrator|Check system statistics|checkSystemStatistics()|Administrator can view system statistics such as total requests, system load, logs, rate of failure, etc.|



## createEvent()
|<!-- -->|<!-- -->|
|---|---|
|Operation|`createEvent(user id, geo-location, start time, end time, list of requirements, minimal number of people,maximal number of people)`|
|Returns|eventId|
|Preconditions||
|Post-conditions|Command|

|||||

# TBD