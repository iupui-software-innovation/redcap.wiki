## Export Arms
Exports all the arms for a given project unless given an array of arms to export.

### Method Usage
```javascript
    var params = {
      arms: ['1']
    };

    redcap.arms.export (params, function (error, res) {
      expect (error).to.be.null;
      expect (res).to.be.an ('array').of.length (1);
      done ();
    });
```

### Optional Parameters
* ```arms```: An array of specific arms you wish to pull.