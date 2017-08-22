This method exports the next potential record ID for a project. It generates the next record name by determining the current maximum numerical record ID and then increment it by one.This method does not create a new record but determines what the next record name would be.

### Optional Parameters
This method does not have any Optional or require parameters.

### Return Value
* Returns the maximum integer record ID + 1.

### Method Usage
```javascript
redcap.projects.generateNextRecordName (function(err, res) {
      // error containts oprtional errors
      if (err) {
          // handle error
      }
      else {
          // res is return value
          console.log (res);
      }
}
```  