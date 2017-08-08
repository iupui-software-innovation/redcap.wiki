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