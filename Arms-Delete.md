Deletes arms in a given array. This method only works if a project is in Development status due to its destructive nature. Any arms that are deleted will also have their corresponding events deleted, as will any records/data that have been collected with that arm. Returns the number of arms deleted.

### Required Parameters
* ```arms```: An array of arms you wish to delete.

### Return Value
* Return the Number of Arms deleted

### Method Usage
```javascript
    var params = {
      arms: ['3', '4']
    };

    redcap.arms.delete (params, function (error, res) {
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
