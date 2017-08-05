## Export Events
Exports all the events for a given project in an array unless given an array of arms to export events from.

### Method Usage
```javascript
    var params = {
      arms: ['1', '2']
    }

    redcap.events.export (params, function (err, res) {
      expect (res).to.be.an ('array');
      expect (res.length).to.equal (2);
      done ();
    });
```

### Optional Parameters
* ```arms```: An array of specific arms you wish to pull events for.

## Import events
Imports events into a project or change the attributes of currently existing events. Returns the number of events imported.

### Method Usage
```javascript
      var params = {
        data: [
          {
            event_name: "import_test_event",
            arm_num: "1",
            unique_event_name: "import_test_event_arm_1"
          }
        ],
        override: 0
      };

      redcap.events.import (params, function (error, res) {
        expect (res).to.be.a ('number').that.equals (1);
        done ();
      });
```

### Required Parameters
* ```override```: If set to 1, all existing events are erased and any new events in data will be imported. By default, this is set to 0, which only allows adding events and renaming existing ones.
* ```data```: The events you wish to import/update. Events must contain two attributes. `event_name` and `arm_num`. If you're updating an event that is already in the project, you must also provide the `unique_event_name` attribute. If the project uses the scheduling module, then you can optionally provide the `day_offset`, `offset_min`, and `offset_max` attributes. If `day_offset` is not provided, then the events will be auto-numbered in the order in which they are provided in the API request.


## Delete Events
Deletes events in a given array. This method only works if a project is in Development status due to its destructive nature. Any events that are deleted will also have any records/data that have been collected with that event deleted.

### Method Usage
```javascript
    var params = {
      events: [
        'import_test_event_arm_1',
        'import_test_event2_arm_1'
      ]
    };

    deleteEvents (params, function (error, res) {
      expect (res).to.be.a ('number').that.equals (2);
      done ();
    });
```

### Required Parameters
* ```events```: An array of event names for events you wish to delete.
