
## Delete Arms
Deletes arms in a given array. This method only works if a project is in Development status due to its destructive nature. Any arms that are deleted will also have their corresponding events deleted, as will any records/data that have been collected with that arm. Returns the number of arms deleted.

### Method Usage
```javascript
    var params = {
      arms: ['3', '4']
    };

    redcap.arms.delete (params, function (error, res) {
      expect (error).to.be.null;
      expect (res).to.be.a ('number').that.equals (2);
      done ();
    });
```

### Required Parameters
* ```arms```: An array of arms you wish to delete.
