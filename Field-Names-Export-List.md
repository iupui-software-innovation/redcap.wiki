## Export List of Field Names
Exports a list of field names (i.e. variables used during exports and imports). The list that is returned will contain the three following attributes for each field: `original_field_name`, `choice_value`, and `export_field_name`. The `choice_value` attribute represents the raw coded value for a checkbox choice. If a field isn't a checkbox, `choice_value` will be empty. The `export_field_name` attribute represents the export/import-specific version of that field name.

### Method Usage
```javascript
    var params = {
      field: 'record_id'
    };

    redcap.fieldNames.exportList (params, function (error, res) {
      expect (error).to.be.null;
      expect (res).to.be.an ('array');
      expect (res.length).to.equal (1);
      done ();
    });
```

### Optional Parameters
* ```field```: A specific field you wish to pull field name(s) from. If the field is invalid, this will return an error.