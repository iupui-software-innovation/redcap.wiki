## Export Events
Exports all the events for a given project in an array unless given an array of arms to export events from.

### Method Usage
```javascript
    var params = {
      arms: ['1', '2']
    }

    redcap.events.export (params, function (err, res) {
      expect (res).to.be.an ('array');
      expect (res.length).to.equal (2);
      done ();
    });
```

### Optional Parameters
* ```arms```: An array of specific arms you wish to pull events for.
