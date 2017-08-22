Exports all metadata for the project in an array unless given an array of forms/fields to pull the metadata from.

### Optional Parameters
* ```fields```: An array containing the specific field(s) for which you want to retrieve data from.
* ```forms```: An array containing the form(s) for which you want to retrieve metadata from.

### Return Value
* Return the Project's Metadata.

### Method Usage
```javascript
    var params = {
      forms: ['test_followup_survey'],
      fields: ['testfile']
    };

    redcap.metadata.export (params, function (error, res) {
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