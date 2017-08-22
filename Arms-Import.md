Imports arms into a project or rename currently existing arms. Returns the number of arms imported.

### Required Parameters
* ```override```: If set to 1, all existing arms are erased and any new arms in data will be imported. By default, this is set to 0, which only allows adding arms and renaming existing ones.
* ```data```: The arms you wish to import/update. Arms must contain two attributes. `arm_num` and `name`.


### Return Value
* Return the Number of Arms imported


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
      // error containts oprtional errors
      if (err) {
          // handle error
      }
      else {
          // res is return value
          console.log (res);
      }
  });
```
