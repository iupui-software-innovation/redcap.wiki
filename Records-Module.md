# Work in progress
## Export Records
### Required Parameters:  
* type: 'flat' to get all values for each record in one object, or 'eav' to get each field separately

### Optional Parameters
* ```records```: an array of record names to pull. If omitted, all records are pulled. **If this parameter is provided, only one record (seemingly the highest numbered record ID provided) will be returned. Recommend not using this parameter if you need multiple records pulled.**
* ```fields```: an array of field names to pull. If omitted, all fields are pulled.  
* ```forms```: an array of form names you wish to pull records for (spaces replaced with underscores). If omitted, all records are pulled.  
* ```events```: an array of event names to pull records for (for longitudinal projects)
* ```rawOrLabel```: choose how to receive the options of multiple choice fields. Either 'raw' for raw coded values (default) or 'label' for labels  
* ```rawOrLabelHeaders```: This is included as part of the REDCap API, but is currently unused by redcap.js as it pertains only to csv return types.
* ```exportCheckboxLabel```: If exporting in 'flat' format with labels, this determines the format of checkbox field values. 
* ```exportSurveyFields```: Set to 'true' to export the survey identifier and survey timestamp fields, or 'false' (default) to not export them.
* ```exportDataAccessGroups```: Set to 'true' to export the 'redcap_data_access_group' field when data access groups are utilized in the project or 'false' (default) to not export. If the API key being used belongs to a data access group, this parameter is forced to 'false' regardless
* ```filterLogic```: A string of logic text that will filter the data to be exported. For example, [age] > 30 will only export records where the age field is greater than 30.

Example:  
```javscript
var body = {
  type: 'flat'
}
records.exportRecords(body, function(err, res) {
  if (err) {
    // handle error
    return;
  }
  console.log(res); // res is an array of records
 }
```  

## Import Records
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
Example:  
```javascript
var data = JSON.stringify([
  {
    record_id: "1",
    some_field: 1,
    some_other_field: 1,
  },
  {
    record_id: "2",
    some_other_field: 0
  }
]);
var opts = {
  data: data,
  type: 'flat', 
  overwriteBehavior: 'normal',
};

records.importRecords (opts, function (err, res) {
  if (err) {
    // handle error
    return;
  }
  console.log (res); // res will contain the count object described above
});
```