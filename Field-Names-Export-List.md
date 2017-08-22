Exports a list of field names (i.e. variables used during exports and imports). The list that is returned will contain the three following attributes for each field: `original_field_name`, `choice_value`, and `export_field_name`. The `choice_value` attribute represents the raw coded value for a checkbox choice. If a field isn't a checkbox, `choice_value` will be empty. The `export_field_name` attribute represents the export/import-specific version of that field name.

### Optional Parameters
* ```field```: A specific field you wish to pull field name(s) from. If the field is invalid, this will return an error.

### Return Value
* If a field is specified then will return the field unless it is not there then an error will be thrown. If NO field is specified then it will return all the fields.

### Method Usage
```javascript
    var params = {
      field: 'record_id'
    };

    redcap.fieldNames.export (params, function (error, res) {
      // error containts oprtional errors
      if (err) {
          // handle error
      }
      else {
          // res is return value
          console.log (res);
      }
    });
``