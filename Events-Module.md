## Export Events
Exports all the events for a given project unless given an array of arms to export events from.

### Method Name
* ```export```

### Optional Parameters
* ```arms```: An array of specific arms you wish to pull events for.

## Import events
Imports events into a project or change the attributes of currently existing events. Returns the number of events imported.

### Method Name
* ```import```

### Required Parameters
* ```override```: If set to 1, all existing events are erased and any new events in data will be imported. By default, this is set to 0, which only allows adding events and renaming existing ones.
* ```data```: The events you wish to import/update. Events must contain two attributes. `event_name` and `arm_num`. If you're updating an event that is already in the project, you must also provide the `unique_event_name` attribute. If the project uses the scheduling module, then you can optionally provide the `day_offset`, `offset_min`, and `offset_max` attributes. If `day_offset` is not provided, then the events will be auto-numbered in the order in which they are provided in the API request.


## Delete Events
Deletes events in a given array. This method only works if a project is in Development status due to its destructive nature. Any events that are deleted will also have any records/data that have been collected with that event deleted.

### Method Name
* ```delete```

### Required Parameters
* ```events```: An array of event names for events you wish to delete.
