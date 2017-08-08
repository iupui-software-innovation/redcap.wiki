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
