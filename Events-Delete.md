Deletes events in a given array. This method only works if a project is in Development status due to its destructive nature. Any events that are deleted will also have any records/data that have been collected with that event deleted.

### Required Parameters
* ```events```: An array of event names for events you wish to delete.

### Return Value
* Return the Number of Events deleted

### Method Usage
```javascript
    var params = {
      events: [
        'import_test_event_arm_1',
        'import_test_event2_arm_1'
      ]
    };

    deleteEvents (params, function (error, res) {
      // error containts oprtional errors
      if (err) {
          // handle error
      }
      else {
          // res is return value
          console.log (res);
      }
    });
```
