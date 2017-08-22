Exports all the events for a given project in an array unless given an array of arms to export events from.

### Optional Parameters
* ```arms```: An array of specific arms you wish to pull events for.

### Return Value
* Returns Events for the project 

### Method Usage
```javascript
    var params = {
      arms: ['1', '2']
    }

    redcap.events.export (params, function (err, res) {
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