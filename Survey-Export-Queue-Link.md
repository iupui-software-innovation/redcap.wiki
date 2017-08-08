## Export Survey Queue Link
Exports a string containing a link to the Survey Queue if your project has the Survey Queue feature enabled.

### Method Usage
```javascript
    var params = {
      record: '1'
    };

    redcap.survey.exportQueueLink (params, function (err, res) {
      expect (err).to.be.null;
      expect (res).to.be.a ('string');
      done ();
    });
```

### Required Parameters
* ```record```: The record ID. The record's name in the project.

