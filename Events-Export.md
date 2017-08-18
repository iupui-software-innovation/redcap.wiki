Exports all the events for a given project in an array unless given an array of arms to export events from.

### Return Value
* Returns Events for the project 


### Optional Parameters
* ```arms```: An array of specific arms you wish to pull events for.

### Method Usage
```javascript
    var params = {
      arms: ['1', '2']
    }

    redcap.events.export (params, function (err, res) {
      // error containts oprtional errors
      // res is return value
    });
```