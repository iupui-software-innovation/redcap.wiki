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

## Import Arms
Imports arms into a project or rename currently existing arms. Returns the number of arms imported.

### Method Usage
```javascript
  var params = {
    data: [
      {
        "arm_num": 1,
        "name": "Drug A"
      }
    ],
    override: 0
  };

  redcap.arms.import (params, function (error, res) {
    expect(error).to.be.null;
    expect (res).to.be.a ('number').that.equals (1);
    done ();
  });
```

### Required Parameters
* ```override```: If set to 1, all existing arms are erased and any new arms in data will be imported. By default, this is set to 0, which only allows adding arms and renaming existing ones.
* ```data```: The arms you wish to import/update. Arms must contain two attributes. `arm_num` and `name`.

## Delete Arms
Deletes arms in a given array. This method only works if a project is in Development status due to its destructive nature. Any arms that are deleted will also have their corresponding events deleted, as will any records/data that have been collected with that arm. Returns the number of arms deleted.

### Method Usage
```javascript
    var params = {
      arms: ['3', '4']
    };

    redcap.arms.delete (params, function (error, res) {
      if (error) {
        console.log (error);
      }
      expect (error).to.be.null;
      expect (res).to.be.a ('number').that.equals (2);
      done ();
    });
```

### Required Parameters
* ```arms```: An array of arms you wish to delete.
