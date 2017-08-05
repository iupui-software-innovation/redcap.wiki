## Export Metadata
Exports all metadata for the project in an array unless given an array of forms/fields to pull the metadata from.

### Method Usage
```javascript
    var params = {
      forms: ['test_followup_survey'],
      fields: ['testfile']
    };

    redcap.metadata.export (params, function (error, res) {
      expect (error).to.be.null;
      expect (res).to.not.be.null;
      expect (res).to.be.an ('array').of.length ('1');
      done ();
    });
```

### Optional Parameters
* ```fields```: An array containing the specific field(s) for which you want to retrieve data from.
* ```forms```: An array containing the form(s) for which you want to retrieve metadata from.

## Import Metadata
Allows the user to import metadata for the project. If REDCap works as intended, it should create a snapshot of the data dictionary before this method is called, should you import bad data. Returns the number of values updated.
### Method Name
```javascript
    var params = {
      data: []
    };

    importInfo (params, function (err, res) {
      console.log (err);
      expect (err).to.be.null;
      expect (res).to.be.a ('number');
      done ();
    });
```

### Required Parameters
* ```data```: The formatted data that will be imported. Please check REDCap's API documentation for a full explanation of the formatting for your input.