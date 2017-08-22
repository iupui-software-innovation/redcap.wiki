Import a set of records for a project.

### Required Parameters
* ```type```: Determines the format of the records being imported. Note that the record ID for each format is a different label.
* ```data```: An array of records to be imported. See the examples for formatting details.  
* ```overwriteBehavior```: Set to 'normal' to ignore blank and empty values when overwriting a record (default) or 'overwrite' to cause empty or blank values to overwrite existing data.
### Optional Parameters
* ```returnContent```: set to 'count' for the return value to be an object with a 'count' property reflecting the number of updated records, or to 'ids' for an array of all imported record IDs

Record formats:  
```
eav: [ { record: "1", field_name: "some_field", value: 0 }, { record: "1", field_name: "some_other_field", value: 1 }, { record: "2", field_name: "some_field", value: 0 }, { record: "2", field_name: "some_other_field", value: 1 } ]  
flat: [ { record_id: "1", some_field: 1, some_other_field: 1 }, { record_id: "2", some_field: 1, some_other_field: 1 } ]
```

### Return Value
* Returns the content specified by the returnContent.

### Method Usage
```javascript
var data = [
  {
    record_id: "1",
    some_field: 1,
    some_other_field: 1,
  },
  {
    record_id: "2",
    some_other_field: 0
  }
];

var params = {
  data: data,
  type: 'flat', 
  overwriteBehavior: 'normal',
};

redcap.records.importRecords (params, function (err, res) {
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