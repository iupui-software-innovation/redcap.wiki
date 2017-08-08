
## Export Instrument-Event Mappings
Exports an array of objects that represent the instrument-event mappings for the project.

### Method Usage
```javascript
    var params = {
      arms: [1]
    };

    redcap.instruments.exportMappings (params, function (err, res) {
      expect (err).to.be.null;
      expect (res).to.not.be.null;
      expect (res).to.be.an ('array');
      done ();
    });
```

### Optional Parameters
* ```arms```: An array of arm numbers you want to pull events for. By default, all events will be pulled.
